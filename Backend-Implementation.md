# Backend Implementation

> **Implementation status (2026-10-24 PT):** snapshot ingestion is on `main` via [PR #12](https://github.com/ram290476/credit-union-knowledge-system/pull/12) ([`b56b20c`](https://github.com/ram290476/credit-union-knowledge-system/commit/b56b20cacb52b601e5647d382195cd65e4b87504)). `conflicts()` is implemented via [PR #13](https://github.com/ram290476/credit-union-knowledge-system/pull/13) ([`518121c`](https://github.com/ram290476/credit-union-knowledge-system/commit/518121cd7e538ac66cc5300ebb83876b3c169d90)). `answer()` is still the abstaining stub ([#4](https://github.com/ram290476/credit-union-knowledge-system/issues/4)). The Cursor cloud agent ([session](https://cursor.com/agents/bc-1f8c6c8f-dca4-5edb-a673-3d21abc4824a)) delivers the rest by PR.

## Jobs
- **Ingestion** (implemented, [#2](https://github.com/ram290476/credit-union-knowledge-system/issues/2)): `ingest()` records one snapshot per call. The scorer calls it five times, oldest first. A local run of all five kit snapshots finished in 6.684 seconds (limit is 30 minutes total; ingest is not part of the speed score). Re-ingesting the same `snapshot_id` replaces that snapshot.
- **Indexing** (planned, [#4](https://github.com/ram290476/credit-union-knowledge-system/issues/4)): lookup structures so `answer()` stays at or under 2 seconds. Not built. The versioned store is the input those structures will read.
- **Evaluation** (kit-provided runner, [#5](https://github.com/ram290476/credit-union-knowledge-system/issues/5)): `python harness/run_eval.py --submission <dir> --eval eval/public_eval.jsonl`.

## What ingest stores
`knowledge/system.py` owns a `knowledge/store.py` `VersionedStore`.

- Pages: url, canonical url, title, markdown, fetched_at, content hash, headings (`knowledge/models.py` `PageDocument`).
- Passages: section, text, kind (`prose` or `table`).
- Facts: section, label, metric, raw value, number, unit, qualifiers, excerpt, and a template with amounts blanked (`knowledge/parse.py`).
- Per snapshot: page, passage, and fact counts, plus added / removed / changed / unchanged canonical URLs versus the previous snapshot by date.

`knowledge/snapshot_loader.py` is the offline reader for `manifest.json` plus `pages/*.md`. The harness does not need it; `scripts/smoke_snapshots.py` and the unit tests do.

## Services (in-process)
There is no network service and no API key. The scorer imports `solution.py` and calls `build()`.

- `conflicts()` ([#3](https://github.com/ram290476/credit-union-knowledge-system/issues/3), `knowledge/conflicts.py`) returns one `Conflict` per disagreeing fact group: topic, the competing values, one source per value, the winning value, and a reason that names the snapshot, date, and URL. The winner is the newest snapshot, then the higher-authority page. Tiers, APY versus APR, and illustrative examples are excluded. The kit self-test resolves the 6-month certificate from 2.95% to 3.50%. The five website snapshots produce 25 conflicts.
- `answer()` ([#4](https://github.com/ram290476/credit-union-knowledge-system/issues/4)) still returns `confident=False` and the text "I don't know; that isn't listed. Please contact us." with no sources and no digits.

## Storage
In memory, built from snapshots the scorer unpacks into `snapshots/NN_date/` (`manifest.json` with url/title/fetched_at + `pages/*.md`). No live website calls. The real snapshots are not committed. CI uses five synthetic snapshots in `tests/fixtures/snapshots/`.

## APIs (fixed by `harness/contract.py`)
- `build() -> KnowledgeSystem`
- `ingest(snapshot: Snapshot) -> None`
- `answer(question: str, as_of: Optional[str]) -> Answer`
- `conflicts() -> list[Conflict]`

`solution.py`, `requirements.txt` (stdlib only; ruff is in `requirements-dev.txt`), and `NOTES.md` are on `main`. `.github/workflows/validate.yml` runs ruff, the unit tests, and the fixture smoke on every pull request and on pushes to `main`.

## Screenshots

![Ingestion unit tests, 13 ok](images/ingest-unit-tests.png)

![Five-snapshot smoke: 3294 pages, 13663 facts, smoke ok](images/ingest-five-snapshot-smoke.png)

![Conflict resolution self-test and five-snapshot conflicts](images/conflicts-selftest.png)
