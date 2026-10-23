# Retrieval evaluation skill

Use this skill to compare the evidence returned by two ranked search runs. Supply the query set, ranked result IDs, judgments, and the number of results a user or model sees.

Clone this repository into your agent’s skills directory, keeping the repository name as the folder name. The entry point is [SKILL.md](SKILL.md). The [worked comparison](examples/returns-search.md) shows how a ranking change can improve coverage for one query and still lower the overall score.

**Example prompt**

> Use the retrieval evaluation skill to compare baseline.csv and candidate.csv at depth five against judgments.csv. Show which queries lost required evidence and where the first supporting passage moved.
