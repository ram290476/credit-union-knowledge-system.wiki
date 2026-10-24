# Credit Union Knowledge System

A knowledge system that knows **what's true now**. It reads five snapshots of a credit union's website (Dupaco, May–Sep 2026, ~640–705 pages each) that contradict each other. It has to answer members' questions with the current, correctly tiered value, cite its source, list contradictions, and say "I don't know" when the site doesn't say.

> **Implementation status (2026-10-24 PT):** ingestion ([#12](https://github.com/ram290476/credit-union-knowledge-system/pull/12)), conflict resolution ([#13](https://github.com/ram290476/credit-union-knowledge-system/pull/13)), answers ([#14](https://github.com/ram290476/credit-union-knowledge-system/pull/14)), and the practice score ([#15](https://github.com/ram290476/credit-union-knowledge-system/pull/15), [`f7f5ca3`](https://github.com/ram290476/credit-union-knowledge-system/commit/f7f5ca35024f84873624ef2fcac9c2be7e8001a6)) are on `main`. `run_eval.py` on the 40 public questions scored **0.969**. The build log ([#1](https://github.com/ram290476/credit-union-knowledge-system/issues/1)) stays open. The Cursor cloud agent ([session](https://cursor.com/agents/bc-1f8c6c8f-dca4-5edb-a673-3d21abc4824a)) delivered each piece by PR.

## The challenge (from the assignment PDF)
- Deliver a folder with `solution.py` exposing `build()`, which returns an object with three methods: `ingest(snapshot)`, `answer(question, as_of=None)` and `conflicts()`. The shapes come from `harness/contract.py`.
- Kit contents: `snapshots_zip/` (5 zips), `snapshots/README.md`, `eval/public_eval.jsonl` (40 practice questions), `starter/solution.py` (naive, scores ~0.09), `harness/` (`run_eval.py`, `scoring.py`, `contract.py`).
- Scoring on a hidden set: **accuracy 55%**, **conflicts 15%**, **consistency 15%**, **speed 15%**. Consistency and speed are multiplied by accuracy.
- Rules: answer only from the snapshots, no live calls. Each answer must finish in under 60 s and ingest in under 30 min. The submission needs `requirements.txt` and `NOTES.md`.

## Pages
1. [Home](Home)
2. [Architecture](Architecture)
3. [Flow Diagrams](Flow-Diagrams)
4. [Knowledge System Features](Knowledge-System-Features)
5. [Backend Implementation](Backend-Implementation)
6. [Harness](Harness)
7. [Components](Components)
8. [Validation](Validation)
9. [Build Log](Build-Log)

## Issues
- [#1 Build log](https://github.com/ram290476/credit-union-knowledge-system/issues/1)
- [#2 Snapshot ingestion](https://github.com/ram290476/credit-union-knowledge-system/issues/2)
- [#3 Conflict resolution](https://github.com/ram290476/credit-union-knowledge-system/issues/3)
- [#4 Answer generation with citations and abstention](https://github.com/ram290476/credit-union-knowledge-system/issues/4)
- [#5 Evaluation](https://github.com/ram290476/credit-union-knowledge-system/issues/5)
