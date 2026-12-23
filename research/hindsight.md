[Quant AI](../README.md) / Research notes / Forecast integrity

# Can a correction change the past?

**A historical price can be accurate and still be the wrong price to give a model at an earlier point in time.**

## Two different questions

Suppose a price appears on a screen. A forecast follows. A correction arrives later, and the archive eventually shows the corrected price for the original instant.

Someone checking the final price wants the corrected record. Someone judging the forecast wants the information available when the forecast was made. The same archive can be useful for the first question and misleading for the second.

![An illustration of two histories sharing the same past before diverging. No measured values are plotted.](../assets/replay.png)

## What changed in the replay

In a synthetic replay, two versions of a simulated history agreed up to a chosen point. Later events differed. All 27 earlier forecast records stayed identical, even though subsequent forecasts diverged.

There is a catch. A program that ignored every update could also preserve the past. A separate check changed a quote that was already available. This time, the forecast moved.

## What the evidence supports

Taken together, the checks show that the prototype responded to a change it could use while preserving earlier results when only later information changed. The distinction matters more than the direction of either forecast.

A historical archive may give the time an event occurred without establishing when a particular user received it. The replay answers a question about the software under controlled conditions. The historical availability question remains open.

> A corrected record can improve our account of an event without improving our account of what someone knew at the time.

---

[Next note · When is a forecast on time?](delivery.md)  
[Research decisions](../DECISIONS.md) · [Download the collection](../Quant-AI-Research-Notes.pdf)
