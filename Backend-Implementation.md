# Backend Implementation

> **Implementation status (2026-10-24 PT):** the repo has only the `main` branch (README + docs) and no pull requests yet. The Cursor cloud agent ([session](https://cursor.com/agents/bc-1f8c6c8f-dca4-5edb-a673-3d21abc4824a)) works on a branch and delivers by PR. Everything below that describes the solution is **planned** unless it is marked as kit-provided. No solution code exists on `main` yet. This page will be updated from the agent's PR.

## Jobs
- **Ingestion** (planned, [#2](https://github.com/ram290476/credit-union-knowledge-system/issues/2)): `ingest()` is called 5×, oldest first. It must finish within 30 min in total (not timed for scoring).
- **Indexing** (planned, [#2](https://github.com/ram290476/credit-union-knowledge-system/issues/2)/[#4](https://github.com/ram290476/credit-union-knowledge-system/issues/4)): build lookup structures during ingest so that `answer()` stays ≤2 s.
- **Evaluation** (kit-provided runner, [#5](https://github.com/ram290476/credit-union-knowledge-system/issues/5)): `python harness/run_eval.py --submission <dir> --eval eval/public_eval.jsonl`.

## Services (planned, in-process)
Retriever, conflict resolver ([#3](https://github.com/ram290476/credit-union-knowledge-system/issues/3)), answer generator ([#4](https://github.com/ram290476/credit-union-knowledge-system/issues/4)). There is no network service: the scorer imports `solution.py` directly.

## Storage
Planned to be in memory, built from snapshots that the scorer unpacks into `snapshots/NN_date/` (`manifest.json` with url/title/fetched_at + `pages/*.md`). No live website calls are allowed.

## APIs (fixed by `harness/contract.py`)
- `build() -> KnowledgeSystem`
- `ingest(snapshot: Snapshot) -> None`
- `answer(question: str, as_of: Optional[str]) -> Answer`
- `conflicts() -> list[Conflict]`

Deliverables still to come: `solution.py` (outside `starter/`), `requirements.txt` (clean Python 3.11), `NOTES.md` (approach + any API keys).
