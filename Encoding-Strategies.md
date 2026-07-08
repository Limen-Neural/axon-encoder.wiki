# Encoding Strategies

This page summarizes the encoding models currently implemented on `main`.

## RateEncoder

Maps each analog value into a firing probability between `base_rate` and `max_rate`.

```text
rate = base_rate + normalized * (max_rate - base_rate)
probability = rate / 10.0
spike if random() < probability
```

Use it when absolute input intensity should control firing density.

## DeltaEncoder

Fires when the absolute change from the last encoded value exceeds a threshold.

```text
delta = |current_value - last_value|
spike if delta > threshold
```

Use it for event-driven signals where changes matter more than steady state.

## TemporalEncoder

Tracks recent history per channel and fires when recent behavior diverges from older behavior.

```text
change = |mean(history[-3:]) - mean(history[-6:-3])|
spike if change > threshold
```

Use it for change detection, edge detection, or motion-like temporal events.

## PredictiveEncoder

Maintains an exponentially weighted expectation and fires on prediction error.

```text
threshold[i] = 0.9 * threshold[i] + 0.1 * mean(history[-5:])
deviation = |value - threshold[i]|
spike if deviation > threshold
```

Use it for anomaly detection and adaptive baselines.

## PopulationEncoder

Represents one analog value through a population of neurons with Gaussian-like tuning curves.

```text
preferred_value[i] = range_min + (i / num_neurons) * (range_max - range_min)
distance = |input - preferred_value[i]|
rate = exp(-distance² / (2 * tuning_width²))
spike if random() < rate
```

Use it when you want a distributed representation instead of a single-channel event.

## DerivativeEncoder

Produces positive or negative spikes when the signed jump exceeds a per-channel threshold.

Use it when polarity matters and you want to distinguish rises from drops.

## PoissonEncoder

Generates a spike train over a fixed number of time steps from a single scalar probability.

```text
probability = clamp(input, 0.0, 1.0)
spike[i] = 1 if random() < probability else 0
```

Unlike the other encoders, it does not implement `Encoder`; it returns `Vec<u8>` instead of `EncodedOutput`.
