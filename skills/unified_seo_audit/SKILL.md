---
name: unified_seo_audit
description: Full-domain SEO audit combining a technical crawl (LibreCrawl), per-page issue detection (site_check pattern via run_seo_task), and OpenSEO strategic enrichment (domain overview, keywords, backlinks, SERP) into a single UnifiedActionPlan. Emits UnifiedAuditOutput schema v0.3.0 JSON.
version: 1.0.0
---

# Skill: unified_seo_audit

## When to use

User asks: "audit this domain", "full SEO report for <domain>", "what should I fix first on my website", "analyze <domain> end to end".

This is the umbrella skill: technical crawl + on-page issues + strategic data + prioritized action plan in one run. 

Do NOT use this skill for: a short list of specific URLs (use `site_check`), single-URL metadata (use `audit_metadata`), cross-location SERP diff (use `serp_compare`).

## Required MCP servers + tools

- `LibreCrawl` (Stage 4, HTTP API): `start_crawl`, `get_status`, `get_results` (cursor pagination)
- `fase7.UnifiedSEOPipeline` (Python module): orchestrates all 5 steps
- `seo_orchestrator_mcp`: `run_seo_task(task_type="detect_issues", target, config)` via pipeline (tier_names override)
- `OpenSEO` MCP client: `get_domain_overview`, `get_domain_keyword_suggestions`, `research_keywords`, `get_backlinks_profile`, `get_serp_results`

## Inputs

| field | type | required | default | notes |
|-------|------|----------|---------|-------|
| `domain` | str | yes | -- | Target domain, e.g. `example.com`. |
| `seed_keywords` | list[str] | no | env `OPENSEO_SEEDS` | Seeds for keyword research + SERP (max 5). |
| `urls_override` | list[str] | no | -- | Explicit URL list; skips LibreCrawl (testing/no-server mode). |

## Outputs

One-line summary to Parent Orchestrator (below). Full `UnifiedAuditOutput` JSON written to `$ARTIFACTS/unified_audit_{timestamp}.json`.

```json
{
  "schema_version": "0.3.0",
  "domain": "example.com",
  "generated_at": "2026-08-17T12:00:00Z",
  "technical": {
    "pages_crawled": 47,
    "issues_by_severity": { "critical": 3, "error": 8, "warning": 12 },
    "tier_distribution": { "tier1_mistral": 45, "error": 2 },
    "fallback_used": false,
    "health_score": 87
  },
  "strategic": {
    "total_backlinks": 120,
    "referring_domains": 34,
    "keyword_opportunities": 5,
    "serp_opportunities": 3
  },
  "actions": [
    {
      "category": "quick_win",
      "priority": "high",
      "title": "Fix 'missing h1' on https://example.com/audit",
      "description": "Keyword 'seo audit' (volume 500) can be captured after the fix.",
      "evidence": ["missing h1", "keyword 'seo audit' volume 500"],
      "source_urls": ["https://example.com/audit"]
    }
  ],
  "artifact_paths": { "unified_audit": "artifacts/unified_audit_20260817_120000.json" }
}
```

## Step-by-step workflow

```mermaid
graph TD
  A["Sub-agent receives domain + seed_keywords"] --> B["Validate config: OPENSEO_PROJECT_ID + OPENSEO_API_KEY"]
  B --> C["Instantiate UnifiedSEOPipeline"]
  C --> D["run(domain, seed_keywords, urls_override)"]
  D --> E["Step 1: parallel crawl + domain_overview (asyncio.gather)"]
  E --> F["Step 2: LibreCrawl rules + detect_issues LLM (skip when rules cover page)"]
  F --> G["Step 3: OpenSEO strategic enrichment"]
  G --> H["Step 4: cross-reference + synthesis -> UnifiedActionPlan"]
  H --> I["Step 5: persist unified_audit_{ts}.json to $ARTIFACTS/"]
  I --> J["Return one-line summary to Parent Orchestrator"]
```

1. **Pre-flight**: Validate `OPENSEO_PROJECT_ID` + `OPENSEO_API_KEY` present (pipeline fails fast otherwise). If `urls_override` given, LibreCrawl is skipped entirely.
2. **Run pipeline**: `pipeline.run(domain, seed_keywords=..., urls_override=...)`. The pipeline owns step ordering, partial degradation, jitter, and tier telemetry.
3. **Persist**: JSON written by the pipeline to `$ARTIFACTS/unified_audit_{timestamp}.json`.
4. **Summarize**: Use the pipeline `summarize(output)` helper. One line, no detail.

## Error handling

- **Partial degradation is the rule.** Any step (crawl, OpenSEO tool, issue detection page) can fail without aborting; the output is always a valid `UnifiedAuditOutput`. Failed OpenSEO tools appear in `strategic.degraded`; crawl failure yields 0 pages with `fallback_used`; per-page detect_issues failures land in tier_distribution `error`.
- `INCLUDE_STRATEGIC=false`: OpenSEO is skipped; strategic blocks are empty and the audit is technical-only.
- `urls_override` present but LibreCrawl down: audit still runs on the given URLs (no crawl step).

## Cost & quota notes

- ~56 calls / ~$0.86 per 50-page audit (1 crawl + 5 OpenSEO tools + ~50 detect_issues cascade calls). Budget cap $2.00/audit.
- `MAX_SEED_KEYWORDS=5`, `MAX_SERP_QUERIES=5`: bulk tools use 5 seeds in 1 call.
- Detect-issue cascade is sequential with 1.5s jitter (rate-limit pool pressure stays low).

## Delegation rules (Parent Orchestrator)

Spawn `seo_subagent` and pass ONLY the `domain` (+ optional `seed_keywords`, `urls_override`). The sub-agent runs the pipeline, reads the summary, and returns ONE line:

```
unified_seo_audit: example.com | 47 pages | 23 issues (3 critical, 8 error, 12 warning) | health: 87/100 | authority: moderate | 15 actions | tier1=91% | artifacts/unified_audit.json
```

Parent Orchestrator displays the summary. If the user wants detail, Parent Orchestrator opens the artifact via `render_ui(json_path=...)`.

Parent Orchestrator MUST NOT keep more than 2 lines in main memory from this skill. The full-domain audit is a high-token workload.

