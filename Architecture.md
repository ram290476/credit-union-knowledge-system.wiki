# Architecture

> **Implementation status (2026-10-24 PT):** snapshot ingestion ([PR #12](https://github.com/ram290476/credit-union-knowledge-system/pull/12)), conflict resolution ([PR #13](https://github.com/ram290476/credit-union-knowledge-system/pull/13)), and answers with citations or abstention ([PR #14](https://github.com/ram290476/credit-union-knowledge-system/pull/14), [`5cc75dc`](https://github.com/ram290476/credit-union-knowledge-system/commit/5cc75dcc83cdc901466242fa104c8d6b7a038cae)) are on `main`. The practice score is 0.969, recorded in [PR #15](https://github.com/ram290476/credit-union-knowledge-system/pull/15) ([`f7f5ca3`](https://github.com/ram290476/credit-union-knowledge-system/commit/f7f5ca35024f84873624ef2fcac9c2be7e8001a6)). The Cursor cloud agent ([session](https://cursor.com/agents/bc-1f8c6c8f-dca4-5edb-a673-3d21abc4824a)) delivered each piece by PR.

## Fixed boundary (kit-provided)
The scorer calls `build()` and then calls `ingest()` once per snapshot, oldest first. After that it calls `answer(q, as_of)` for each question, then `conflicts()`. Only the dataclasses in `harness/contract.py` cross the boundary: `Page`, `Snapshot`, `Source`, `Answer`, `Conflict`. Internals can use any stack. `knowledge/contract_types.py` uses the harness types when `contract` is importable and otherwise local dataclasses with the same fields.

## Components
| Layer | Role | Status | Issue |
|---|---|---|---|
| Snapshot loader | Receives `Snapshot` objects (`snapshot_id`, `taken_on`, `pages`). `knowledge/snapshot_loader.py` loads a directory for smoke runs; `KnowledgeSystem.ingest` accepts the harness object. | Implemented | [#2](https://github.com/ram290476/credit-union-knowledge-system/issues/2) |
| Parser / fact extractor | `knowledge/parse.py` splits markdown into passages and qualified facts (product, term, tier, rate vs APY). It does not pick a winner. | Implemented | [#2](https://github.com/ram290476/credit-union-knowledge-system/issues/2) |
| Versioned store | `knowledge/store.py` keeps every page, passage, and fact with its URL, snapshot, and date, plus added/changed/removed URLs. | Implemented | [#2](https://github.com/ram290476/credit-union-knowledge-system/issues/2) |
| Indexer / retriever | `knowledge/answer.py` scans the facts and passages of the snapshot in effect. There is no separate index. | Implemented | [#4](https://github.com/ram290476/credit-union-knowledge-system/issues/4) |
| Conflict resolver | `knowledge/conflicts.py` groups facts by metric, term, tier, and model-year window, then picks the newest high-authority value and records why | Implemented | [#3](https://github.com/ram290476/credit-union-knowledge-system/issues/3) |
| Answer generator | `knowledge/answer.py` writes the winning value and its source, filters by `as_of`, and abstains when the snapshot does not say | Implemented | [#4](https://github.com/ram290476/credit-union-knowledge-system/issues/4) |
| Evaluator | Kit `run_eval.py` on the 40 public questions. Score 0.969 is in the README. `dup-005` stays 0 without the optional judge | Score recorded | [#5](https://github.com/ram290476/credit-union-knowledge-system/issues/5) |

## Data flow
snapshots (oldest → newest) → parse → versioned facts/passages → `answer()` and `conflicts()`. Both paths run today.

`answer(question, as_of)` calls `snapshot_as_of`, then filters that snapshot's facts and passages. The result is an `Answer` with `text`, `sources`, `confident`, and an optional `conflict_note`. When the snapshot does not state the fact, `confident` is false and the text has no digits. `as_of` of 2026-05-31 selects `02_2026-05-19_recrawl`, not the June crawl. The default is the latest snapshot, `05_2026-09-28`.

`conflicts()` compares stored facts that share a metric, term, tier, and model-year window. The winner is the value on the newest snapshot, and on that date the page whose path looks like a rate or fee sheet rather than a calculator, promo, or blog. Different tiers and APY versus APR are not conflicts. See [Components](Components).

See [Flow Diagrams](Flow-Diagrams), [Components](Components), and [Backend Implementation](Backend-Implementation).

## Screenshots

![Ingestion unit tests, 13 ok](images/ingest-unit-tests.png)

![Five-snapshot smoke: 3294 pages, 13663 facts, smoke ok](images/ingest-five-snapshot-smoke.png)

![Conflict resolution self-test and five-snapshot conflicts](images/conflicts-selftest.png)

![Answers with citations, an as-of date, and abstention](images/answers-citations.png)

![Practice evaluation score 0.969](images/practice-eval.png)
