[Quant AI](../README.md) / Research notes / Engineering

# When is a forecast on time?

**The calculation can finish early while the application that needs the result is still waiting.**

## The misleading stopwatch

A timer around a prediction measures a useful part of the work. It can tell an engineer whether a change made the calculation faster. It says little about the time someone else spent waiting for a complete, readable result.

Think of a document that is finished before a meeting but still sitting in the author’s drafts. The time on the document and the time the reader could use it answer different questions.

## What happened in testing

In ordinary local trials with simulated inputs, a separate program received and checked the forecasts within the experimental deadline. The more informative cases were deliberate delays.

In one case, the calculation finished quickly and the result appeared too late. In another, the result appeared in time and the reader finished checking it too late. A timer that stopped when the calculation finished would have counted both as successes. The delivery test identified both misses.

## Where the claim stops

The result changed what counts as evidence for a timing claim. A fast calculation supports a statement about computation. Evidence from the receiving program supports a statement about delivery under the conditions tested.

The experiments ran locally with synthetic inputs. They leave open how the software would behave with an external feed, different hardware or sustained load. A delivery result also says nothing about the accuracy of the forecast.

> For a claim about usable delivery, the most informative clock is the one that tells us when the reader was ready.

---

[Next note · Why the simpler benchmark stayed](stress.md)  
[Research decisions](../DECISIONS.md) · [Download the collection](../Quant-AI-Research-Notes.pdf)
