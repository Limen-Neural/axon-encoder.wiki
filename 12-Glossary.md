<!-- DeepWiki source=Limen-Neural/axon-encoder branch=main locale=en commit=0ba9ee36 generated_at=2026-09-19T01:12:16.393605 -->

# Glossary

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](https://github.com/Limen-Neural/axon-encoder/blob/main/README.md)
- [src/lib.rs](https://github.com/Limen-Neural/axon-encoder/blob/main/src/lib.rs)
- [src/modulators.rs](https://github.com/Limen-Neural/axon-encoder/blob/main/src/modulators.rs)
- [src/time.rs](https://github.com/Limen-Neural/axon-encoder/blob/main/src/time.rs)
- [tests/time_types.rs](https://github.com/Limen-Neural/axon-encoder/blob/main/tests/time_types.rs)

</details>



This glossary defines the core concepts, traits, and domain-specific terminology used throughout the `axon-encoder` codebase. It serves as a technical reference for onboarding engineers to understand how continuous signals are transformed into neuromorphic spike events using a call-relative time model.

## Core Concepts

### Spike Event
The fundamental unit of information in the system. Represented in code by the `SpikeEvent` struct. A spike is a discrete event indicating that a specific signal threshold or condition has been met.
*   **Implementation**: `SpikeEvent` [src/types.rs:27-36]().
*   **Components**:
    *   `channel`: A `u16` identifier for the input source [src/types.rs:31-31]().
    *   `timestamp`: A `TickOffset` representing the time of the event relative to the start of the call [src/types.rs:33-33]().
    *   `polarity`: A `bool` where `true` typically denotes excitation/increase and `false` denotes inhibition/decrease [src/types.rs:35-35]().

Sources: [src/types.rs:27-36]()

### TickOffset
A specialized type for spike timing that prevents mixing call-relative offsets with absolute timestamps. It wraps a `u64` but enforces the semantic that time is measured from the beginning of the current `encode` or `encode_step` execution.
*   **Implementation**: `TickOffset` [src/time.rs:93-96]().
*   **Zero-Point**: `TickOffset::ZERO` represents the exact start of the emitting call [src/time.rs:100-100]().

Sources: [src/time.rs:93-100]()

### Encoder Trait
The primary abstraction for all encoding algorithms. It defines how data is processed in both batch and streaming modes.
*   **Implementation**: `Encoder` [src/lib.rs:170-174]().
*   **Key Methods**:
    *   `encode`: Processes a slice of values, treating the entire call as a single window.
    *   `encode_step`: Processes a single incremental step, maintaining internal state.
    *   `time_model`: Returns metadata about the encoder's temporal behavior.
    *   `reset`: Clears internal accumulators or history.

Sources: [src/lib.rs:170-174]()

### ModulatedEncoder Trait
An extension of the `Encoder` trait that allows external signals (neuromodulators) to influence encoding parameters like firing rates, thresholds, or latencies.
*   **Implementation**: `ModulatedEncoder` [src/lib.rs:170-174]().
*   **Mechanism**: Maps `NeuroModulators` through `NeuromodulatorGainCurves` to produce `EncodingGains` [src/modulators.rs:52-194]().

Sources: [src/lib.rs:170-174](), [src/modulators.rs:52-194]()

---

## Data Flow: Signal to Spike

The following diagram illustrates the transformation from raw input data to encoded spike events through the trait system and the call-relative time model.

### Signal Encoding Pipeline
```mermaid
graph TD
    subgraph "NaturalLanguageSpace"
        Input["Analog Sensor Data"]
        Mod["Neuromodulation (Dopamine, etc.)"]
        Time["Absolute Timeline"]
    end

    subgraph "CodeEntitySpace"
        Data["&[f32]"]
        NM["NeuroModulators"]
        GC["NeuromodulatorGainCurves"]
        EG["EncodingGains"]
        
        Trait["ModulatedEncoder Trait"]
        Out["EncodedOutput"]
        Spike["SpikeEvent"]
        Offset["TickOffset"]
        Cursor["TimeCursor"]
    end

    Input --> Data
    Mod --> NM
    NM -- "gain_curves.evaluate()" --> EG
    Data -- "encode_with_gains()" --> Trait
    EG --> Trait
    Trait -- "returns" --> Out
    Out -- "contains" --> Spike
    Spike -- "has" --> Offset
    Offset -- "cursor.absolute()" --> Cursor
    Time -- "tracks" --> Cursor
```
Sources: [src/lib.rs:170-174](), [src/modulators.rs:68-143](), [src/time.rs:43-63]()

---

## Specific Encoder Definitions

| Term | Definition | Code Pointer |
| :--- | :--- | :--- |
| **Rate Encoding** | Maps input intensity to a frequency of spikes. Uses a phase accumulator for deterministic streaming. | [src/encoders/rate.rs:1-50]() |
| **Delta Encoding** | Fires a spike only when the difference between current and last value exceeds a `threshold`. | [src/encoders/delta.rs:1-50]() |
| **Population Encoding** | Encodes **each input channel** across its own population of Gaussian-tuned neurons. Spike channel `j * num_neurons + i`, and the preferred grid covers both endpoints (0.6.0). | [src/encoders/population.rs:1-50]() |
| **Latency Encoding** | Maps input strength to time-to-first-spike; stronger inputs result in smaller timestamps. | [src/encoders/latency.rs:1-50]() |
| **Phase Encoding** | Positions spikes within a repeating oscillation cycle (`cycle_steps`). | [src/encoders/phase.rs:1-50]() |
| **Predictive Encoding** | Anomaly detector using EWMA to fire spikes when prediction error exceeds a threshold. | [src/encoders/predictive.rs:1-50]() |
| **Temporal Encoding** | Detects edges by comparing a `recent_avg` window against an `older_avg` window. | [src/encoders/temporal.rs:1-50]() |
| **Poisson Encoding** | Generates spike trains with Poisson-distributed timing. Not an `Encoder` trait impl due to output types. | [src/poisson.rs:1-50]() |

Sources: [src/encoders/rate.rs:1-50](), [src/encoders/delta.rs:1-50](), [src/encoders/population.rs:1-50](), [src/encoders/latency.rs:1-50](), [src/encoders/phase.rs:1-50](), [src/encoders/predictive.rs:1-50](), [src/encoders/temporal.rs:1-50](), [src/poisson.rs:1-50]()

---

## Streaming and Replay Terms (0.6.0)

| Term | Definition | Code Pointer |
| :--- | :--- | :--- |
| **StreamingEncoder** | Bounded buffer around a borrowed `&mut E: Encoder + ?Sized`. It delivers per-call batches under a `FlushPolicy`, and it is not itself an `Encoder`. | `src/streaming.rs` |
| **SpikeBatch** | Borrowed view of one accepted call: `sequence()`, `origin()` (absolute start tick), and `spikes()` (call-relative offsets). | `src/streaming.rs` |
| **BatchSink** | `deliver(SpikeBatch)` target. Any `FnMut(SpikeBatch<'_>)` qualifies. | `src/streaming.rs` |
| **FlushPolicy** | `Manual`, `OnCapacity`, or `OnCapacityOrAge { max_age_ticks }`. Age is counted in encoder ticks, never wall-clock time. | `src/streaming.rs` |
| **Backpressure** | `StreamingError::Backpressure`: a held `Manual` batch blocks new calls until `flush_into`. | `src/error.rs` |
| **`*_with_rng`** | Seeded twins of the stochastic encode methods (Rate batch, Population, Poisson). They are reproducible within one crate/RNG version. | `src/encoders/rate.rs`, `src/encoders/population.rs`, `src/poisson.rs` |
| **Reference decoder / oracle** | Test-only inverse of an encoder used to pin decode properties. The crate has no public decoder API. | `tests/reference_decoders/` |

## Neuromodulation Terms

### GainCurve
A piecewise-linear mapping that translates a neuromodulator level (e.g., Dopamine at 0.8) into a multiplier (e.g., 1.5x firing rate).
*   **Implementation**: `GainCurve` [src/modulators.rs:79-84]().
*   **Key Function**: `evaluate(level)` performs the interpolation and clamps to `MIN_GAIN_SCALE` and `MAX_GAIN_SCALE` [src/modulators.rs:121-142]().

Sources: [src/modulators.rs:79-142]()

### EncodingGains
A sanitized "bag" of scales applied to specific encoder mechanics.
*   **Sanitization**: Values are clamped between `MIN_GAIN_SCALE` (0.0) and `MAX_GAIN_SCALE` (10,000.0) [src/modulators.rs:18-27]().

Sources: [src/modulators.rs:18-27]()

### NeuroModulators
A struct representing biological-inspired signal levels that decay over time.
*   **Fields**: `dopamine`, `cortisol`, `acetylcholine`, `tempo` [src/modulators.rs:52-57]().
*   **Decay**: Fixed exponential decay constants (e.g., `EVENT_DOPAMINE_DECAY` = 0.95) [src/modulators.rs:12-15](), [src/modulators.rs:60-66]().

Sources: [src/modulators.rs:12-66]()

---

## Implementation Details: RateEncoder Logic

The `RateEncoder` uses two distinct mathematical models depending on the execution mode to balance statistical correctness with real-time determinism.

### RateEncoder Mode Logic
```mermaid
graph TD
    subgraph "NaturalLanguageSpace"
        Batch["Batch Processing (Stochastic)"]
        Stream["Streaming Processing (Deterministic)"]
    end

    subgraph "CodeEntitySpace"
        Enc["RateEncoder"]
        Prob["probability_from_rate_hz()"]
        Acc["phases: Vec<f64>"]
        Pending["pending_spikes: Vec<u64>"]
    end

    Batch -- "encode()" --> Prob
    Prob -- "Poisson Trials" --> Out1["EncodedOutput"]
    
    Stream -- "encode_step()" --> Acc
    Acc -- "Accumulate (rate * dt)" --> Pending
    Pending -- "Emits Spikes" --> Out2["EncodedOutput"]
```
Sources: [src/encoders/rate.rs:1-50](), [src/poisson.rs:1-50]()
