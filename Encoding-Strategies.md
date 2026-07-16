# Encoding Strategies

This page summarizes the encoding models currently implemented on `main`.

## RateEncoder

Maps each analog value into a firing probability between `base_rate` and `max_rate`
(rate-style intensity coding; see neural coding overview in
[Randomness and Reproducibility](Randomness-and-Reproducibility)).

```text
rate = base_rate + normalized * (max_rate - base_rate)
probability = rate / 10.0
spike if unit_float_from_rng() < probability
```

Batch `encode` draws unit floats via `crate::rng` / **`rand` 0.10.2** (thread-local).
Streaming `encode_step` uses an accumulator and does not sample per step.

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
spike if unit_float_from_rng() < rate
```

Sampling uses the same `crate::rng` / **`rand`** path as rate encoding
(population / ensemble-style representation; see
[Randomness and Reproducibility](Randomness-and-Reproducibility)).

Use it when you want a distributed representation instead of a single-channel event.

## LatencyEncoder (v0.4.0)

Encodes analog values as latency-coded spike times. Stronger inputs fire earlier.

```text
normalized = clamp(value, range_min, range_max) / (range_max - range_min)
timestamp = (1.0 - normalized) * max_latency
```

- Values below range minimum → latest spike (weakest signal)
- Values above range maximum → timestamp 0 (strongest signal)
- NaN values → max_latency (weakest signal)

Use it when timing carries information about input strength.

## PhaseEncoder (v0.4.0)

Encodes analog values as phase-locked spikes within a repeating oscillation cycle.

```text
normalized = clamp(value, range_min, range_max) / (range_max - range_min)
phase_offset = floor(normalized * cycle_steps)
timestamp = current_phase + phase_offset
```

- Timestamps are monotonic within each call
- Cycle-relative phase is recoverable via `timestamp % cycle_steps`
- NaN inputs are skipped (no spike emitted)

Use it when you need oscillatory background timing for spike encoding.

## DerivativeEncoder

Produces positive or negative spikes when the signed jump exceeds a per-channel threshold.

Use it when polarity matters and you want to distinguish rises from drops.

## PoissonEncoder

Generates a spike train over a fixed number of time steps from a single scalar probability.

```text
probability = clamp(input, 0.0, 1.0)
spike[i] = 1 if unit_float_from_rng() < probability else 0
```

Draws use `crate::rng` / **`rand`** (see
[Randomness and Reproducibility](Randomness-and-Reproducibility)).
Unlike the other encoders, it does not implement `Encoder`; it returns `Vec<u8>` instead of `EncodedOutput`.

---

*Last updated: July 15, 2026*
*Updated by: Grok Build agent: Grok 4.5*
