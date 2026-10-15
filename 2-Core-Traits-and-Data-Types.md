<!-- DeepWiki source=Limen-Neural/axon-encoder branch=main locale=en commit=0ba9ee36 generated_at=2026-09-19T01:12:16.393605 -->

# Core Traits and Data Types

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [examples/rate_encoding.rs](https://github.com/Limen-Neural/axon-encoder/blob/main/examples/rate_encoding.rs)
- [src/lib.rs](https://github.com/Limen-Neural/axon-encoder/blob/main/src/lib.rs)
- [src/types.rs](https://github.com/Limen-Neural/axon-encoder/blob/main/src/types.rs)

</details>



This page provides an overview of the foundational abstractions in `axon-encoder`. These traits, output types, time models, error definitions, and sink mechanisms define how continuous analog signals are transformed into discrete spike events and structured for downstream consumption in spiking neural networks (SNNs).

### Conceptual Overview

The library operates by abstracting the encoding process into primary interfaces like `Encoder` and `ModulatedEncoder`. These interfaces support stateless batch processing and stateful streaming. The output is standardized into `EncodedOutput` and `SpikeEvent` types, governed by a call-relative spike time model and supported by allocation-free sink paths.

#### System Mapping: Natural Language to Code Entities

The following diagram maps high-level neuromorphic concepts to their specific implementation entities within the `axon-encoder` codebase.

**Neuromorphic Mapping**
```mermaid
graph TD
    subgraph NaturalLanguageSpace["Natural Language Space"]
        A["Analog Signal"]
        B["Spike Event"]
        C["Neuromodulation"]
        D["Encoding Strategy"]
        E["Spike Sink"]
    end

    subgraph CodeEntitySpace["Code Entity Space"]
        A1["&[f32] / ndarray::Array"]
        B1["types::SpikeEvent"]
        C1["modulators::EncodingGains"]
        D1["trait Encoder"]
        E1["trait SpikeSink"]
    end

    A --- A1
    B --- B1
    C --- C1
    D --- D1
    E --- E1
```
Sources: [src/lib.rs:170-174](), [src/types.rs:31-100](), [src/sink.rs:1-50]()

---

### Foundational Traits: Encoder and ModulatedEncoder

The library centers around core traits that define the behavior of all encoders. The `Encoder` trait handles standard batch and streaming conversions [src/lib.rs:170-174](), while `ModulatedEncoder` extends it to integrate biological gain curves and modulators [src/lib.rs:170-174]().

For details on method signatures, default implementations, and object-safety, see [Encoder and ModulatedEncoder Traits](#2.1).

Sources: [src/lib.rs:118-174]()

---

### Output Types: SpikeEvent and EncodedOutput

Standardization of output is achieved through the `types` module, ensuring that any encoder implementation can be swapped without changing downstream logic.

| Type | Purpose | Key Fields |
| :--- | :--- | :--- |
| `SpikeEvent` | Represents a single discrete firing event. | `channel`, `timestamp`, `polarity` |
| `EncodedOutput` | Container for the spikes from one call, plus an optional dense-vector slot for custom encoders. Built-in encoders leave it `None`. | `spikes`, `embeddings` |

**Data Flow Diagram**
```mermaid
graph LR
    Input["&[f32] (Analog Input)"] --> E["Encoder::encode()"]
    E --> Out["types::EncodedOutput"]
    
    subgraph EOS["EncodedOutput Structure"]
        Out --> S["spikes: Vec<SpikeEvent>"]
        Out --> Emb["embeddings: Option<Vec<f32>>"]
    end
    
    S --> SE["types::SpikeEvent"]
    SE --> CH["channel: u16"]
    SE --> TS["timestamp: TickOffset"]
    SE --> PL["polarity: bool"]
```
Sources: [src/types.rs:31-100]()

For details on constructors, call-relative timestamps, and downstream consumption, see [Output Types: SpikeEvent and EncodedOutput](#2.2).

---

### Spike Time Model: TickOffset, Timebase, TimeModel

Every encoder shares a standardized time model where a [`SpikeEvent::timestamp`] is represented as a [`TickOffset`] — counting encoder ticks from the start of the emitting call [src/lib.rs:7-14](). The crate does not own a clock or scheduler; absolute timelines are maintained externally via [`TimeCursor`] [src/lib.rs:11-13]().

For details on the call-relative spike time contract, `Timebase`, `TimeModel`, and absolute time conversion, see [Spike Time Model: TickOffset, Timebase, TimeModel](#2.4).

Sources: [src/lib.rs:7-14](), [src/types.rs:31-40]()

---

### SpikeSink and Zero-Allocation Encoding

To avoid heap allocations in hot simulation loops, encoders provide `*_into` methods alongside standard allocating paths [src/lib.rs:61-67](). The [`SpikeSink`] trait abstracts destination buffers, allowing custom sinks or standard collections like `Vec<SpikeEvent>` to receive spikes directly via methods such as `push`, `reserve`, and `extend_from_slice` [src/lib.rs:61-67]().

For details on the sink abstraction and zero-allocation pipelines, see [SpikeSink and Zero-Allocation Encoding](#2.5).

Sources: [src/lib.rs:61-67](), [src/lib.rs:118-121]()

---

### StreamingEncoder (0.6.0)

`axon_encoder::streaming` adds `StreamingEncoder`, `FlushPolicy`, `FlushReason`, `SpikeBatch`, `BatchSink`, `StepReport`, and `FlushReport`. `error` adds `StreamingError`. All are in the prelude. It is a bounded, policy-driven buffer around a borrowed `Encoder`. See [StreamingEncoder: Bounded Buffering and Flush Policies](2.6-StreamingEncoder-Bounded-Buffering-and-Flush-Policies).

---

### Error Handling and Validation

`axon-encoder` employs a robust error system to ensure numerical stability and valid configurations. The `EncoderError` enum handles issues ranging from dimension mismatches to invalid rate orders [src/error.rs:1-40]().

*   **Validation Utilities**: The crate provides internal helpers to ensure parameters meet physical and architectural constraints.
*   **Channel Caps**: The library enforces strict limits on channel counts to ensure compatibility with `u16` identifiers [src/error.rs:1-40]().

Runtime streaming failures use a separate `StreamingError` (`Backpressure`, `SequenceExhausted`).

For details on error variants, validation helpers, and the `try_new` construction pattern, see [Error Handling and Validation](#2.3).

Sources: [src/error.rs:1-40]()
