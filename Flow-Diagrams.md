# Flow Diagrams

> **Implementation status (2026-10-24 PT):** the repo has only the `main` branch (README + docs) and no pull requests yet. The Cursor cloud agent ([session](https://cursor.com/agents/bc-1f8c6c8f-dca4-5edb-a673-3d21abc4824a)) works on a branch and delivers by PR. Everything below that describes the solution is **planned** unless it is marked as kit-provided. These diagrams show the planned design.

## Snapshot ingestion ([#2](https://github.com/ram290476/credit-union-knowledge-system/issues/2))
```mermaid
flowchart LR
  Z[snapshots_zip/*.zip] -->|scorer unpacks| F[snapshots/NN_date/manifest.json + pages/*.md]
  F --> S[Snapshot objects, oldest first]
  S --> I["ks.ingest(snapshot)"]
  I --> P[Parse pages into passages + facts]
  P --> V[(Versioned store: url, snapshot_id, taken_on)]
  V --> X[Index]
```

## Conflict resolution ([#3](https://github.com/ram290476/credit-union-knowledge-system/issues/3))
```mermaid
flowchart TD
  A[Facts across pages and snapshots] --> B[Group by topic + qualifiers: term, tier, rate vs APY, personal vs business]
  B --> C{Values differ within the same qualifiers?}
  C -- no --> D[Not a conflict]
  C -- yes --> E[Rank: authoritative rate page > calculator/blog/press release; newer snapshot > older; drop expired promos]
  E --> F["Conflict(topic, values, sources, resolution, reason)"]
```

## Question answering ([#4](https://github.com/ram290476/credit-union-knowledge-system/issues/4))
```mermaid
flowchart TD
  Q["answer(question, as_of)"] --> R[Retrieve candidates]
  R --> T{as_of given?}
  T -- yes --> U[Use the latest snapshot on or before as_of]
  T -- no --> L[Use the latest snapshot 05_2026-09-28]
  U --> K[Resolve conflicts]
  L --> K
  K --> S{Supported?}
  S -- yes --> A["Answer(text, sources, confident=True, conflict_note)"]
  S -- no --> N["Answer('Not listed; please contact us', confident=False)"]
```

## Evaluation ([#5](https://github.com/ram290476/credit-union-knowledge-system/issues/5))
```mermaid
flowchart LR
  E[eval/public_eval.jsonl] --> H[harness/run_eval.py --submission dir]
  H --> B["build(), ingest x5, answer x40, conflicts()"]
  B --> SC[scoring.py: accuracy 55, conflicts 15, consistency 15, speed 15]
  SC --> M[Read misses, iterate]
```
