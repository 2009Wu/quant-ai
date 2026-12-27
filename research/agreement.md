[Quant AI](../README.md) / Research notes / Record keeping

# How can two matching records both be wrong?

**A simulated purchase went through. The account ledger and the statement agreed on the cash balance. Both showed too much cash.**

Neither record included the purchase. Checking the arithmetic again would have confirmed the same wrong answer.

## What a third record added

A separate record captured the purchase before the reporting error could hide it. That gave us a reason to question a balance that had passed the original comparison.

The important question was where the third record got its information. A copy of either incomplete record would have produced a third vote for the same mistake.

## The limit of agreement

Imagine two histories. In one, the purchase never happened. In the other, it happened but every available record missed it. If the source also claims its history is complete, the records alone can look identical.

## When agreement changed a decision

A follow-up simulation tested what the prototype would do next. When the records disagreed about a purchase, the prototype kept the disputed funds in reserve. When all available records shared the same false history, the prototype sometimes released funds it should have kept in reserve. In one case the prototype allowed an extra simulated trade.

We kept the check as a diagnostic. It can expose a conflict between records, but it cannot tell us what every source missed.

*These internal simulations establish no failure rate for real account statements and provide no basis for automatic recovery. The software and test records remain private, which limits independent reproduction.*

---

[Next note · What does a stricter test miss?](stricter-tests.md)  
[Research decisions](../DECISIONS.md) · [All research notes](../README.md#research-collection)
