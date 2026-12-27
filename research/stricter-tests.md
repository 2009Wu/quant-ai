[Quant AI](../README.md) / Research notes / Statistical reliability

# What does a stricter test miss?

**A rule that rejects every result would never endorse a false discovery. It would also discard every real one.** We tested a less extreme version of that trade-off when deciding which forecasting ideas deserved another experiment.

## A test with known answers

In a simulation, we could choose whether a forecast actually improved. We compared two rules for advancing a candidate to further research. Both had to contend with errors that tended to persist across days.

Here is how often a candidate passed the full set of checks in one of the longer simulated settings.

| What we built into the simulation | Existing rule | Proposed rule |
| --- | ---: | ---: |
| No improvement | 13% | 2% |
| A genuine improvement | 48% | 11% |

*Percentages are rounded. Each row describes a separate set of simulations.*

The first row alone makes the proposed rule look attractive. The second shows the cost. Even when we gave the candidate a real advantage, the proposed rule advanced it only about once in nine trials.

## Why we declined the change

We rejected the proposal because it missed too many improvements. The existing rule also made frequent mistakes in this setting. A pass still gives us a reason to investigate, and fresh evidence is needed before drawing a stronger conclusion.

*This internal study used synthetic data. These rates describe the tested setting and cannot tell us the probability that a particular historical finding is false. The underlying software and inputs remain private, which limits independent reproduction.*

---

[Next note · What happens when a forecast and its score share an error?](measurement.md)  
[Research decisions](../DECISIONS.md) · [All research notes](../README.md#research-collection)
