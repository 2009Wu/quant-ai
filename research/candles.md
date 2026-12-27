[Quant AI](../README.md) / Research notes / Historical forecasting

# What can a price candle tell us?

**When we scored forecasts against price moves recorded in one historical archive, adding information about candle shape reduced mean squared error by about 5.8% relative to the baseline.**

We asked how far a price would move. A rise of 1% and a fall of 1% counted as the same size move. A forecast could therefore be accurate on this test and still tell us nothing about which way to trade.

## Could one unusual session explain the result?

Mean squared error gives large misses extra weight. A model that avoided one very large miss could look better over the entire study.

We removed each session in turn. The advantage survived every removal, and we saw an improvement in both halves of the evaluation period.

## What the archive leaves open

Two independent implementations agreed on the calculation. Both used the same records. A [follow-up simulation](measurement.md) showed how a shared measurement error could change which forecast wins. We have no evidence that this particular fault affected the archive. Whether the forecast improved against the underlying movement remains unknown.

Timing poses a separate question. The archive can include corrections that arrived too late to use. We still need to test what a forecaster could have delivered by the deadline. This study gives us no estimate of trading profit after costs.

---

[Next note · Can faster financial research preserve historical accuracy?](archives.md)  
[Research decisions](../DECISIONS.md) · [All research notes](../README.md#research-collection)
