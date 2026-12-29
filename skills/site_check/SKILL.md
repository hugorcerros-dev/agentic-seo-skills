---
name: site_check
description: Bulk SEO issue detection (missing titles, no h1, long meta, etc.) across up to N URLs from a seed list. Aggregates OnPageIssue by URL + tier distribution telemetry across the LLM cascade.
version: 1.0.0
---

# Skill: site_check

## When to use

User asks: "audit all URLs in this list", "run SEO issues check on these pages", "I have 12 landing pages, audit them". The user provides a `seed_url_list`. 

Do NOT use this skill for: entire-domain spidering (use Stage 4 LibreCrawl `start_crawl` / `get_crawl_results`), single-URL audit (use `audit_metadata`), SERP analysis (use `serp_compare`).

## Required MCP servers + tools

- `seo_page_agent` (Python module): `CrawlerBridge.crawl_and_extract(url)`
- `seo_orchestrator_mcp`: `run_seo_task(task_type, target, config)`

## Inputs

| field | type | required | default | notes |
|-------|------|----------|---------|-------|
| `seed_url_list` | list[HttpUrl] | yes | -- | Up to 20 URLs (quota discipline). |
| `max_concurrent` | int | no | 4 | asyncio.Semaphore cap. Max 4 to respect bimodal stealth-browser throttling. |
| `per_call_jitter_seconds` | float | no | 1.5 | `await asyncio.sleep(jitter)` between calls. |
| `max_pages` | int | no | len(seed_url_list) | Hard cap before crawl loop starts (returns ValidationError if seed > max). |

## Outputs

```json
{
  "schema_version": "0.2.0",
  "per_url": {
    "https://example.com/a": {
      "page_metadata": { ... PageMetadata fields ... },
      "issues": [
        { "issue_type": "missing_h1", "severity": "error", "message": "...", "detected_at": "..." }
      ]
    },
    "https://example.com/b": {
      "page_metadata": { ... },
      "issues": []
    }
  },
  "aggregate": {
    "by_severity": { "info": 0, "warning": 3, "error": 2, "critical": 1 },
    "url_count": 12,
    "failed_urls": ["https://example.com/down", "..."],
    "processing_time_seconds": 18.4
  },
  "_telemetry": {
    "tier_distribution": { "tier1_mistral": 11, "tier2_ollama_cloud": 1, "tier3_openrouter": 0, "tier4_local": 0 },
    "soft_throttle_events": 1,
    "cascade_exhausted_urls": ["https://example.com/z"],
    "page_agent_errors": ["https://example.com/down: ConnectionResetError"]
  },
  "generated_at": "2026-07-27T12:34:56Z"
}
```

The `tier_distribution` field is the key operator signal: if `tier1_mistral` < 80% over a month, escalate Mistral quota or review the prompts.

## Step-by-step workflow

```mermaid
graph TD
  A["Sub-agent receives seed_url_list"] --> B["Validate: len <= max_pages"]
  B --> C["asyncio.Semaphore(max_concurrent)"]
  C --> D{"For each URL<br/>in batches"}
  D --> E["crawl_and_extract(url)<br/>await asyncio.sleep(jitter)"]
  E --> F["run_seo_task(task_type='detect_issues')"]
  F --> G{"envelope.status"}
  G -->|"success"| H["append OnPageIssue[] to per_url"]
  G -->|"error"| I["append to cascade_exhausted_urls"]
  H --> J["aggregate by_severity"]
  I --> J
  J --> K["write JSON to $ARTIFACTS/"]
```

1. **Pre-flight**: Reject `seed_url_list` if `len > max_pages`. Parent Orchestrator sub-agent gets a clear ValidationError skill prompt.
2. **Parallel crawl with throttling**:
   ```python
   import asyncio
   sem = asyncio.Semaphore(max_concurrent)
   async def fetch_with_jitter(url):
     async with sem:
       page = await bridge.crawl_and_extract(url)
       await asyncio.sleep(per_call_jitter_seconds)
       return page
   pages = await asyncio.gather(*(fetch_with_jitter(u) for u in seed_url_list))
   ```
3. **Sequential LLM cascade** with explicit tier-4 skip: For each `excerpt`, call `run_seo_task(task_type="detect_issues", config={"tier_names": ("tier1_mistral", "tier2_ollama_cloud", "tier3_openrouter")})`. Sequential, NOT parallel, because cascade calls share the same API rate-limit pool and parallelizing 12 calls at once risks soft-throttling ALL of them. **The `tier_names` override is mandatory**: tier 4 (local Ollama `qwen2.5:14b`) is not available in headless CPU-only runtimes (no GPU), so without the override the cascade hits `cascade_exhausted` whenever tier 1+2+3 all soft-throttle.
4. **Aggregate**: `aggregate.by_severity` counts OnPageIssue by severity enum value.
5. **Persist**: Write JSON to `$ARTIFACTS/site_check_{timestamp}.json`. Return path to Parent Orchestrator.

## Error handling

- **Partial degradation is the rule, not the exception.** A single URL failing page-agent OR exhausting the cascade must NOT abort the whole batch.
- `page-agent RuntimeError`: append URL + error string to `failed_urls` + `_telemetry.page_agent_errors`. Continue.
- `envelope.status == "error"`: append URL to `cascade_exhausted_urls` + inject synthetic OnPageIssue `{ issue_type: "cascade_exhausted", severity: "critical", message: envelope.error }` so the audit report reflects the gap. Continue.
- 100% cascade exhaustion (every URL exhausted): log a CRITICAL banner when Parent Orchestrator displays the summary. The audit is technically complete but operationally useless.

## Cost & quota notes

- 12 URLs x 1 cascade call/URL = up to 12 cascade calls in default chain. Worst case 4x (full soft-throttle cascade) = 48 cascade calls. Total budget ~50 Mistral tokens / ~50 OpenRouter / ~50 Ollama Cloud per batch.
- Sequential LLM calls keep the API rate limit pressure low. Parallelizing cascade is a known anti-pattern (it triggers soft-throttle on all calls).

## Delegation rules (Parent Orchestrator)

Spawn `seo_subagent` and pass ONLY the `seed_url_list`. The sub-agent writes the full report to disk and returns a one-line summary: ```site_check: 12 urls, 3 warnings, 2 errors, 1 critical, tier1=83%, /path/to/artifact.json```. Parent Orchestrator displays the summary. If the user wants detail, Parent Orchestrator opens the artifact file via render_ui.

Parent Orchestrator MUST NOT keep more than 2 lines in main memory from this skill. The 100+ URL SEO audit is a high-token workload.

