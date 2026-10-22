---
name: ai-agent-skill-retrieval-evaluation
description: Compare ranked retrieval outputs against judged evidence for a search or RAG system. Use when evaluating a retriever, chunking change, or reranker on a fixed query set.
---

# Evaluate ranked retrieval

Ask what a successful retrieval must give the downstream reader. A lookup can succeed with one passage. A comparison may require evidence about both entities. Record that distinction before choosing a cutoff or metric.

1. Fix the query IDs, corpus snapshot, cutoff, and scoring unit. Map each returned passage to a stable evidence ID or document ID at the chosen granularity.
2. Build judgments independently of the run being scored. For comparisons, pool candidate passages from both runs and hide their source while judging. [Judgment design](references/judgments.md) covers partial evidence and unjudged hits.
3. Score the same queries and retain rank positions. Follow the [metric definitions](references/metrics.md) to handle duplicate hits, missing results, and answerable queries.
4. Compare per-query changes before reporting an average. For the largest regressions, inspect the first changed rank and the underlying passage. Separate an actual missed answer from a stale judgment.
5. Report query counts, coverage of judgments, the cutoff, and both gains and losses. If the corpus changed, record which judgments still resolve. Limit conclusions to the query mix and evidence granularity actually tested.
