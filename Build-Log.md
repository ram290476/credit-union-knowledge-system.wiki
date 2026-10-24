# Build Log

A dated log of progress and decisions (moved from `docs/BUILD_LOG.md` on main). Tracking issue: [#1 Build log](https://github.com/ram290476/credit-union-knowledge-system/issues/1).

## Challenge
Build a knowledge system that knows what's true *now*. The input is five snapshots of a credit union's website. The system must answer questions accurately, resolve conflicting information across snapshots, cite its sources, and recognise when an answer isn't available. The kit includes the requirements PDF, snapshots, practice questions, starter code and scoring tools. Deliverable: solution code in a public GitHub repo.

## 2026-10-24 (PT): setup
- **Repo setup:** created the public repo `ram290476/credit-union-knowledge-system` with an initial README.
- **Cloud coding environment:** launched a Cursor cloud coding agent on a Cursor-managed Linux VM ([agent](https://cursor.com/agents/bc-1f8c6c8f-dca4-5edb-a673-3d21abc4824a)) with the assignment PDF and the participant kit. It works on a branch and delivers by pull request.
- **Docs scaffolding:** build log, build-log issue [#1](https://github.com/ram290476/credit-union-knowledge-system/issues/1), and work-item issues [#2](https://github.com/ram290476/credit-union-knowledge-system/issues/2) (ingestion), [#3](https://github.com/ram290476/credit-union-knowledge-system/issues/3) (conflict resolution), [#4](https://github.com/ram290476/credit-union-knowledge-system/issues/4) (answer generation), [#5](https://github.com/ram290476/credit-union-knowledge-system/issues/5) (evaluation).

## 2026-10-24 (PT): wiki restructure
- Created a multi-page wiki: [Home](Home), [Architecture](Architecture), [Flow Diagrams](Flow-Diagrams), [Knowledge System Features](Knowledge-System-Features), [Backend Implementation](Backend-Implementation), [Harness](Harness), [Components](Components), Build Log (this page, created last), plus a sidebar.
- Moved the Build Log from `docs/BUILD_LOG.md` to this page. The file on main now points here.
- Status at the time of writing: only the `main` branch, no PRs. Solution code has not landed yet, so the wiki marks all solution components as planned.

## 2026-10-24 (PT): snapshot ingestion merged

[#2](https://github.com/ram290476/credit-union-knowledge-system/issues/2) is on `main`.

- Pull request: [#12](https://github.com/ram290476/credit-union-knowledge-system/pull/12)
- Squash commit: [`b56b20c`](https://github.com/ram290476/credit-union-knowledge-system/commit/b56b20cacb52b601e5647d382195cd65e4b87504) — `Ingest website snapshots into a versioned page and fact store. (#12)`
- `validate` passed on the PR and again on the push to `main`. No deploy or Terraform workflow exists, so there was no plan to cancel.

`ingest()` now keeps every page, passage, and qualified fact with its snapshot, date, and canonical URL. `answer()` still abstains and `conflicts()` still returns nothing. Component status: [Components](Components), [Architecture](Architecture), [Backend Implementation](Backend-Implementation).

![Ingestion unit tests, 13 ok](images/ingest-unit-tests.png)

![Five-snapshot smoke: 3294 pages, 13663 facts, smoke ok](images/ingest-five-snapshot-smoke.png)

## 2026-10-24 (PT): conflict resolution merged

[#3](https://github.com/ram290476/credit-union-knowledge-system/issues/3) is on `main`.

- Pull request: [#13](https://github.com/ram290476/credit-union-knowledge-system/pull/13)
- Squash commit: [`518121c`](https://github.com/ram290476/credit-union-knowledge-system/commit/518121cd7e538ac66cc5300ebb83876b3c169d90) — `Resolve disagreeing rates to the newest authoritative page. (#13)`
- `validate` passed on the PR (run [40125365805](https://github.com/ram290476/credit-union-knowledge-system/actions/runs/40125365805)) and again on the push to `main` (run [40125968678](https://github.com/ram290476/credit-union-knowledge-system/actions/runs/40125968678)). The only workflow is `validate`. No deploy or Terraform plan ran, so nothing was canceled.

`conflicts()` now returns disagreeing facts with a winning value and a reason. The kit self-test gold item (6-month certificate APY 2.95% versus 3.50%) resolves to 3.50% with F1 1.0. The five website snapshots produce 25 conflicts, including the 10-month jumbo special (4.00% APY) and the 60-month and 84-month auto rates (5.39% and 5.59% APR). `answer()` still abstains. Component status: [Components](Components), [Architecture](Architecture), [Backend Implementation](Backend-Implementation).

![Conflict resolution self-test and five-snapshot conflicts](images/conflicts-selftest.png)

## 2026-10-24 (PT): answers with citations or abstention merged

[#4](https://github.com/ram290476/credit-union-knowledge-system/issues/4) is on `main`.

- Pull request: [#14](https://github.com/ram290476/credit-union-knowledge-system/pull/14)
- Squash commit: [`5cc75dc`](https://github.com/ram290476/credit-union-knowledge-system/commit/5cc75dcc83cdc901466242fa104c8d6b7a038cae) — `Answer from the snapshot in effect, with citations or abstention. (#14)`
- `validate` passed on the PR (run [40126281462](https://github.com/ram290476/credit-union-knowledge-system/actions/runs/40126281462)) and again on the push to `main` (run [40126335246](https://github.com/ram290476/credit-union-knowledge-system/actions/runs/40126335246)). The only workflow is `validate`. No deploy or Terraform plan ran, so nothing was canceled.

`answer(question, as_of)` reads only the snapshot in effect. Rate answers keep term, tier, and model year and cite the page. A 7/1 ARM rate abstains with no digits. A local practice run of the 40 public questions scored 0.969. Writing that score into the README is [#5](https://github.com/ram290476/credit-union-knowledge-system/issues/5). Component status: [Components](Components), [Architecture](Architecture), [Backend Implementation](Backend-Implementation).

![Answers with citations, an as-of date, and abstention](images/answers-citations.png)

## 2026-10-24 (PT): practice score recorded

[#5](https://github.com/ram290476/credit-union-knowledge-system/issues/5) is on `main`.

- Pull request: [#15](https://github.com/ram290476/credit-union-knowledge-system/pull/15)
- Squash commit: [`f7f5ca3`](https://github.com/ram290476/credit-union-knowledge-system/commit/f7f5ca35024f84873624ef2fcac9c2be7e8001a6) — `Record the practice-question score from run_eval.py. (#15)`
- `validate` passed on the PR (run [40126659505](https://github.com/ram290476/credit-union-knowledge-system/actions/runs/40126659505)) and again on the push to `main` (run [40126734510](https://github.com/ram290476/credit-union-knowledge-system/actions/runs/40126734510)). The only workflow is `validate`. No deploy or Terraform plan ran.

`harness/run_eval.py` on the 40 public questions, with `ANTHROPIC_API_KEY` unset:

| Measure | Result |
|---|---|
| `qa_score` / `final_score` | 0.969 |
| Consistency | 1.0 |
| Speed | p95 0.15 s, score 1.0 |
| Ingest | 7.5 s |
| Stale-trap hits | 0 |
| Errors | 0 |

The public file has no conflicts gold set, so that pillar is omitted. Every category scored 1.00 except `list_completeness` (0.75). The miss is `dup-005` (weight 2.0): `must_include` is empty, so the deterministic scorer records correctness 0 unless the kit's optional judge runs. The answer still lists the certificate APYs. No practice answers are hard-coded. The build log issue ([#1](https://github.com/ram290476/credit-union-knowledge-system/issues/1)) stays open.

![Practice evaluation score 0.969](images/practice-eval.png)

## Plan going forward
1. Snapshot ingestion ([#2](https://github.com/ram290476/credit-union-knowledge-system/issues/2)): merged in [#12](https://github.com/ram290476/credit-union-knowledge-system/pull/12).
2. Conflict resolution ([#3](https://github.com/ram290476/credit-union-knowledge-system/issues/3)): merged in [#13](https://github.com/ram290476/credit-union-knowledge-system/pull/13).
3. Answer generation ([#4](https://github.com/ram290476/credit-union-knowledge-system/issues/4)): merged in [#14](https://github.com/ram290476/credit-union-knowledge-system/pull/14).
4. Evaluation ([#5](https://github.com/ram290476/credit-union-knowledge-system/issues/5)): merged in [#15](https://github.com/ram290476/credit-union-knowledge-system/pull/15). Public score 0.969.
5. Build log ([#1](https://github.com/ram290476/credit-union-knowledge-system/issues/1)): left open. This page is the log.

## Decision log
| Date | Decision | Why |
|---|---|---|
| 2026-10-24 | Use a cloud coding agent + PR workflow | Reproducible, reviewable history |
| 2026-10-24 | Move the build log and design docs to the GitHub wiki | Multi-page docs with navigation; keeps main focused on code |
| 2026-10-24 | Stdlib only for ingestion; no API keys and no network | The harness must run offline. Facts are structured so later steps do not re-parse markdown. |
| 2026-10-24 | Do not commit the real website snapshots | The assignment says not to redistribute them. CI smoke uses five synthetic snapshots with the same ids and dates. |
| 2026-10-24 | Blank amounts in the fact `template`, and keep balance tiers in the label | Later conflict grouping can compare the same statement without merging two tiers or an APY with an APR. |
| 2026-10-24 | `as_of` uses `taken_on`, and re-ingest replaces by `snapshot_id` | Out-of-order calls still resolve 2026-05-31 to `02_2026-05-19_recrawl`. |
| 2026-10-24 | Canonical URL: lower-case host, drop `www.`, drop the fragment, strip a trailing slash, keep the query | The same page lines up across the five crawls. |
| 2026-10-24 | Leave `answer()` and `conflicts()` as protocol stubs | [#3](https://github.com/ram290476/credit-union-knowledge-system/issues/3) and [#4](https://github.com/ram290476/credit-union-knowledge-system/issues/4) own those behaviors. The stub abstains and contains no digits. |
| 2026-10-24 | Group conflicts by metric, term, tier, and model-year window, not by product word | Product words split one rate change into several conflicts and hurt precision. Dividend is omitted because it tracks APY. |
| 2026-10-24 | Merge model-year windows only when the overlap is at least half the shorter window | 2023–2026 and 2024–2027 are the same shifted auto table. 2021–2023 does not chain into 2024–2027. |
| 2026-10-24 | Skip a group when the winning page lists more than one of the numbers | A rate menu, or Roth versus traditional on one page, is not a conflict. The winner is the newest snapshot, then the rate or fee path over a calculator, promo, or blog. |
| 2026-10-24 | Reject model-year spans longer than 12 years at parse time | A date such as 2026-09 was being read as a century-rolled model year and joining unrelated APR groups. |
| 2026-10-24 | `answer()` reads only `snapshot_as_of` | An as-of date must not mention a rate from a later crawl. 2026-05-31 stays on `02_2026-05-19_recrawl`. |
| 2026-10-24 | Prefer the official product path inside one snapshot | A calculator or switch page on the same crawl can still show the previous auto or mortgage table. |
| 2026-10-24 | Keep a dollar amount inside a descriptive program cell | A 30-year mortgage row labeled with "$100,000 or less" was being parsed as a money value, so the term disappeared. |
| 2026-10-24 | Take a publication date from the first 500 characters | A later date inside an older article was winning the branch-count boilerplate. |
| 2026-10-24 | Abstain with a fixed sentence and no digits | Unpublished rates (7/1 ARM, construction loan) must not guess. The scorer treats extra numbers as a failed refusal. |
| 2026-10-24 | Attach `conflict_note` only on a whole-token match | "2.50%" is not inside "12.50%". The note can name stale values; the answer text does not. |
| 2026-10-24 | No separate index | Scanning one snapshot's facts answered the practice set with a p95 of 0.15 seconds. |
| 2026-10-24 | Record 0.969 and leave `dup-005` to the optional judge | `must_include` is empty, so the deterministic scorer scores that item 0. Hard-coding the 40 practice answers would not help the hidden set. |
| 2026-10-24 | Do not run the public eval in CI | The website snapshots are not committed. `validate` keeps the synthetic five-snapshot smoke. |

### 2026-10-24 (PT): Validation page
- Added the [Validation](Validation) wiki page: the validate workflow, local commands, the practice evaluation (0.969, one miss dup-005, p95 0.15 s), the CI run history and the deploy note.
