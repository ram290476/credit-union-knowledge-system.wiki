# Harness

## Cloud coding environment
- A Cursor cloud coding agent on a Cursor-managed Linux VM ([session](https://cursor.com/agents/bc-1f8c6c8f-dca4-5edb-a673-3d21abc4824a)). It received the assignment PDF and the participant kit.
- Workflow: work on a branch → pull request into `main`. Snapshot ingestion landed in [#12](https://github.com/ram290476/credit-union-knowledge-system/pull/12). Conflict resolution landed in [#13](https://github.com/ram290476/credit-union-knowledge-system/pull/13). Answers landed in [#14](https://github.com/ram290476/credit-union-knowledge-system/pull/14).
- Standard workflow for new work is in [`AGENTS.md`](https://github.com/ram290476/credit-union-knowledge-system/blob/main/AGENTS.md). Wiki-update rule added in [#8](https://github.com/ram290476/credit-union-knowledge-system/issues/8) and amended in [#10](https://github.com/ram290476/credit-union-knowledge-system/issues/10) (2026-10-24).

## Kit scoring harness (provided)
- `harness/contract.py`: the dataclasses and the protocol.
- `harness/run_eval.py`: unpacks the snapshots on the first run, drives build/ingest/answer/conflicts, and prints the score.
- `harness/scoring.py`: must_include / must_not_include checks, source bonus, conflicts, consistency, speed.
- `harness/selftest`: the kit's self-test.
- Python 3.9+ locally. Grading uses Python 3.11 and the organizers' own copy of harness/eval, so changing them has no effect.

## Tools / frameworks
Python. The stack inside `solution.py` is open (rules, embeddings, LLM); the choice is **planned** and will be recorded in `NOTES.md` and the [Build Log](Build-Log).

## CI
`.github/workflows/validate.yml` runs ruff, unit tests, and a five-snapshot fixture smoke on pull requests and on pushes to `main` ([#12](https://github.com/ram290476/credit-union-knowledge-system/pull/12)). Running the public eval in CI is still [#5](https://github.com/ram290476/credit-union-knowledge-system/issues/5).

## Dev & test loop
Implement → run the public eval → read the missed questions → iterate → open a PR.
