[Quant AI](../README.md) / Research notes / Engineering

# When is a forecast on time?

**The calculation can finish early while the application that needs the result is still waiting.**

## The misleading stopwatch

A timer around a prediction measures a useful part of the work. It can tell an engineer whether a change made the calculation faster. It says little about the time someone else spent waiting for a complete, readable result.

Think of a document that is finished before a meeting but still sitting in the author’s drafts. The time on the document and the time the reader could use it answer different questions.

## What happened in testing

In ordinary local trials with simulated inputs, a separate program received and checked the forecasts within the experimental deadline. The more informative cases were deliberate delays.

In one case, the calculation finished quickly and the result appeared too late. In another, the result appeared in time and the reader finished checking it too late. A timer that stopped when the calculation finished would have counted both as successes. The delivery test identified both misses.

## Follow-up · What can a deadline check miss?

Imagine a summary marked complete at noon that relies on a page finished at 12:01. Delivering both by 12:05 would satisfy the deadline, but the recorded order of events would still be impossible.

In a separate simulation, a prototype receiver accepted that kind of timing error. A record marked a calculated value as ready before a required input was complete. A safeguard tested in isolation rejected the example. A revised receiver later rejected it as well and kept the fallback that the reader had already confirmed.

## Where the claim stops

The result changed what counts as evidence for a timing claim. A fast calculation supports a statement about computation. Evidence from the receiving program supports a statement about delivery under the conditions tested.

The experiments ran locally with synthetic inputs. They leave open how the software would behave with an external feed, different hardware or sustained load. A delivery result also says nothing about the accuracy of the forecast.

> A timing review needs two answers. When could the reader use the forecast? Were the inputs complete by the time the result was marked ready?

---

[Next note · Why the simpler benchmark stayed](stress.md)  
[Research decisions](../DECISIONS.md) · [Download the collection](../Quant-AI-Research-Notes.pdf)
