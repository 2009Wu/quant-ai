[Quant AI](../README.md) / Research notes / Measurement

# What happens when a forecast and its score share an error?

**In one simulation, a weaker forecast passed our research checks about 46% of the time when the outcome and the forecast inputs shared a measurement error. With a separate measurement that broke that link, the pass rate fell to about 1.5%.**

## How a worse forecast can win

Imagine a faulty thermometer that reads two degrees high all day. A forecast based on its morning reading predicts 24 degrees. A second forecast predicts 22. At noon the thermometer reads 24, while the actual temperature is 22.

The first forecast gets a perfect score against the faulty instrument. A second display connected to the same sensor would confirm that score.

## What the simulation showed

We built a setting where we knew the underlying movement and could tell which forecast was worse. The table shows how often the weaker candidate qualified for further study.

| How we measured the outcome | How often the weaker candidate passed |
| --- | ---: |
| The outcome shared an error with the forecast inputs | About 46% |
| Two sources carried the same fault | About 41% |
| Errors in a separate measurement did not track the input errors | About 1.5% |

Using later dates for testing still leaves room for the same measurement problem to affect both the inputs and the outcome.

## What this means for the candle study

The [historical candle study](candles.md) found a smaller forecast error against the movements recorded in the archive. In a separate mathematical exercise, we constructed two examples with the same recorded advantage. In one, the forecast improved against the underlying movement. In the other, it got worse.

Those examples leave the direction of the underlying effect open. Resolving it would require evidence about how the outcomes were measured and how much error they could share with the inputs.

*These rounded rates describe one internal simulation. They do not estimate any provider’s error rate or the chance that the historical result is wrong. The software and data remain private, which limits independent reproduction.*

---

[Next note · Can a correction change the past?](hindsight.md)  
[Research decisions](../DECISIONS.md) · [All research notes](../README.md#research-collection)
