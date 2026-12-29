---
name: serp_compare
description: Compares top Google SERP organic rankings + PAA + related searches for a single keyword across two contexts (location A vs location B by default; optional time-delta comparison using cached snapshots).
version: 1.0.0
---

# Skill: serp_compare

## When to use

User asks: "compare SERP for 'cheap flights' between US and UK", "how does <keyword> rank differently in Mexico vs Spain", "did the SERP shift for <keyword> between yesterday and today".

Primary axis: **location** (default). Secondary axis: **time delta** (only when a cached snapshot is supplied via `baseline_serp_payload_path`).

Do NOT use this skill for: bulk SERP collection across hundreds of keywords (use bulk SERP API), keyword difficulty estimation (separate heuristic tool), or backlink monitoring (paid tool).

## Required MCP servers + tools

- `seo_stealth_browser_mcp`: `google_serp_search(query, location, max_items)` invoked twice.
- Optional: file-read of a cached `baseline_serp_payload_path` (a previously persisted JSON of a SerpResult).

## Inputs

| field | type | required | default | notes |
|-------|------|----------|---------|-------|
| `query` | string | yes | -- | The keyword. Must be 1-512 chars (matches GetSerpRequest). |
| `baseline_location` | string | yes (or baseline_serp_payload_path) | -- | e.g. "United States". |
| `comparison_location` | string | yes | -- | e.g. "United Kingdom". |
| `max_items` | int | no | 10 | Cap on organic items per SERP. |
| `baseline_serp_payload_path` | string (file path) | no | None | If provided, substituted for live call (time-delta mode). |

Exactly one of `baseline_location` XOR `baseline_serp_payload_path` must be present.

## Outputs

```json
{
  "schema_version": "0.2.0",
  "query": "cheap flights",
  "baseline": {
    "location": "United States",
    "engine": "google",
    "fetched_at": "2026-07-27T10:00:00Z",
    "top_organic": [ { "rank": 1, "url": "https://...", "domain": "kayak.com", "title": "..." } ]
  },
  "comparison": {
    "location": "United Kingdom",
    "engine": "google",
    "fetched_at": "2026-07-27T10:00:14Z",
    "top_organic": [ { "rank": 1, "url": "https://...", "domain": "skyscanner.net", "title": "..." } ]
  },
  "diff": {
    "gained_ranks": [
      { "domain": "skyscanner.net", "rank_in_comparison": 1, "absent_in_baseline": true }
    ],
    "lost_ranks": [
      { "domain": "kayak.com", "rank_in_baseline": 1, "absent_in_comparison": true }
    ],
    "stable_ranks": [
      { "domain": "wikipedia.org", "rank_in_baseline": 5, "rank_in_comparison": 5 }
    ],
    "rank_swapped": [
      { "domain_a": "expedia.com", "rank_a_baseline": 2, "rank_a_comparison": 3,
        "domain_b": "booking.com", "rank_b_baseline": 3, "rank_b_comparison": 2 }
    ],
    "feature_diff": {
      "baseline": { "has_paa_box": true, "has_featured_snippet": true, "related_searches": [...] },
      "comparison": { "has_paa_box": false, "has_featured_snippet": true, "related_searches": [...] },
      "common_paa": [], "lost_paa": ["q1?"], "gained_paa": []
    }
  },
  "_telemetry": {
    "browser_call_latency_ms": { "baseline": 1420, "comparison": 1380 },
    "soft_throttle_signal_at": null,
    "cached_snapshot_used": false,
    "llm_cascade_calls": 0
  },
  "generated_at": "2026-07-27T10:00:30Z"
}
```

The key signals for the operator: `lost_ranks` (your domain dropped out of a SERP), `gained_ranks` (competitor entered), `rank_swapped` (your domain held the same top-10 but moved slots), and `feature_diff.lost_paa` (PAA question disappeared -- may indicate shifting intent).

## Step-by-step workflow

```mermaid
graph TD
  A["Sub-agent receives query + locations"] --> B{XOR baseline<br/>location vs path}
  B -->|"location"| C1["google_serp_search(query, baseline_location)"]
  B -->|"cached path"| C2["file-read baseline_serp_payload_path"]
  C1 --> D["google_serp_search(query, comparison_location)"]
  C2 --> D
  D --> E["Filter SerpResultType==ORGANIC"]
  E --> F["Cross-reference domains<br/>build gained/lost/swapped/stable"]
  F --> G["Diff SerpFeatures<br/>(PAA, related, featured_snippet)"]
  G --> H["write JSON to $ARTIFACTS/"]
```

1. **Baseline fetch**:
   - If `baseline_location` provided: `google_serp_search(query, location=baseline_location, max_items=max_items)`.
   - If `baseline_serp_payload_path` provided: load + parse JSON as SerpResult via `SerpResult.model_validate(loaded_dict)` (forward-compat: ignores unknown fields, fails loudly on type mismatches).
2. **Comparison fetch**: `google_serp_search(query, location=comparison_location, max_items=max_items)`.
3. **Filter organic**: Pull only items where `result_type == SerpResultType.ORGANIC` from both SerpResults.
4. **Domain-set diff**:
   - `gained_ranks`: domains present in comparison.top_organic but absent in baseline.top_organic.
   - `lost_ranks`: domains present in baseline.top_organic but absent in comparison.top_organic.
   - `stable_ranks`: domains in both, with same rank in both.
   - `rank_swapped`: domains in both, with different rank in both.
5. **Feature diff**: Compare `features.has_paa_box`, `features.has_featured_snippet`, `features.related_searches[]` between baseline and comparison. Set PAA intersection + deltas.
6. **Persist**: Write JSON to `$ARTIFACTS/serp_compare_{timestamp}.json`. Return path to Parent Orchestrator.

## Error handling

- `google_serp_search` returns empty `items`: log warning, treat as baseline.whole = empty array. Diff will show every comparison item as `gained_ranks`.
- `google_serp_search` throws (proxy fail / Google captcha): retry ONCE after 10s. If still failing, return JSON with `error` field and `partial: true`, do not crash the sub-agent.
- Read of `baseline_serp_payload_path` fails: return ValidationError to Parent Orchestrator, ASK the user for valid path. Do not fall back to live fetch (would defeat the deterministic-time-delta semantic).

## Cost & quota notes

- **Zero LLM cascade calls**. browser-only skill. Total cost is just latency.
- 2 calls to `google_serp_search` x ~1.4s each = ~3s worst case. Well within quota.
- If both calls hit captcha (rare with stealth-browser): 2 retries with exponential backoff add ~30s. Sub-agent must NOT exceed 60s total.
- **No bimodal throttling**: SERP skills run more freely than crawl skills (different domain of rate limits at Google).

## Delegation rules (Parent Orchestrator)

Spawn `seo_subagent` and pass ONLY `query + 2 locations`. The sub-agent writes the diff report to disk and returns the path. **Parent Orchestrator does NOT keep the full `diff` payload in main memory.** Just the path + a flag if `_telemetry.cached_snapshot_used` is true.

This skill is browser-network-bound, not LLM-bound. Sub-agent can run async in parallel with Parent Orchestrator doing other work if the user wants to parallelize.

