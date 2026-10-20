# Build the judgment set

For each query, keep the query text, inclusion reason, answerability, and IDs of evidence that a reader could use to answer it. A passage that mentions the right product but describes a superseded policy is a hard negative. Store the reason alongside the judgment so a future reviewer can reproduce it.

For a simple lookup, tag interchangeable passages with one evidence ID. For “compare the return periods for standard and custom orders”, assign one evidence ID to each required fact. A passage can provide multiple facts. If one passage supports either fact ambiguously, inspect the surrounding text before assigning both.

Pool baseline and candidate hits to at least the evaluated depth. Judge against the same snapshot with system names and ranks hidden. Mark uncovered results as unjudged. Show their count or fraction by run and revisit a comparison when one run has markedly lower coverage.

Keep unanswerable queries as a separate slice. A retriever that always fills ten slots cannot demonstrate correct abstention through the mere presence of results. Evaluate a decision such as a score threshold only when the system has one.
