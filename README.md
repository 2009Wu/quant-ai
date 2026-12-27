![Quant AI. Independent research in financial forecasting.](assets/quant-ai.png)

**Quant AI** is an independent research project exploring whether machine learning can improve financial forecasts under the constraints a real decision would face. The project uses simulations and historical data to study forecast accuracy and how software handles information that arrives late.

A central question is easy to overlook. If a model appears to have predicted something, **could it actually have made that forecast at the time?**

[Latest research · Why can a 15-minute halt leave 14 missing bars?](research/halts.md) · [Simulation notes (PDF)](Quant-AI-Research-Notes.pdf) · [Explore research decisions](DECISIONS.md)

## A result worth questioning

In a simulation, we changed what happened after a forecast. **All 27 earlier forecast records stayed identical.** A program that ignored every update would pass the same check.

Then we changed a quote the model had already received. The forecast moved. Together, the tests showed that the prototype could respond to new information while preserving its record of earlier decisions.

[Read the full note on hindsight](research/hindsight.md)

## Research collection

These short notes cover separate experiments. Each explains a result, a competing interpretation and the limits of the evidence.

| Research note | What the experiment revealed |
| --- | --- |
| [Can a correction change the past?](research/hindsight.md) | A corrected archive can answer a different question from the one a forecast needs. |
| [When is a forecast on time?](research/delivery.md) | A forecast can meet its deadline even when the recorded sequence of events is impossible. |
| [Why the simpler benchmark stayed](research/stress.md) | An encouraging average obscured a weakness during a sudden shift in volatility. |
| [Did the forecast improve, or did risk fall?](research/exposure.md) | An apparent advantage shrank when the comparison accounted for differences in exposure. |
| [What can a price candle tell us?](research/candles.md) | Candle shape improved forecasts of the size of price moves recorded in one archive. |
| [Can faster financial research preserve historical accuracy?](research/archives.md) | Faster queries preserved the original answers and flagged gaps in revised records. |
| [How can two matching records both be wrong?](research/agreement.md) | When every record shared the same error, a prototype allowed an extra simulated trade. |
| [What does a stricter test miss?](research/stricter-tests.md) | A proposed test reduced false alarms but overlooked too many genuine improvements. |
| [What happens when a forecast and its score share an error?](research/measurement.md) | A shared error favored a weaker forecast in simulation. We examined how accurate the measurements would need to be to trust the ranking. |
| [Why can a 15-minute halt leave 14 missing bars?](research/halts.md) | A gap can affect a later forecast even when every minute in the forecast window has a record. |

## What the project has established

Controlled tests have demonstrated that a forecast can preserve its earlier history, reach a separate program and influence a simulated decision. A separate line of research has identified conditions where a learned model struggled against simpler alternatives.

A difficult question remains open. Would an apparent improvement survive unfamiliar conditions and the costs of acting on it? Live reliability and profitability remain unproven.

## About this repository

This is a collection of research writing. The software, datasets and trading methods remain private. The notes summarize internal experiments and do not provide the materials needed to reproduce them.
