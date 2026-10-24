# Knowledge System Features

> **Implementation status (2026-10-24 PT):** ingestion, conflict resolution, and answers are on `main` ([#12](https://github.com/ram290476/credit-union-knowledge-system/pull/12), [#13](https://github.com/ram290476/credit-union-knowledge-system/pull/13), [#14](https://github.com/ram290476/credit-union-knowledge-system/pull/14)). The practice-question score in the README is still [#5](https://github.com/ram290476/credit-union-knowledge-system/issues/5). The Cursor cloud agent ([session](https://cursor.com/agents/bc-1f8c6c8f-dca4-5edb-a673-3d21abc4824a)) delivers the rest by PR.

| Feature | Requirement (assignment) | Planned approach | Status | Issue |
|---|---|---|---|---|
| Accurate answers | The current, correctly tiered value. A stale value anywhere in the answer scores zero, so the answer can't list every number | `knowledge/answer.py` filters by term, tier, and model year and prefers the official product page | Implemented | [#4](https://github.com/ram290476/credit-union-knowledge-system/issues/4) |
| Cross-snapshot conflict resolution | `conflicts()` lists real contradictions with the right winner. Tiers are not conflicts | `knowledge/conflicts.py` groups by metric, term, tier, and model-year window; newest high-authority page wins | Implemented | [#3](https://github.com/ram290476/credit-union-knowledge-system/issues/3) |
| Citations | `Source(url, snapshot_id, quote)`; the right page earns extra credit | Each answer source is the page URL, snapshot id, and a short quote | Implemented | [#4](https://github.com/ram290476/credit-union-knowledge-system/issues/4) |
| Abstention | When the site doesn't say, answer "I don't know" (`confident=False`) | Fixed abstention sentence, no sources, no digits | Implemented | [#4](https://github.com/ram290476/credit-union-knowledge-system/issues/4) |
| Freshness / temporal awareness | No `as_of` → latest snapshot; `as_of` → the site as it stood on that date (e.g. a jumbo cert at 3.90% in May vs 4.00% in Sep) | `answer()` calls `snapshot_as_of` and ignores later snapshots | Implemented | [#4](https://github.com/ram290476/credit-union-knowledge-system/issues/4) |
| Consistency & speed | Same answer for reworded or repeated questions; ≤2 s per answer for full marks | Deterministic pipeline; precomputed index | Planned | [#5](https://github.com/ram290476/credit-union-knowledge-system/issues/5) |
| Evaluation | Run `harness/run_eval.py` on 40 practice questions | Score tracking + miss analysis | Planned | [#5](https://github.com/ram290476/credit-union-knowledge-system/issues/5) |
