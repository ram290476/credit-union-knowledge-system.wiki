# Architecture

> **Implementation status (2026-10-24 PT):** the repo has only the `main` branch (README + docs) and no pull requests yet. The Cursor cloud agent ([session](https://cursor.com/agents/bc-1f8c6c8f-dca4-5edb-a673-3d21abc4824a)) works on a branch and delivers by PR. Everything below that describes the solution is **planned** unless it is marked as kit-provided.

## Fixed boundary (kit-provided)
The scorer calls `build()` and then calls `ingest()` once per snapshot, oldest first. After that it calls `answer(q, as_of)` for each question, then `conflicts()`. Only the dataclasses in `harness/contract.py` cross the boundary: `Page`, `Snapshot`, `Source`, `Answer`, `Conflict`. Internals can use any stack.

## Planned components
| Layer | Role | Issue |
|---|---|---|
| Snapshot loader | Receives `Snapshot` objects (`snapshot_id`, `taken_on`, `pages`) | [#2](https://github.com/ram290476/credit-union-knowledge-system/issues/2) |
| Parser / fact extractor | Splits markdown into passages and pulls out qualified facts (product, term, tier, rate vs APY) | [#2](https://github.com/ram290476/credit-union-knowledge-system/issues/2) |
| Versioned store | Keeps history, not just the latest copy: each fact with its URL, snapshot and date | [#2](https://github.com/ram290476/credit-union-knowledge-system/issues/2) |
| Indexer / retriever | Fast lookup of candidate passages for a question | [#4](https://github.com/ram290476/credit-union-knowledge-system/issues/4) |
| Conflict resolver | Groups facts by topic and qualifiers, picks a winner using authority + recency rules, records the reason | [#3](https://github.com/ram290476/credit-union-knowledge-system/issues/3) |
| Answer generator | Writes the answer with the winning value and its source, filters by `as_of`, abstains when unsupported | [#4](https://github.com/ram290476/credit-union-knowledge-system/issues/4) |
| Evaluator | Kit scorer on the public eval, plus a miss analysis | [#5](https://github.com/ram290476/credit-union-knowledge-system/issues/5) |

## Data flow
snapshots (oldest → newest) → parse → versioned facts/passages → index. Then a question comes in → retrieve → filter to the snapshot in effect at `as_of` (default: latest, 05_2026-09-28) → resolve conflicts → `Answer` with `sources` / `confident` / `conflict_note`. `conflicts()` outputs the resolver's groups.

See [Flow Diagrams](Flow-Diagrams) and [Components](Components).
