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

## Plan going forward
1. Snapshot ingestion ([#2](https://github.com/ram290476/credit-union-knowledge-system/issues/2)): parse the five snapshots into dated, page-level documents with source metadata.
2. Conflict resolution ([#3](https://github.com/ram290476/credit-union-knowledge-system/issues/3)): detect facts that differ across snapshots and prefer the most recent authoritative source, recording why.
3. Answer generation ([#4](https://github.com/ram290476/credit-union-knowledge-system/issues/4)): retrieve, answer with citations (snapshot + page), and abstain when unsupported.
4. Evaluation ([#5](https://github.com/ram290476/credit-union-knowledge-system/issues/5)): run the kit's scoring tools on the practice questions and iterate.
5. Docs: README with setup, architecture, decisions and score.

## Decision log
| Date | Decision | Why |
|---|---|---|
| 2026-10-24 | Use a cloud coding agent + PR workflow | Reproducible, reviewable history |
| 2026-10-24 | Move the build log and design docs to the GitHub wiki | Multi-page docs with navigation; keeps main focused on code |
