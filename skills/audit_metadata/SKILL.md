---
name: audit_metadata
description: Extract on-page SEO metadata (title, meta_description, h1, canonical, lang, plus og_image via envelope.result.og_image since PageMetadata v0.2 lacks that field) from a single URL via page-agent + seo_orchestrator_mcp cascade. Emits PageMetadata fields + CrawlJobMetadata telemetry visible to operator.
version: 1.0.0
---

# Skill: audit_metadata

## When to use

User asks: "audit the metadata of <URL>", "get title and meta from <page>", "SEO check on <URL>", or wants a quick single-page metadata extract with telemetry visibility.

Do NOT use this skill for: multi-URL audits (use site_check), SERP analysis (use serp_compare), or backlinks (use a separate paid tool).

## Required MCP servers + tools

- `seo_page_agent` (Python module, not a standalone MCP server): `CrawlerBridge.crawl_and_extract(url)`
- `seo_orchestrator_mcp`: `run_seo_task(task_type, target, config, use_real_browser)`
- Optional: `seo_stealth_browser_mcp` -- not invoked in happy path. Used only if page-agent bridge is unreachable and a raw fetcher fallback is needed.

### Real browser mode (Stage 5.6.1)

`run_seo_task` now supports `use_real_browser=True` parameter to bypass the LLM cascade
and fetch real page content / SERP data via the actual Chrome browser (stealth-browser-mcp
subprocess). Two modes:

| task_type | use_real_browser=True behavior | Latency |
|-----------|-------------------------------|---------|
| `serp_search` | Launches Chrome, navigates to google.com, gets raw HTML,
  parses SERP with SkillRunner, returns SerpResult + features | ~40-60s |
| `extract_metadata` / `detect_issues` / `extract_serp_features` | Launches Chrome,
  navigates to target URL, gets raw HTML, truncates to 15K chars,
  passes to LLM cascade | ~10-15s + LLM time |

**Timeout**: When `use_real_browser=True`, configure MCP client tool call timeout >120s
(stealth-browser launch + navigation + page render).

## Inputs

| field | type | required | default | notes |
|-------|------|----------|---------|-------|
| `target_url` | string (HttpUrl) | yes | -- | Single URL; validated against Pydantic HttpUrl. |
| `include_issues` | bool | no | false | When true, also runs `detect_issues` task (adds 1 cascade call). |
| `max_tokens` | int | no | None | Forwarded to LLM cascade (capped at orchestrator validation; rejects 0/negative/non-int). |

## Outputs

```json
{
  "schema_version": "0.2.0",
  "url": "https://example.com/article",
  "page_metadata": {
    "title": "string|null",
    "meta_description": "string|null",
    "h1": "string|null",
    "h1_count": "int",
    "h2_count": "int",
    "word_count": "int",
    "canonical_url": "string|null",
    "lang": "string|null"
  },
  "page_issues": [
    { "issue_type": "missing_h1", "severity": "error", "message": "...", "detected_at": "2026-07-27T..." }
  ],
  "_telemetry": {
    "inference_tier": "tier1_mistral|tier2_ollama_cloud|tier3_openrouter|tier4_local|null",
    "inference_latency_ms": "int|null",
    "fallback_reason": "string|null",
    "cascade_exhausted": "bool",
    "page_agent_error": "string|null"
  },
  "generated_at": "2026-07-27T12:34:56Z"
}
```

The `_telemetry` + `cascade_exhausted` fields are **the canonical signal** that the operator should surface to Parent Orchestrator so the parent agent can decide whether to re-run, escalate, or accept the partial result.

## Step-by-step workflow

```mermaid
graph TD
  A["Sub-agent receives target_url"] --> B["CrawlerBridge.crawl_and_extract(url)"]
  B --> C{"CrawlPage.last_error<br/>populated?"}
  C -->|"Yes"| D["log page_agent_error in _telemetry<br/>use fallback excerpt"]
  C -->|"No"| E["extract content_excerpt"]
  D --> E
  E --> F["run_seo_task(task_type='extract_metadata', target=excerpt)"]
  F --> G{"envelope.status"}
  G -->|"success"| H["merge result + metadata into output"]
  G -->|"error"| I["set cascade_exhausted=true<br/>fallback_reason='exhausted'"]
  H --> J{if include_issues}
  J -->|Yes| K["run_seo_task(task_type='detect_issues', target=excerpt)"]
  J -->|No| L["write JSON to $ARTIFACTS/"]
  K --> L
  I --> L
```

1. **Fetch page**: Sub-agent runs Python snippet:
   ```python
   from seo_page_agent.bridge import CrawlerBridge
   bridge = CrawlerBridge()
   page = await bridge.crawl_and_extract(target_url)
   excerpt = page.content_excerpt or ""
   page_agent_error = page.last_error
   ```
2. **Truncate excerpt to 5000 chars** (matches `FALLBACK_MAX_CHARS`).
3. **Invoke run_seo_task** with explicit `tier_names` override skipping tier 4 (local Ollama) which is unavailable in headless CPU-only runtimes:
   ```python
   # Skipping tier4_local: no GPU in WSL, so qwen2.5:14b would hard-fail
   # and trigger spurious cascade_exhausted when tier1+2+3 all soft-throttle.
   SEO_CASCADE_TIERS = ("tier1_mistral", "tier2_ollama_cloud", "tier3_openrouter")
   envelope = await run_seo_task(
     task_type="extract_metadata",
     target=excerpt,
     config={
       "max_tokens": max_tokens if max_tokens is not None else 1024,
       "tier_names": SEO_CASCADE_TIERS,
     },
   )
   ```
4. **Map envelope to output**: `envelope.status == "success"` -> populate `page_metadata`. `envelope.status == "error"` -> populate `_telemetry.cascade_exhausted=true` and `fallback_reason="exhausted"`.
5. **Optional detect_issues**: If `include_issues=true`, second cascade call with `task_type="detect_issues"` and the SAME `tier_names=SEO_CASCADE_TIERS` override (skip tier 4).
6. **Persist**: Write final JSON to `$ARTIFACTS/audit_metadata_{timestamp}.json` and return the path to Parent Orchestrator.

## Error handling

- `page-agent bridge throws`: catch `RuntimeError` (CDP failure) + `ValueError` (URL parse). Set `_telemetry.page_agent_error` to the message, set `page_metadata: {}`, return degraded output, do not crash.
- `envelope.status == "error"`: do NOT raise. Cascade to the output JSON with `_telemetry.cascade_exhausted=true` so Parent Orchestrator can decide.
- Chain exhausted (`fallback_reason="exhausted"`) on a critical audit: surface to Parent Orchestrator as a yellow-banner alert, not a hard error.

## Cost & quota notes

- Happy path: 1 cascade call. Tier 1 Mistral is the canonical API budget sink.
- Worst case (Mistral + Ollama + OpenRouter all soft-throttle): 3 cascade calls. Total < 3 seconds latency budget.
- If `include_issues=true`: doubles cascade calls.

## Delegation rules (Parent Orchestrator)

Spawn a `seo_subagent` and delegate this skill entirely. **Do not keep the DOM excerpt or intermediate JSON in Parent Orchestrator main memory.** Sub-agent writes the artifact to disk and returns ONE line: ```audit_metadata: tier1_mistral, 1.2s, /path/to/artifact.json```. Parent Orchestrator displays that line and optionally renders the JSON via render_ui when the user asks.

