---
name: backlink-prospects-audit
description: Build a directory submission plan, verify whether published backlinks remain live and follow, audit citation gaps, or score prospect domains using measured technical signals (RDAP, TLS, HTTP/robots) without restrictive third-party scraping.
version: 1.0.0
---

# Skill: backlink-prospects-audit

## Overview

Every backlink prospect and published citation MUST be verified and scored with measured technical signals (`rank.db`, RDAP, TLS, HTTP/`robots.txt`, HTML anchor parser) without scraping third-party directories with restrictive Terms of Service or trusting unmeasured third-party authority estimates.

## When to Use

- Building or filtering a directory/citation submission backlog (`seo_backlink_prospects`).
- Auditing whether a published backlink is still live, `follow`, indexed, and uses the expected anchor (`seo_backlink_verify`).
- Measuring real domain quality before outreach (`seo_prospect_quality`).
- Finding citation gaps vs. directory coverage (`seo_directory_presence`) or generating submission copy from real crawl metadata (`seo_submission_pack`).

## Workflow & Tool Mapping

```mermaid
graph TD
  A["Project Domain + Brand"] --> B["seo_backlink_prospects(seed / list)"]
  B --> C["seo_prospect_quality(domain)"]
  B --> D["seo_directory_presence(brand, domain)"]
  D --> E["seo_submission_pack(job_id)"]
  E --> F["Human-in-the-Loop Submission"]
  F --> G["seo_backlink_verify(source_url, target_domain)"]
  G -->|Lost or turned nofollow| H["Regression Alert"]
```

| Step | Tool | Purpose |
|---|---|---|
| 1. Inventory | `seo_backlink_prospects` | Seed `config/backlink-prospects-seed.csv` or import/filter prospects in `rank.db` |
| 2. Score target | `seo_prospect_quality` | Measure HTTP 200, TLS health, RDAP age, and `robots.txt` indexability |
| 3. Citation gap | `seo_directory_presence` | Cross observed URLs or generate `site:<dir> "<brand>"` SERP queries |
| 4. Copy pack | `seo_submission_pack` | Extract canonical URL, 60-char tagline, 160/500-char descriptions from crawl |
| 5. Post-check | `seo_backlink_verify` | Verify live link, `rel=follow/nofollow`, `noindex` header/meta, and anchor regressions |
| 6. Editorial links | `seo_broken_outbound_links` | Complement directory citations with broken link building opportunities |

## Common Rationalizations (Red Flags)

| Excuse | Governance Reality |
|---|---|
| "Let's scrape third-party aggregator directories to populate the database quickly." | Prohibited under Terms of Service. Use curated seed CSVs and measure domains directly with `seo_prospect_quality`. |
| "Estimated authority from an imported CSV is good enough to prioritize." | A domain may be expired, lack valid TLS, or block crawlers in `robots.txt`. Always run `seo_prospect_quality`. |
| "The form was submitted, so count the backlink as won." | Directories often delay approval or mark links `nofollow`/`noindex`. The loop only closes after `seo_backlink_verify`. |
| "Automate the submission by bypassing CAPTCHAs or auto-accepting legal terms." | Strictly prohibited. `seo_submission_pack` prepares verified metadata; legal acceptance and final submission remain human-in-the-loop. |

## Verification Checklist

1. Prospect metrics come from `seo_prospect_quality` (`status == "verified"`), never guessed.
2. `seo_backlink_verify` records both `link_type` (`follow`/`nofollow`) and `is_noindex`.
3. Any lost link or `follow -> nofollow` downgrade is surfaced explicitly as a `regression`.
