# Score the ranked list

Choose k to match what the consumer receives. If a reader sees the top three passages, score at three even if the engine logs fifty. Truncate the actual ranked list first. A duplicate consumes a slot if that is how the list was served.

For each answerable query with at least one judged evidence requirement, compute:

- **Hit@k** equals 1 when any of the first k results supplies a required fact and 0 otherwise.
- **Evidence recall@k** is the number of distinct required facts covered in the first k results divided by the number required. A repeated fact contributes only once.
- **Reciprocal rank@k** is 1 divided by the rank of the first supporting result, or 0 if no supporting result occurs by k.

A missing result list scores zero if the system returned nothing. A missing log entry is a measurement gap. Record the difference. Macro-average per-query scores on the same eligible IDs for both runs. For paired deltas, subtract the baseline score from the candidate score for each query before summarizing. List ties as well as improvements and regressions.

Incomplete judgments make these observed scores conditional on the judged pool. When this matters, report how many top-k hits still need review and rerun after judgment.
