# Validation

How this project is validated: the CI `validate` workflow, the same checks run locally, the kit's practice evaluation, and the CI run history. Related: [Harness](Harness), [Build Log](Build-Log), issue [#5](https://github.com/ram290476/credit-union-knowledge-system/issues/5).

## 1. The `validate` workflow
File: [`.github/workflows/validate.yml`](https://github.com/ram290476/credit-union-knowledge-system/blob/main/.github/workflows/validate.yml) (added in [PR #12](https://github.com/ram290476/credit-union-knowledge-system/pull/12)).

**Triggers:** every `pull_request`, and every `push` to `main`.

**Runs** on `ubuntu-latest` with Python 3.11:

| Step | Command |
|---|---|
| Install dev tools | `python -m pip install -r requirements-dev.txt` |
| Lint | `ruff check .` |
| Format check | `ruff format --check .` |
| Unit tests | `python -m unittest discover -s tests -v` |
| Smoke run over the five snapshots | `python scripts/smoke_snapshots.py` |

The smoke run ingests the five fixture snapshots in `tests/fixtures/snapshots/` (same ids and dates as the kit, invented pages). It requires exactly 5 snapshots, checks that `as_of 2026-05-31` resolves to `02_2026-05-19_recrawl` and that the latest is `05_2026-09-28_latest`, and fails if any pages were dropped.

Per [`AGENTS.md`](https://github.com/ram290476/credit-union-knowledge-system/blob/main/AGENTS.md), a PR is squash-merged only after `validate` passes.

## 2. Run validation locally
Python 3.9+ (CI and grading use 3.11). No runtime dependencies or API keys.

```bash
python -m pip install -r requirements-dev.txt
ruff check .
ruff format --check .
python -m unittest discover -s tests -v
python scripts/smoke_snapshots.py
```

Smoke against the real kit snapshots (not committed; the kit must not be redistributed):

```bash
python scripts/smoke_snapshots.py --snapshots /path/to/kit/snapshots --min-facts 500
```

## 3. Evaluation method
The kit's scorer runs the system against its **40 public practice questions**. This is not in CI, because the website snapshots are not committed.

```bash
python /path/to/kit/harness/run_eval.py \
  --submission . \
  --snapshots /path/to/kit/snapshots \
  --eval /path/to/kit/eval/public_eval.jsonl \
  --out /tmp/eval-out
```

Recorded result (2026-10-24, `ANTHROPIC_API_KEY` unset, [PR #15](https://github.com/ram290476/credit-union-knowledge-system/pull/15)):

| Metric | Result |
|---|---|
| Final score | **0.969** |
| Misses | 1: `dup-005` (weight 2.0) |
| p95 answer time | **0.15 s** (speed score 1.0) |
| Consistency | 1.0 |
| Stale-value hits / errors | 0 / 0 |
| Ingest time (real kit) | 7.5 s |
| Conflicts | Not scored (no conflicts gold set in the public file) |

`dup-005` has an empty `must_include` list, so the deterministic scorer records 0 unless the kit's optional LLM judge runs. The answer still lists the certificate APYs. No practice answers are hard-coded.

![Practice evaluation score 0.969](images/practice-eval.png)

## 4. CI run history
All 12 `validate` runs succeeded on 2026-10-24 (times PT).

| PR | Work item | PR run | `main` run | Merge commit |
|---|---|---|---|---|
| [#12](https://github.com/ram290476/credit-union-knowledge-system/pull/12) | Snapshot ingestion ([#2](https://github.com/ram290476/credit-union-knowledge-system/issues/2)) | [40124334157](https://github.com/ram290476/credit-union-knowledge-system/actions/runs/40124334157) (12:13 PM) | [40124388225](https://github.com/ram290476/credit-union-knowledge-system/actions/runs/40124388225) (12:14 PM) | `b56b20c` |
| [#13](https://github.com/ram290476/credit-union-knowledge-system/pull/13) | Conflict resolution ([#3](https://github.com/ram290476/credit-union-knowledge-system/issues/3)) | [40125365805](https://github.com/ram290476/credit-union-knowledge-system/actions/runs/40125365805) (12:27 PM) | [40125968678](https://github.com/ram290476/credit-union-knowledge-system/actions/runs/40125968678) (12:35 PM) | `518121c` |
| [#14](https://github.com/ram290476/credit-union-knowledge-system/pull/14) | Answers, citations, abstention ([#4](https://github.com/ram290476/credit-union-knowledge-system/issues/4)) | [40126281462](https://github.com/ram290476/credit-union-knowledge-system/actions/runs/40126281462) (12:39 PM) | [40126335246](https://github.com/ram290476/credit-union-knowledge-system/actions/runs/40126335246) (12:40 PM) | `5cc75dc` |
| [#15](https://github.com/ram290476/credit-union-knowledge-system/pull/15) | Evaluation ([#5](https://github.com/ram290476/credit-union-knowledge-system/issues/5)) | [40126659505](https://github.com/ram290476/credit-union-knowledge-system/actions/runs/40126659505) (12:44 PM) | [40126734510](https://github.com/ram290476/credit-union-knowledge-system/actions/runs/40126734510) (12:45 PM) | `f7f5ca3` |
| [#17](https://github.com/ram290476/credit-union-knowledge-system/pull/17) | Issue as source of truth ([#16](https://github.com/ram290476/credit-union-knowledge-system/issues/16)) | [40126825095](https://github.com/ram290476/credit-union-knowledge-system/actions/runs/40126825095) (12:46 PM) | [40126857589](https://github.com/ram290476/credit-union-knowledge-system/actions/runs/40126857589) (12:47 PM) | `4fc041a` (12:47 PM) |
| [#19](https://github.com/ram290476/credit-union-knowledge-system/pull/19) | AGENTS.md step 4 CI text ([#18](https://github.com/ram290476/credit-union-knowledge-system/issues/18)) | [40127156190](https://github.com/ram290476/credit-union-knowledge-system/actions/runs/40127156190) (12:51 PM) | [40127187107](https://github.com/ram290476/credit-union-knowledge-system/actions/runs/40127187107) (12:51 PM) | `ea53b88` (12:51 PM) |

Latest `main` run (`ea53b88`): lint "All checks passed!", format "36 files already formatted", unit tests "Ran 25 tests" OK, smoke "smoke ok" (5 snapshots, 16 pages, 11 passages, 43 facts).

## 5. Deploy plan
This repo has **no deploy workflow** (`validate.yml` is the only workflow) and no Terraform. Step 7 of `AGENTS.md` (the deploy destroy check) has nothing to check yet. It applies once deploy infrastructure exists.
