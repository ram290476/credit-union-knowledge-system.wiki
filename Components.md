# Components

> **Implementation status (2026-10-24 PT):** snapshot ingestion is on `main` via [PR #12](https://github.com/ram290476/credit-union-knowledge-system/pull/12) ([`b56b20c`](https://github.com/ram290476/credit-union-knowledge-system/commit/b56b20cacb52b601e5647d382195cd65e4b87504)). The loader, parser, and versioned store below are implemented. Indexing, retrieval, answering, abstention, and conflict resolution are still planned. The Cursor cloud agent ([session](https://cursor.com/agents/bc-1f8c6c8f-dca4-5edb-a673-3d21abc4824a)) delivers each remaining piece by PR.

| Component | Description | Responsibility | Status | Issue |
|---|---|---|---|---|
| Snapshot loader | Receives `Snapshot`s from the scorer | Accept each snapshot and record `snapshot_id` / `taken_on` | Implemented | [#2](https://github.com/ram290476/credit-union-knowledge-system/issues/2) |
| Parser | Markdown → passages/facts | Extract values with qualifiers (term, tier, rate/APY, product) | Implemented | [#2](https://github.com/ram290476/credit-union-knowledge-system/issues/2) |
| Versioned store | History of facts | Keep every value with its URL, snapshot and date | Implemented | [#2](https://github.com/ram290476/credit-union-knowledge-system/issues/2) |
| Indexer | Lookup structures | Precompute for ≤2 s answers | Planned | [#4](https://github.com/ram290476/credit-union-knowledge-system/issues/4) |
| Retriever | Candidate search | Find the relevant passages for a question | Planned | [#4](https://github.com/ram290476/credit-union-knowledge-system/issues/4) |
| Temporal filter | `as_of` handling | Choose the snapshot in effect on the date | Planned | [#4](https://github.com/ram290476/credit-union-knowledge-system/issues/4) |
| Conflict resolver | Contradiction detection | Separate tiers from conflicts; pick the winner with a reason; feed `conflicts()` | Planned | [#3](https://github.com/ram290476/credit-union-knowledge-system/issues/3) |
| Answer generator | Member-facing answer | Single correct value, sources, `conflict_note` | Planned | [#4](https://github.com/ram290476/credit-union-knowledge-system/issues/4) |
| Abstention gate | Honesty check | Return `confident=False` when the answer is unsupported | Planned | [#4](https://github.com/ram290476/credit-union-knowledge-system/issues/4) |
| Evaluator | Kit scorer | `run_eval.py` + `scoring.py` | Kit-provided | [#5](https://github.com/ram290476/credit-union-knowledge-system/issues/5) |

The store already records `taken_on` and exposes `snapshot_as_of`. `answer()` does not use that filter yet; that wiring is [#4](https://github.com/ram290476/credit-union-knowledge-system/issues/4).

## Snapshot ingestion behavior

`solution.py` `build()` returns `knowledge.system.KnowledgeSystem`. `ingest()` delegates to `knowledge.store.VersionedStore`.

- **Loader** (`knowledge/snapshot_loader.py`, `load_snapshot_dir`): reads `manifest.json` and the listed markdown pages. A page path that escapes the snapshot directory is refused. The scorer passes `Snapshot` objects directly; the loader is for local smoke runs.
- **Parser** (`knowledge/parse.py`): splits markdown into passages and qualified facts. Table headers tag APY, APR, dividend, rate, and fee. Balance-tier cells stay in the row label and in a `tier:` qualifier, so two savings tiers do not share a label. Prose percents take the metric from nearby words. Illustrative sentences are tagged `example`. Each fact stores a `template` with amounts blanked for later comparison.
- **Store** (`knowledge/store.py`): keeps every page, passage, and fact with snapshot id, date, canonical URL, and a SHA-256 of the raw markdown. Canonical URLs lower-case the host, drop `www.`, drop the fragment, and strip a trailing slash. Re-ingesting the same `snapshot_id` replaces that snapshot. Added, changed, removed, and unchanged URLs are computed against the previous snapshot by `taken_on`, so ingest order does not matter. `snapshot_as_of(None)` is the newest snapshot; a date selects the latest `taken_on` on or before that date.
- **Stubs:** `answer()` returns an abstention with no digits. `conflicts()` returns `[]` until [#3](https://github.com/ram290476/credit-union-knowledge-system/issues/3).

The real website snapshots are not in git. CI smoke uses five synthetic snapshots under `tests/fixtures/snapshots/` with the same ids and dates as the kit. A local run against the kit snapshots stored 3,294 pages and 13,663 facts in 6.684 seconds. `as_of` 2026-05-31 resolved to `02_2026-05-19_recrawl`.

## Screenshots

Unit tests for parsing, history, `as_of`, and the contract stubs:

![Ingestion unit tests, 13 ok](images/ingest-unit-tests.png)

Smoke ingest of the five kit snapshots:

![Five-snapshot smoke: 3294 pages, 13663 facts, smoke ok](images/ingest-five-snapshot-smoke.png)
