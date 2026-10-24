# Knowledge System Features

> **Implementation status (2026-10-24 PT):** the repo has only the `main` branch (README + docs) and no pull requests yet. The Cursor cloud agent ([session](https://cursor.com/agents/bc-1f8c6c8f-dca4-5edb-a673-3d21abc4824a)) works on a branch and delivers by PR. Everything below that describes the solution is **planned** unless it is marked as kit-provided.

| Feature | Requirement (assignment) | Planned approach | Status | Issue |
|---|---|---|---|---|
| Accurate answers | The current, correctly tiered value. A stale value anywhere in the answer scores zero, so the answer can't list every number | Qualifier-aware fact matching; return only the winning value | Planned | [#4](https://github.com/ram290476/credit-union-knowledge-system/issues/4) |
| Cross-snapshot conflict resolution | `conflicts()` lists real contradictions with the right winner. Tiers are not conflicts | `knowledge/conflicts.py` groups by metric, term, tier, and model-year window; newest high-authority page wins | Implemented | [#3](https://github.com/ram290476/credit-union-knowledge-system/issues/3) |
| Citations | `Source(url, snapshot_id, quote)`; the right page earns extra credit | Carry provenance from ingestion through to the answer | Planned | [#4](https://github.com/ram290476/credit-union-knowledge-system/issues/4) |
| Abstention | When the site doesn't say, answer "I don't know" (`confident=False`) | Support threshold; no guessing | Planned | [#4](https://github.com/ram290476/credit-union-knowledge-system/issues/4) |
| Freshness / temporal awareness | No `as_of` → latest snapshot; `as_of` → the site as it stood on that date (e.g. a jumbo cert at 3.90% in May vs 4.00% in Sep) | Versioned store keyed by `taken_on` | Planned | [#2](https://github.com/ram290476/credit-union-knowledge-system/issues/2) |
| Consistency & speed | Same answer for reworded or repeated questions; ≤2 s per answer for full marks | Deterministic pipeline; precomputed index | Planned | [#5](https://github.com/ram290476/credit-union-knowledge-system/issues/5) |
| Evaluation | Run `harness/run_eval.py` on 40 practice questions | Score tracking + miss analysis | Planned | [#5](https://github.com/ram290476/credit-union-knowledge-system/issues/5) |
