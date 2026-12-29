# Agentic SEO & GEO Skills

Six production-grade, **agentskills.io-compatible** `SKILL.md` workflow packages for autonomous technical SEO, AI-search visibility (GEO), SERP comparison, and citation verification—built around strict **output contracts, partial degradation, cost governance, and context hygiene**.

Designed to run on top of Model Context Protocol (MCP) SEO toolchains and replace costly third-party SaaS lock-in (~$300/month) with evidence-first, auditable agent workflows.

---

## Governance & Engineering Patterns Demonstrated

- **Versioned Output Contracts (`v0.2` / `v0.3`):** Every skill emits deterministic, schema-validated JSON with explicit `evidence` snippets and measured URLs—no ungrounded claims.
- **Partial Degradation by Design:** If a JS renderer, third-party API, or single URL fails, the audit continues cleanly and marks missing factors explicitly (`NO_DATA`) instead of crashing or fabricating `0` / `100%`.
- **LLM Cost & Tier-Drift Governance:** Enforces a multi-tier LLM cascade (~$0.86 per 50-page audit, $2.00 hard ceiling) and surfaces `_telemetry` on every run. If fallback usage exceeds **20%**, operators are alerted to review primary quota or prompt bloat.
- **Context-Window Hygiene (Sub-Agent Delegation):** Heavy crawls and DOM excerpts stay inside isolated sub-agents that write full JSON artifacts to disk and return a **single summary line** to the parent orchestrator.
- **Human-in-the-Loop (HITL) Compliance:** Directory outreach packs prepare verified metadata (`seo_submission_pack`), while legal Terms-of-Service acceptance and final external submissions remain strictly human.

---

## Skills Catalog

| Skill | Use Case | Cost Profile | Key Contract / Guardrail |
|---|---|---|---|
| [`skills/unified_seo_audit`](skills/unified_seo_audit/SKILL.md) | Full-domain technical + strategic SEO audit into a prioritized action plan | ~$0.86 / 50 pages ($2.00 cap) | `UnifiedAuditOutput` v0.3, partial degradation, 1.5s cascade jitter |
| [`skills/audit_metadata`](skills/audit_metadata/SKILL.md) | Single-URL on-page metadata extract + optional issue detection | 1–2 LLM cascade calls | Pydantic `HttpUrl` validation, explicit `_telemetry` & `cascade_exhausted` |
| [`skills/site_check`](skills/site_check/SKILL.md) | Bulk on-page issue detection across up to 20 seed URLs | Sequential cascade (1 call/URL) | `asyncio.Semaphore(4)`, `tier_distribution` <80% primary alert |
| [`skills/serp_compare`](skills/serp_compare/SKILL.md) | Cross-location or time-delta Google SERP diff (organic + PAA + snippets) | **0 LLM calls** (browser-only) | Deterministic XOR input (`location` vs cached snapshot) |
| [`skills/deepspider_parity_audit`](skills/deepspider_parity_audit/SKILL.md) | Evidence-first technical audit, crawl diff, and 21-factor site benchmarking | Crawl + optional JS render | Separates `INFO` insights from score-penalizing defects |
| [`skills/backlink_prospects_audit`](skills/backlink_prospects_audit/SKILL.md) | Prospect quality scoring (RDAP/TLS/robots), citation gaps, live link verification | Zero paid scraping | Strict anti-ToS-scraping & HITL submission policy |

---

## Sub-Agent Delegation Pattern

```mermaid
graph LR
    P["Parent Orchestrator"] -->|1. Delegate domain / URLs| S["Isolated SEO Sub-Agent"]
    S -->|2. Load SKILL.md + Run MCP Tools| M["MCP Tools & LLM Cascade"]
    M -->|3. Validate Schema + Write JSON| A["$ARTIFACTS/*.json"]
    S -->|4. Return 1-Line Summary + Path| P
```

Keeping parent agent memory clean prevents context rot during multi-domain audits while giving operators full drill-down access to the persisted JSON artifacts.

---

## Installation

Copy any skill directory under `skills/` into your agent's skill directory (compatible with Claude Code, Codex, OpenBot, Hermes Agent, and Google Antigravity):

```bash
git clone https://github.com/hugorcerros-dev/agentic-seo-skills.git
cp -r agentic-seo-skills/skills/* ~/.agents/skills/
```

---

## License

MIT © 2026 Hugo Cerros
