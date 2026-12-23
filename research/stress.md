[Quant AI](../README.md) / Research notes / Forecast comparison

# Why the simpler benchmark stayed

**A model that wins across many simulated conditions can still be a poor choice during the transition that matters most.**

## A promising average

In an exploratory study of volatility, a learned model often produced more accurate forecasts than a simple reference estimate. Volatility here means how much prices fluctuate. The experiment concerned the scale of those movements, regardless of direction.

The story weakened when the comparison changed. Against another straightforward alternative, the evidence for an advantage was much less convincing. How strong the model looked depended on which estimate it had to beat.

## The transition changed the conclusion

In a simulation where volatility rose abruptly and stayed elevated, the reference estimate caught up sooner. The learned model continued to underestimate the new level during the transition.

Later forecasts improved. That recovery mattered, but an average over the entire experiment gave little sense of how much difficulty had been concentrated near the change. For a decision made during the transition, the recovery came too late.

## Why keep the reference?

The project retained the simpler estimate as a benchmark. It gives future work a concrete challenge. A proposed improvement has to explain what happens during difficult transitions as well as what happens on average.

Repeated study of the same simulations makes them useful for diagnosis and increasingly familiar to the researcher. It would take new evidence to establish that either result generalizes to unfamiliar settings.

> The benchmark earned its place by making a weakness visible that the average result had obscured.

---

[Next note · Did the forecast improve, or did risk fall?](exposure.md)  
[Research decisions](../DECISIONS.md) · [Download the collection](../Quant-AI-Research-Notes.pdf)
