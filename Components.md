# Components

> **Implementation status (2026-10-24 PT):** snapshot ingestion is on `main` via [PR #12](https://github.com/ram290476/credit-union-knowledge-system/pull/12) ([`b56b20c`](https://github.com/ram290476/credit-union-knowledge-system/commit/b56b20cacb52b601e5647d382195cd65e4b87504)). Conflict resolution is on `main` via [PR #13](https://github.com/ram290476/credit-union-knowledge-system/pull/13) ([`518121c`](https://github.com/ram290476/credit-union-knowledge-system/commit/518121cd7e538ac66cc5300ebb83876b3c169d90)). Indexing, retrieval, answering, and abstention are still planned ([#4](https://github.com/ram290476/credit-union-knowledge-system/issues/4)). The Cursor cloud agent ([session](https://cursor.com/agents/bc-1f8c6c8f-dca4-5edb-a673-3d21abc4824a)) delivers each remaining piece by PR.

| Component | Description | Responsibility | Status | Issue |
|---|---|---|---|---|
| Snapshot loader | Receives `Snapshot`s from the scorer | Accept each snapshot and record `snapshot_id` / `taken_on` | Implemented | [#2](https://github.com/ram290476/credit-union-knowledge-system/issues/2) |
| Parser | Markdown → passages/facts | Extract values with qualifiers (term, tier, rate/APY, product) | Implemented | [#2](https://github.com/ram290476/credit-union-knowledge-system/issues/2) |
| Versioned store | History of facts | Keep every value with its URL, snapshot and date | Implemented | [#2](https://github.com/ram290476/credit-union-knowledge-system/issues/2) |
| Indexer | Lookup structures | Precompute for ≤2 s answers | Planned | [#4](https://github.com/ram290476/credit-union-knowledge-system/issues/4) |
| Retriever | Candidate search | Find the relevant passages for a question | Planned | [#4](https://github.com/ram290476/credit-union-knowledge-system/issues/4) |
| Temporal filter | `as_of` handling | Choose the snapshot in effect on the date | Planned | [#4](https://github.com/ram290476/credit-union-knowledge-system/issues/4) |
| Conflict resolver | Contradiction detection | Separate tiers from conflicts; pick the winner with a reason; feed `conflicts()` | Implemented | [#3](https://github.com/ram290476/credit-union-knowledge-system/issues/3) |
| Answer generator | Member-facing answer | Single correct value, sources, `conflict_note` | Planned | [#4](https://github.com/ram290476/credit-union-knowledge-system/issues/4) |
| Abstention gate | Honesty check | Return `confident=False` when the answer is unsupported | Planned | [#4](https://github.com/ram290476/credit-union-knowledge-system/issues/4) |
| Evaluator | Kit scorer | `run_eval.py` + `scoring.py` | Kit-provided | [#5](https://github.com/ram290476/credit-union-knowledge-system/issues/5) |

The store already records `taken_on` and exposes `snapshot_as_of`. `answer()` does not use that filter yet; that wiring is [#4](https://github.com/ram290476/credit-union-knowledge-system/issues/4).

## Snapshot ingestion behavior

`solution.py` `build()` returns `knowledge.system.KnowledgeSystem`. `ingest()` delegates to `knowledge.store.VersionedStore`.

- **Loader** (`knowledge/snapshot_loader.py`, `load_snapshot_dir`): reads `manifest.json` and the listed markdown pages. A page path that escapes the snapshot directory is refused. The scorer passes `Snapshot` objects directly; the loader is for local smoke runs.
- **Parser** (`knowledge/parse.py`): splits markdown into passages and qualified facts. Table headers tag APY, APR, dividend, rate, and fee. Balance-tier cells stay in the row label and in a `tier:` qualifier, so two savings tiers do not share a label. Prose percents take the metric from nearby words. Illustrative sentences are tagged `example`. Each fact stores a `template` with amounts blanked for later comparison.
- **Store** (`knowledge/store.py`): keeps every page, passage, and fact with snapshot id, date, canonical URL, and a SHA-256 of the raw markdown. Canonical URLs lower-case the host, drop `www.`, drop the fragment, and strip a trailing slash. Re-ingesting the same `snapshot_id` replaces that snapshot. Added, changed, removed, and unchanged URLs are computed against the previous snapshot by `taken_on`, so ingest order does not matter. `snapshot_as_of(None)` is the newest snapshot; a date selects the latest `taken_on` on or before that date.
- **Answer stub:** `answer()` still returns an abstention with no digits until [#4](https://github.com/ram290476/credit-union-knowledge-system/issues/4). `conflicts()` is implemented below.

## Conflict resolution behavior

`KnowledgeSystem.conflicts()` calls `knowledge/conflicts.py` `resolve_conflicts`. It compares facts already stored by `ingest`.

- A comparable group is one metric among APY, APR, fee, and rate, plus the same term, balance tier, jumbo/special flag, Roth versus traditional flag, and model-year window. Dividend is not compared on its own because it moves with the APY. APY is not compared with APR. A different balance tier is not a conflict.
- Model-year windows that overlap by at least half of the shorter window are one group, so a calculator still showing 2023–2026 lines up with a rate sheet showing 2024–2027. Windows that barely touch stay separate. Spans longer than 12 years are rejected while parsing, so a date such as 2026-09 is not a model year.
- Facts tagged `example`, labels longer than 120 characters, and facts with more than one term or model window are left out. A spread of more than eight points is treated as two offers. Loose facts with no term, tier, or model window conflict only when the same canonical URL and the same blanked template change.
- A conflict is reported only when there are two to four distinct numbers and the winning page states exactly one of them. A rate menu, or Roth and traditional rows on the same page, is not a conflict.
- The winner is the value on the newest `taken_on`. On that date, a path containing rate, fee, or pricing outranks a path containing calculator, promo, news, blog, guidance, learn, article, offer, or switch. The resolution string is that value. The reason names the snapshot id, date, URL, and the other values. Each distinct value gets one `Source`.

On the kit self-test the only gold conflict is the 6-month certificate APY, 2.95% versus 3.50%, resolved to 3.50% (F1 1.0). On the five website snapshots the same function reports 25 conflicts, including the 10-month jumbo special certificate APY (3.90% to 4.00%) and the 60-month and 84-month auto APR tables (5.39% and 5.59% on the rate sheet, ahead of the older calculator figures).

The real website snapshots are not in git. CI smoke uses five synthetic snapshots under `tests/fixtures/snapshots/` with the same ids and dates as the kit. A local run against the kit snapshots stored 3,294 pages and 13,663 facts in 6.684 seconds. `as_of` 2026-05-31 resolved to `02_2026-05-19_recrawl`.

## Screenshots

Unit tests for parsing, history, `as_of`, and the contract stubs:

![Ingestion unit tests, 13 ok](images/ingest-unit-tests.png)

Smoke ingest of the five kit snapshots:

![Five-snapshot smoke: 3294 pages, 13663 facts, smoke ok](images/ingest-five-snapshot-smoke.png)

Conflict-resolution unit tests, the self-test gold item, and three resolutions from the five website snapshots:

![Conflict resolution self-test and five-snapshot conflicts](images/conflicts-selftest.png)
