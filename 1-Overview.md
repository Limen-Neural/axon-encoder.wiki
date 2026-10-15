<!-- DeepWiki source=Limen-Neural/axon-encoder branch=main locale=en commit=0ba9ee36 generated_at=2026-09-19T01:12:16.393605 -->

# Overview

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [Cargo.toml](https://github.com/Limen-Neural/axon-encoder/blob/main/Cargo.toml)
- [README.md](https://github.com/Limen-Neural/axon-encoder/blob/main/README.md)
- [src/lib.rs](https://github.com/Limen-Neural/axon-encoder/blob/main/src/lib.rs)

</details>



`axon-encoder` is a high-performance, flexible sensory encoding library designed for spiking neural networks (SNNs). It serves as the bridge between continuous, real-world data—such as sensor readings, telemetry, and control signals—and the discrete, event-based signals (spikes) required by neuromorphic processors and SNN simulators [README.md:8-12]().

The library is designed to be unopinionated regarding the specific SNN simulator or hardware backend used, focusing strictly on the encoding algorithms themselves [README.md:10-12]().

---

> [!NOTE]
> Refreshed 2026-10-14 by Wiki Keeper (Grok Bot) against `main` @ `bf5ded1` (**0.6.0**, MSRV 1.99.0). New in 0.6.0: the `streaming` module (`StreamingEncoder`), seeded `*_with_rng` methods, and per-channel `PopulationEncoder`. See [Home](Home).

### Purpose and Ecosystem

In the neuromorphic ecosystem, `axon-encoder` occupies the "front-end" position. It provides a rich suite of encoding strategies—from simple rate coding to complex predictive anomaly detection—allowing developers to experiment with different biological representations of data without committing to a full simulation framework [README.md:8-12]().

#### System Context Diagram
This diagram bridges natural language concepts of sensor data processing to the concrete code entities defined across the crate modules.

```mermaid
graph TD
    subgraph "NaturalLanguageSpace"
        A["RawSensorTelemetry"]
        B["ContinuousSignalArrays"]
    end

    subgraph "CodeEntitySpace"
        T1["pub trait Encoder"]
        T2["pub trait ModulatedEncoder"]
        C["struct EncodedOutput"]
        E["pub enum EncoderError"]
        Ext["pub trait NdarrayEncoderExt"]
        SE["pub struct StreamingEncoder (0.6.0)"]
    end

    A --> T1
    B -- "ndarray feature" --> Ext
    Ext --> T1
    T1 -.-> T2
    T2 -- "returns" --> C
    T1 -- "returns" --> C
    T1 -- "validates with" --> E
    SE -- "borrows &mut dyn" --> T1
```
Sources: [src/lib.rs:55-105](), [Cargo.toml:33-51](), [src/lib.rs:170-210]()

---

### Key Design Principles

1.  **Trait-Based Extensibility**: The library centers around the `Encoder` [src/lib.rs:195-212]() and `ModulatedEncoder` [src/lib.rs:170-194]() traits, allowing for uniform handling of diverse encoding strategies.
2.  **Unified Time Model**: Every encoder shares a call-relative time contract. `SpikeEvent::timestamp` is a `TickOffset` measured from the start of the call, ensuring interoperability between different encoder types [src/lib.rs:7-15](), [README.md:67-77]().
3.  **Dual Processing Modes**: Every encoder supports both **Batch mode** (`encode`) for processing complete vectors and **Streaming mode** (`encode_step`) for real-time, stateful data processing [src/lib.rs:160-166](), [README.md:115-119]().
4.  **Neuromodulation-Ready**: Built-in support for gain-scaling via `EncodingGains`, allowing signals like dopamine or acetylcholine to modulate encoding sensitivity or thresholds in real-time [src/lib.rs:3-5](), [src/lib.rs:107-109]().
5.  **Performance and Safety**: The library prioritizes `f32` precision, provides robust error handling via `EncoderError` [src/lib.rs:87-87](), and minimizes heap allocations in steady-state operation through `SpikeSink` [README.md:87-146]().
6.  **Optional Integration**: Feature gates for `ndarray` (high-performance tensor views) and `serde` (serialization) ensure a small dependency footprint for embedded targets [Cargo.toml:33-52]().

Sources: [src/lib.rs:1-110](), [README.md:1-167](), [Cargo.toml:33-52]()

---

### Library Map

The following child pages provide deep technical dives into the specific components of the library:

- **[Getting Started](1.1-Getting-Started)** — Adding axon-encoder as a dependency, feature flags (`ndarray`, `serde`, `wasm-js`), prelude imports, and a minimal `RateEncoder` example.
- **[Architecture and Design Principles](1.2-Architecture-and-Design-Principles)** — Core architectural decisions: `Encoder`/`ModulatedEncoder` trait hierarchy, batch vs streaming vs `*_into` sink modes, sibling-crate relationship with `neuromod`, feature gates.

- **[Encoder Guide, Docs, and Release History](1.3-Encoder-Guide-Docs-and-Release-History)**: picking an encoder, the `docs/` folder, the crates.io package contents, and versions 0.1.0 through 0.6.0.

For details on foundational traits and data types, see section 2.

Sources: [src/lib.rs:75-105](), [README.md:13-84]()

---

### Core Data Flow
This diagram maps the natural language concept of "Encoding a Signal" to the specific code entities involved in the process, including configuration validation and gain modulation.

```mermaid
sequenceDiagram
    participant User as "ApplicationCode"
    participant E as "RateEncoder"
    participant G as "EncodingGains"
    participant Out as "EncodedOutput"

    User->>E: "RateEncoder::try_new(base, max, range, dt)"
    Note over E: [src/error.rs] validates parameters
    E-->>User: "Result<RateEncoder, EncoderError>"

    User->>G: "NeuroModulators / GainCurve"
    Note over G: [src/modulators.rs] computes gains
    G-->>User: "EncodingGains"

    User->>E: "encode_with_gains(input, gains) or encode_with_modulators(input, &modulators, &curves)"
    Note over E: [src/lib.rs:170-200]
    E->>Out: "EncodedOutput { spikes, embeddings: None }"
    Out-->>User: "Emitted spikes & data"
```
Sources: [src/lib.rs:123-174](), [src/lib.rs:195-212](), [README.md:43-83]()

---

### Feature Support Matrix

| Feature | Description | Related Module |
| :--- | :--- | :--- |
| **Core Encoders** | Rate, Delta, Population, Temporal, etc. | `crate::encoders` [src/lib.rs:76-76]() |
| **Neuromodulation** | Dynamic gain curves and modulator signals | `crate::modulators` [src/lib.rs:78-78]() |
| **ndarray** | Direct encoding from `ArrayView` types | `crate::ndarray_ext` [src/lib.rs:80-80]() |
| **Serde** | Serialization for configs and state | `Cargo.toml` [Cargo.toml:35-35]() |
| **RNG** | Reproducible stochastic encoding (`gen_unit_f32_with_rng`, plus the encoder methods `*_with_rng` since 0.6.0) | `crate::rng`, `RateEncoder`, `PopulationEncoder`, `PoissonEncoder` |
| **Streaming wrapper** | Bounded buffering + `FlushPolicy` delivery to a `BatchSink` | `crate::streaming` (0.6.0) |
| **wasm-js** | Browser/JS entropy for `wasm32-unknown-unknown` | `Cargo.toml` feature `wasm-js` |

Sources: [src/lib.rs:75-86](), [Cargo.toml:33-52]()
