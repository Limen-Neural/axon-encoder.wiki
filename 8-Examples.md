<!-- DeepWiki source=Limen-Neural/axon-encoder branch=main locale=en commit=0ba9ee36 generated_at=2026-09-19T01:12:16.393605 -->

# Examples

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [examples/delta_encoding.rs](https://github.com/Limen-Neural/axon-encoder/blob/main/examples/delta_encoding.rs)
- [examples/population_encoding.rs](https://github.com/Limen-Neural/axon-encoder/blob/main/examples/population_encoding.rs)
- [examples/predictive_encoding.rs](https://github.com/Limen-Neural/axon-encoder/blob/main/examples/predictive_encoding.rs)
- [examples/rate_encoding.rs](https://github.com/Limen-Neural/axon-encoder/blob/main/examples/rate_encoding.rs)
- [examples/temporal_encoding.rs](https://github.com/Limen-Neural/axon-encoder/blob/main/examples/temporal_encoding.rs)
- [src/types.rs](https://github.com/Limen-Neural/axon-encoder/blob/main/src/types.rs)

</details>



This page provides a high-level guide to all **15** example programs (updated 2026-10-14 by Wiki Keeper (Grok Bot) for `main` @ `bf5ded1`) located in the `examples/` directory of `axon-encoder`. These examples demonstrate basic encoder setup, temporal processing, allocation-free sink patterns, multi-dimensional array support, and neuromodulation integration.

For detailed step-by-step walkthroughs of basic and stateful encoders, see [Encoder Examples Walkthrough](#8.1). For advanced integration patterns involving absolute timelines, zero-allocation sinks, `ndarray`, and sibling crate gains, see [Advanced Examples: Timebase, Sinks, ndarray, and Sibling Gains](#8.2).

## Overview of Encoder Examples

The repository contains 15 example files. Only `ndarray_encoding` needs a feature (`--features ndarray`). They are grouped below by their primary functional category.

| Category | Example File | Primary Code Symbols | Description |
| :--- | :--- | :--- | :--- |
| **Core** | `rate_encoding.rs` | `RateEncoder`, `EncodedOutput` | Independent channel frequency encoding [examples/rate_encoding.rs:1-28]() |
| **Core** | `delta_encoding.rs` | `DeltaEncoder`, `encode_deltas_to_spikes` | Threshold-based change detection [examples/delta_encoding.rs:1-55]() |
| **Core** | `latency_encoding.rs` | `LatencyEncoder` | Time-to-first-spike mapping |
| **Core** | `population_encoding.rs` | `PopulationEncoder` | Gaussian tuning curves and probabilistic firing [examples/population_encoding.rs:1-52]() |
| **Temporal** | `temporal_encoding.rs` | `TemporalEncoder` | Dual-window moving average shift detection [examples/temporal_encoding.rs:1-53]() |
| **Temporal** | `predictive_encoding.rs` | `PredictiveEncoder` | EWMA-based anomaly and deviation detection [examples/predictive_encoding.rs:1-42]() |
| **Embedding** | `embedding_encoding.rs` | `EmbeddingRateEncoder` | Integrate-and-fire over a fixed-width drive vector (callers normalize; the encoder does not) |
| **Advanced** | `spike_timebase.rs` | `Timebase`, `TimeCursor`, `TickOffset` | Absolute timeline reconstruction |
| **Advanced** | `encode_into_sink.rs` | `SpikeSink`, `encode_step_into` | Zero-allocation sink integration |
| **Advanced** | `ndarray_encoding.rs` | `NdarrayEncoderExt`, `encode_array2` | Multi-dimensional array processing |
| **Advanced** | `sibling_gains_adapter.rs` | `EncodingGains`, `GainCurve` | Decoupled neuromodulation mapping |
| **Streaming** *(0.6.0)* | `streaming_sensor.rs` | `RateEncoder`, `encode_step_into`, `TimeCursor` | One accelerometer frame per call, reused buffer |
| **Streaming** *(0.6.0)* | `streaming_encoder.rs` | `StreamingEncoder`, `FlushPolicy::OnCapacity`, `SpikeBatch` | Bounded buffered delivery through `&mut dyn Encoder` |
| **Modulation** *(0.6.0)* | `neuromodulated_encoding.rs` | `NeuroModulators`, `NeuromodulatorGainCurves`, `encode_step_with_modulators` | Dopamine-driven firing-rate scale with `decay()` |
| **Export** *(0.6.0)* | `export_spike_viz.rs` | `*_with_rng`, `TimeCursor`, `serde_json` | spike-viz staging files (`t/neuron_id/amp/stimulus.npy`, `meta.json`) |

The four 0.6.0 additions are covered in [8.3 Streaming, Modulation, and Visualization Examples](8.3-Streaming-Modulation-and-Visualization-Examples).

For details on running and interpreting each specific core example, see [Encoder Examples Walkthrough](#8.1).

### Entity Mapping: Core Encoders
This diagram bridges conceptual encoding paradigms from the natural language space to concrete `axon-encoder` code entities.

**Entity Mapping: Core Encoders**
```mermaid
graph TD
    subgraph "NaturalLanguageSpace"
        Frequency["SignalFrequency"]
        ChangeDet["ChangeDetection"]
        TimeFirst["TimeToFirstSpike"]
        GaussianTuning["PopulationTuning"]
    end

    subgraph "CodeEntitySpace"
        Frequency --> RE["RateEncoder"]
        ChangeDet --> DE["DeltaEncoder"]
        TimeFirst --> LE["LatencyEncoder"]
        GaussianTuning --> PE["PopulationEncoder"]
        
        RE --> Out["EncodedOutput"]
        DE --> Out
        LE --> Out
        PE --> Out
        
        Out --> SE["SpikeEvent"]
    end
```

**Sources:**
- [examples/rate_encoding.rs:1-28]()
- [examples/delta_encoding.rs:1-55]()
- [examples/population_encoding.rs:1-52]()
- [examples/temporal_encoding.rs:1-53]()
- [examples/predictive_encoding.rs:1-42]()

---

## Stateful and Predictive Examples

Encoders like `TemporalEncoder` [examples/temporal_encoding.rs:18-19]() and `PredictiveEncoder` [examples/predictive_encoding.rs:18-19]() maintain internal rolling state histories to detect anomalies or sudden shifts in streaming telemetry. These examples highlight how historical buffers interact with configurable deviation thresholds.

For detailed execution flows and configuration parameters for stateful encoders, see [Encoder Examples Walkthrough](#8.1).

**Sources:**
- [examples/temporal_encoding.rs:1-53]()
- [examples/predictive_encoding.rs:1-42]()

---

## Advanced Architecture and Sinks

The advanced examples demonstrate how to bypass heap allocations in hot loops using custom sink implementations, reconstruct absolute temporal timelines, process multi-dimensional tensors via `ndarray`, and couple encoder gain curves with external systems.

### Entity Mapping: Advanced Integration Architecture
This diagram illustrates how advanced operational requirements map to specific architectural primitives and traits within the codebase.

**Entity Mapping: Advanced Integration Architecture**
```mermaid
graph LR
    subgraph "NaturalLanguageSpace"
        AbsoluteTimeline["AbsoluteTimeline"]
        ZeroAllocSink["ZeroAllocationSink"]
        TensorInputs["TensorInputs"]
        ModulationControl["ModulationControl"]
    end

    subgraph "CodeEntitySpace"
        AbsoluteTimeline --> TB["Timebase"]
        AbsoluteTimeline --> TC["TimeCursor"]
        ZeroAllocSink --> Sink["SpikeSink"]
        ZeroAllocSink --> StepInto["encode_step_into"]
        TensorInputs --> Ext["NdarrayEncoderExt"]
        ModulationControl --> Gains["EncodingGains"]
        ModulationControl --> Mod["GainCurve"]
    end
```

For comprehensive walkthroughs of these advanced modules, see [Advanced Examples: Timebase, Sinks, ndarray, and Sibling Gains](#8.2).

**Sources:**
- [src/time.rs:1-100]()
- [src/sink.rs:1-80]()
- [src/ndarray_ext.rs:1-50]()
- [src/modulators.rs:1-100]()
