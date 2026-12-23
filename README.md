# Quant AI

Quant AI is an independent research project exploring whether machine learning can improve financial forecasts under realistic limits on what a model can know and when it can act.

The project combines a C++ simulation engine with statistical tests. Two questions guide the work. Could the model have made the same forecast in real time? Does it still beat a simple benchmark when market conditions change?

## A test for hindsight

Imagine a price correction arriving a few seconds after a forecast. A historical dataset may already contain that correction. A model replaying the data could then use information it never had at the time.

In a controlled replay, two simulated data streams matched up to a cutoff and differed afterward. All 27 earlier forecast records stayed identical. When a quote changed **before** the cutoff, the forecast changed too. That second check matters because a model that ignored every update would also pass the first test.

## When the simpler model won

In a separate simulation, a learned model was slow to respond to a sudden increase in volatility. A simple benchmark adapted faster and produced more accurate forecasts during the stress test. The project retained that benchmark for future comparisons.

## Research status

These are internal results from synthetic experiments. Live trading performance and profitability remain unproven.

This repository shares selected research findings. The implementation, trading rules and underlying datasets remain private.
