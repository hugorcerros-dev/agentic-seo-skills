---
name: deepspider-parity-audit
description: Audit a domain or URL with evidence-first technical checks, compare two audit runs over time, or benchmark two competing domains side by side under a 21-factor scoring matrix.
version: 1.0.0
---

# Skill: deepspider-parity-audit

## Overview

Every reported SEO finding MUST pair a measured check with literal source evidence (`evidence` snippet, HTTP header, or `robots.txt` rule) and never mix informational signals with score-penalizing defects.

**Core discipline:** Measure first, cite exact URLs and evidence, and keep informational diagnostics separate from actionable defects.

## When to Use

- Auditing a full domain across crawlability, indexation, links, schema, JS rendering, and AI readiness (GEO).
- Comparing two crawl snapshots of the same site to track resolved vs. newly introduced issues.
- Benchmarking two competing domains under the same 21-factor scoring matrix.

**When NOT to Use:**
- Checking a single URL's SERP position (`seo_rank_check`) or Search Console clicks alone (`seo_gsc_report`).
- Writing code changes without an approved implementation plan.

## Workflow & Tool Mapping

```mermaid
graph TD
  A["Target Domain / Job IDs"] --> B{"Mode?"}
  B -->|Single Audit| C["seo_crawl_and_wait + seo_render_batch"]
  B -->|Audit Diff| D["seo_compare_audits / seo_page_diff"]
  B -->|Site vs Site| E["seo_compare_sites"]
  C --> F["seo_score + seo_ai_access + seo_llms_txt"]
  F --> G["Evidence-First Report (Guided + Pro)"]
  D --> G
  E --> G
```

| Audit Area | MCP SEO Tool(s) | Measured Signal |
|---|---|---|
| Crawlability & indexation | `seo_crawl_and_wait`, `seo_crawl_issues`, `seo_gsc_index_audit` | HTTP codes, canonicals, sitemaps, soft 404 |
| Links & site structure | `seo_link_graph`, `seo_link_recommend`, `seo_broken_outbound_links` | Orphans, depth, internal link suggestions |
| Content & duplicates | `seo_crawl_issues`, `seo_serp_gap` | Near-duplicates (SimHash), cannibalization, thin content |
| Titles, metadata & `<head>` | `seo_crawl_issues`, `seo_render_check` | Pixel widths (Roboto), `meta_in_body` |
| Images & resources | `seo_render_batch`, `seo_crawl_issues` | Missing alt, dimensions (CLS), `srcset`, format |
| Structured data & schema | `seo_crawl_issues` | `invalid_schema_json`, `schema_canonical_mismatch` |
| International SEO | `seo_crawl_issues` | `hreflang_*`, `hreflang_language_mismatch` |
| AI readiness (GEO) | `seo_ai_access`, `seo_llms_txt` | Bot-by-bot search vs. training rules, `/llms.txt` |
| HTTP reliability & TLS | `seo_ssl_inspect`, `seo_cloudflare_check`, `seo_crux` | TLS/X.509, HTTP/3, CrUX p75 |
| Insights (informational) | `seo_tech_stack`, `seo_domain_age`, `seo_factors` | Stack, RDAP, non-penalizing `INFO` checks |
| URL efficiency | `seo_crawl_issues` | `url_parameter_trap`, `session_id_in_url`, pagination |
| History & comparisons | `seo_page_snapshot`, `seo_page_diff`, `seo_compare_audits`, `seo_compare_sites` | Score deltas, resolved/new issues, rival gaps |

## Common Rationalizations (Red Flags)

| Excuse | Governance Reality |
|---|---|
| "No need to show literal evidence if the issue type is obvious." | Without literal `evidence` and exact URL, a finding is unverifiable; always attach measured proof. |
| "Treat `INFO` advisories (e.g., WebP adoption) as critical defects." | Informational advisories guide human review; never inflate severity or penalize the technical score. |
| "Compare two sites from memory without running `seo_score` on both." | Two domains are comparable only under the same 21-factor matrix (`seo_compare_sites`). |
| "The JS render bridge failed, so abort the entire audit." | Mandatory partial degradation: report raw HTML results and explicitly mark render-dependent factors `NO_DATA`. |

## Verification Checklist

1. Every cited issue includes exact `url`, `issue_type`, `severity`, and measured `evidence`.
2. Informational findings (`Severity.INFO`) are grouped separately from `CRITICAL`/`ERROR`/`WARNING`.
3. `seo_score` quotes `coverage_pct` before claiming overall site health.
4. Any skipped check (e.g., render unavailable or GSC unconfigured) is explicitly marked `NO_DATA`, never `0` or `100%`.
