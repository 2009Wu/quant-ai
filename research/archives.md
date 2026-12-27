[Quant AI](../README.md) / Research notes / Research infrastructure

# Can faster financial research preserve historical accuracy?

**In the largest synthetic test in this study, a query that summarized the full dataset ran about 36 times as fast on a prepared copy of the records.** The harder question was whether the faster version would still know when to withhold an answer.

## When the right answer is to stop

In one replay, the original records supported a calculation. A later revision left a gap. A query could still return the surviving records, so a researcher looking only at those rows might miss the problem.

Both versions of the system refused the calculation on the revised record. When we replayed the earlier decision using only the information available then, both returned the original answer. Across the tested cases, the decisions matched exactly and numerical results agreed within the preset tolerance.

## When the extra work pays off

We compared median times for the same calculation using the same query engine. Building and checking the copy took time of its own. We estimate that it would take about eleven comparable scans to recover that cost. For a single event, the original indexed records were faster to search.

That makes a separate copy useful for repeated analysis. The original archive remains the reference for checking the answers.

## What happens when records change?

A follow-up simulation compared updating just the affected records with rebuilding the whole copy. Both produced the same answers in the cases we tested. Updating a small part saved time. We found no consistent speed advantage when changes affected the entire collection.

*This internal benchmark used synthetic data. The speedup applies to the measured query. The study did not test live trading performance. The underlying data and software remain private, which limits independent reproduction.*

---

[Next note · How can two matching records both be wrong?](agreement.md)  
[Research decisions](../DECISIONS.md) · [All research notes](../README.md#research-collection)
