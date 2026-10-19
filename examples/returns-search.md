# Evaluate the top three return-policy passages

The consumer sees three results. The fixed set has two answerable queries and all six distinct passages below have been judged. Letters identify passages. P supplies the standard window, Q supplies the custom window, and R supplies the exchange address. P2 restates P. X and Y are irrelevant.

| Query | Required evidence | Baseline | Candidate |
| --- | --- | --- | --- |
| Compare standard and custom windows | standard, custom | P, P2, X | X, Q, P |
| Where do I send an exchange? | address | R, Y, X | Y, X, P |

For the comparison query, evidence recall increases from 1/2 to 1. Reciprocal rank falls from 1 to 1/2 because the first supporting passage moved down. For the address query, both metrics fall from 1 to 0.

Across the two queries, mean evidence recall falls from 0.75 to 0.50 and mean reciprocal rank from 1.00 to 0.25. The candidate solves the two-part query more completely while losing the only address hit. Inspect the address regression before expanding the evaluation. Two queries provide too little information for a release decision across the full workload.
