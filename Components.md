# Components

> **Implementation status (2026-10-24 PT):** the repo has only the `main` branch (README + docs) and no pull requests yet. The Cursor cloud agent ([session](https://cursor.com/agents/bc-1f8c6c8f-dca4-5edb-a673-3d21abc4824a)) works on a branch and delivers by PR. Everything below that describes the solution is **planned** unless it is marked as kit-provided. All components are planned unless they are marked as kit-provided.

| Component | Description | Responsibility | Status | Issue |
|---|---|---|---|---|
| Snapshot loader | Receives `Snapshot`s from the scorer | Accept the 5 snapshots in date order and record `snapshot_id`/`taken_on` | Planned | [#2](https://github.com/ram290476/credit-union-knowledge-system/issues/2) |
| Parser | Markdown → passages/facts | Extract values with qualifiers (term, tier, rate/APY, product) | Planned | [#2](https://github.com/ram290476/credit-union-knowledge-system/issues/2) |
| Versioned store | History of facts | Keep every value with its URL, snapshot and date | Planned | [#2](https://github.com/ram290476/credit-union-knowledge-system/issues/2) |
| Indexer | Lookup structures | Precompute for ≤2 s answers | Planned | [#4](https://github.com/ram290476/credit-union-knowledge-system/issues/4) |
| Retriever | Candidate search | Find the relevant passages for a question | Planned | [#4](https://github.com/ram290476/credit-union-knowledge-system/issues/4) |
| Temporal filter | `as_of` handling | Choose the snapshot in effect on the date | Planned | [#4](https://github.com/ram290476/credit-union-knowledge-system/issues/4) |
| Conflict resolver | Contradiction detection | Separate tiers from conflicts; pick the winner with a reason; feed `conflicts()` | Planned | [#3](https://github.com/ram290476/credit-union-knowledge-system/issues/3) |
| Answer generator | Member-facing answer | Single correct value, sources, `conflict_note` | Planned | [#4](https://github.com/ram290476/credit-union-knowledge-system/issues/4) |
| Abstention gate | Honesty check | Return `confident=False` when the answer is unsupported | Planned | [#4](https://github.com/ram290476/credit-union-knowledge-system/issues/4) |
| Evaluator | Kit scorer | `run_eval.py` + `scoring.py` | Kit-provided | [#5](https://github.com/ram290476/credit-union-knowledge-system/issues/5) |
