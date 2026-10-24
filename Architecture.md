# Architecture

> **Implementation status (2026-10-24 PT):** snapshot ingestion is on `main` via [PR #12](https://github.com/ram290476/credit-union-knowledge-system/pull/12) ([`b56b20c`](https://github.com/ram290476/credit-union-knowledge-system/commit/b56b20cacb52b601e5647d382195cd65e4b87504)). Conflict resolution is on `main` via [PR #13](https://github.com/ram290476/credit-union-knowledge-system/pull/13) ([`518121c`](https://github.com/ram290476/credit-union-knowledge-system/commit/518121cd7e538ac66cc5300ebb83876b3c169d90)). Indexing, retrieval, and answers are still planned ([#4](https://github.com/ram290476/credit-union-knowledge-system/issues/4)). The Cursor cloud agent ([session](https://cursor.com/agents/bc-1f8c6c8f-dca4-5edb-a673-3d21abc4824a)) delivers each remaining piece by PR.

## Fixed boundary (kit-provided)
The scorer calls `build()` and then calls `ingest()` once per snapshot, oldest first. After that it calls `answer(q, as_of)` for each question, then `conflicts()`. Only the dataclasses in `harness/contract.py` cross the boundary: `Page`, `Snapshot`, `Source`, `Answer`, `Conflict`. Internals can use any stack. `knowledge/contract_types.py` uses the harness types when `contract` is importable and otherwise local dataclasses with the same fields.

## Components
| Layer | Role | Status | Issue |
|---|---|---|---|
| Snapshot loader | Receives `Snapshot` objects (`snapshot_id`, `taken_on`, `pages`). `knowledge/snapshot_loader.py` loads a directory for smoke runs; `KnowledgeSystem.ingest` accepts the harness object. | Implemented | [#2](https://github.com/ram290476/credit-union-knowledge-system/issues/2) |
| Parser / fact extractor | `knowledge/parse.py` splits markdown into passages and qualified facts (product, term, tier, rate vs APY). It does not pick a winner. | Implemented | [#2](https://github.com/ram290476/credit-union-knowledge-system/issues/2) |
| Versioned store | `knowledge/store.py` keeps every page, passage, and fact with its URL, snapshot, and date, plus added/changed/removed URLs. | Implemented | [#2](https://github.com/ram290476/credit-union-knowledge-system/issues/2) |
| Indexer / retriever | Fast lookup of candidate passages for a question | Planned | [#4](https://github.com/ram290476/credit-union-knowledge-system/issues/4) |
| Conflict resolver | `knowledge/conflicts.py` groups facts by metric, term, tier, and model-year window, then picks the newest high-authority value and records why | Implemented | [#3](https://github.com/ram290476/credit-union-knowledge-system/issues/3) |
| Answer generator | Writes the answer with the winning value and its source, filters by `as_of`, abstains when unsupported | Planned | [#4](https://github.com/ram290476/credit-union-knowledge-system/issues/4) |
| Evaluator | Kit scorer on the public eval, plus a miss analysis | Kit-provided | [#5](https://github.com/ram290476/credit-union-knowledge-system/issues/5) |

## Data flow
snapshots (oldest → newest) → parse → versioned facts/passages → `conflicts()`. That path runs today inside `ingest()` and `conflicts()`. Indexing is not built yet. A question still hits the abstaining stub: `answer()` ignores the store.

`conflicts()` compares stored facts that share a metric, term, tier, and model-year window. The winner is the value on the newest snapshot, and on that date the page whose path looks like a rate or fee sheet rather than a calculator, promo, or blog. Different tiers and APY versus APR are not conflicts. See [Components](Components) for the grouping rules.

Planned continuation: index → retrieve → filter to the snapshot in effect at `as_of` (default: latest, `05_2026-09-28`) → `Answer` with `sources` / `confident` / `conflict_note`. `snapshot_as_of` already selects that snapshot by `taken_on`. An `as_of` of 2026-05-31 selects `02_2026-05-19_recrawl`, not the June crawl.

See [Flow Diagrams](Flow-Diagrams), [Components](Components), and [Backend Implementation](Backend-Implementation).

## Screenshots

![Ingestion unit tests, 13 ok](images/ingest-unit-tests.png)

![Five-snapshot smoke: 3294 pages, 13663 facts, smoke ok](images/ingest-five-snapshot-smoke.png)

![Conflict resolution self-test and five-snapshot conflicts](images/conflicts-selftest.png)
