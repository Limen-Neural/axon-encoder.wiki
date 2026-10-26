# axon-encoder

![Banner](images/banner.jpg)

[![DeepWiki](https://deepwiki.com/badge.svg)](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/axon-encoder?branch=main)

**Sensory encoding for spiking neural networks. Continuous signals go in, `SpikeEvent`s come out. Rate, delta, derivative, latency, phase, population, temporal, predictive, Poisson, embedding-rate, and (unreleased) baseline-hold ternary encoders, plus optional gain modulation, a buffered `StreamingEncoder`, and seeded-RNG replay.**

| | |
|--|--|
| **Version** | **0.6.0** (`Cargo.toml`; on crates.io since 2026-10-08 7:12 PM CT) |
| **Tip (main)** | [`be77ea8`](https://github.com/Limen-Neural/axon-encoder/commit/be77ea8a052af8a676907a92dfeec4fc481fa5d5) (2026-10-21, #112 `BaselineHoldTernaryEncoder`; unreleased) |
| **Latest git tag** | [v0.5.0](https://github.com/Limen-Neural/axon-encoder/releases/tag/v0.5.0) @ `2ad5250`. **There is no `v0.6.0` tag or GitHub release yet.** |
| **MSRV / Edition** | **Rust 1.99.0** / 2024 |
| **Features** | `default = []`, `serde`, `ndarray`, `wasm-js` |
| **License** | MIT OR Apache-2.0 |
| **crates.io** | https://crates.io/crates/axon-encoder |
| **docs.rs** | https://docs.rs/axon-encoder |
| **Repo** | https://github.com/Limen-Neural/axon-encoder |

> [!IMPORTANT]
> **Wiki refreshed to main @ `bf5ded1` (0.6.0).** The previous wiki described 0.4.0 @ `0ba9ee3`. The code always wins over DeepWiki and Notion.
> - **0.5.0** (tag `v0.5.0`, 2026-09-19) and **0.6.0** (crates.io 2026-10-08) both shipped since the last refresh. MSRV moved **1.98.1 → 1.99.0**.
> - **`StreamingEncoder`** (new `axon_encoder::streaming` module). It borrows any `&mut E: Encoder + ?Sized`, buffers each call in a bounded queue, and delivers `SpikeBatch`es to a `BatchSink` under `FlushPolicy::{Manual, OnCapacity, OnCapacityOrAge}`. It also adds a new `StreamingError::{Backpressure, SequenceExhausted}`. See [2.6](2.6-StreamingEncoder-Bounded-Buffering-and-Flush-Policies).
> - **Seeded RNG replay.** New methods: `RateEncoder::encode_with_rng`, `PopulationEncoder::{encode_with_rng, encode_step_with_rng}`, and `PoissonEncoder::{encode_with_rng, encode_step_with_rng, encode_rate_hz_with_rng, encode_rate_hz_step_with_rng}`. Each takes `R: rand::Rng + ?Sized`. The unseeded methods still use thread-local RNG. See [7](7-RNG-Subsystem).
> - **`PopulationEncoder` behavior change.** Every input channel now gets its own population: spike channel = `j * num_neurons + i`. The preferred-value grid now covers both endpoints: `i / (num_neurons - 1)`. It **panics** if `input.len() * num_neurons > 65,536`. See [3.2](3.2-PopulationEncoder).
> - **`RateEncoder::encode_step` width policy.** A narrower non-empty slice clears the omitted channels' backlog and phase. An empty slice keeps all backlog. See [3.1](3.1-RateEncoder).
> - **CI** gained a `cargo audit` job (cargo-audit 0.22.2, PR #93). The `wasm` check job (`--features serde,wasm-js` on `wasm32-unknown-unknown`) and the opt-in `wasm-js` feature (PR #91) were already there at `0ba9ee3`. All toolchain pins are now 1.99.0.
> - **New tests and examples.** Tests: in-tree decode inverse oracles (`tests/reference_decoders/`) and cross-release serde JSON goldens (`tests/serde_compat/`, `tests/fixtures/serde/{v0.3,v0.4,v0.5,head}`). Examples: `streaming_encoder`, `streaming_sensor`, `neuromodulated_encoding`, and `export_spike_viz` (spike-viz staging exporter). There are now 15 examples.
> - **Benchmarks** now also cover the Phase, Derivative, and EmbeddingRate encoders, plus `RateEncoder::encode_into`. There are new `docs/ENCODER_GUIDE.md` and `docs/BENCHMARKS.md` guides.
> - **Packaging.** `Cargo.toml` `exclude` now also drops `/.agents/` (orb scripts). The Docker *release* image was retired at `0ba9ee3`. Only the VS Code `.devcontainer/` is left. See [10.2](10.2-Docker-and-Dev-Container).

> [!NOTE]
> **2026-10-21, main @ `be77ea8` (unreleased):** new [`BaselineHoldTernaryEncoder`](3.8-BaselineHoldTernaryEncoder) (#112), a per-channel baseline-hold `{-1, 0, +1}` encoder ported from Corinth's `TelemetryEncoder` ([corinth-canal#158](https://github.com/rmems/corinth-canal/issues/158)). `CLAUDE.md` was added and is excluded from the published crate (#114, `0bc09c3`).

> [!NOTE]
> **2026-10-26, main @ [`e1e8ae8`](https://github.com/Limen-Neural/axon-encoder/commit/e1e8ae8) (unreleased):** `RateEncoder` now derives one `f64` step from `dt_seconds` and uses it for the `Timebase`, the streaming increment, and the batch probability, so `RateEncoder::new` reports exactly 100,000,000 ns per tick instead of 100,000,001 ([#116](https://github.com/Limen-Neural/axon-encoder/pull/116)). The README and rustdoc now give separate decoders for batch (Bernoulli, invert with `-ln(1 - p̂)/Δt`) and streaming (integrate-and-fire, `count/elapsed`) ([#117](https://github.com/Limen-Neural/axon-encoder/pull/117)). See [3.1](3.1-RateEncoder#physical-dt-and-decoders-116-117).

## Start here

| Section | What's inside |
|---------|---------------|
| [1. Overview](1-Overview) | What the crate is, its modules, and its feature gates |
| [2. Core Traits and Data Types](2-Core-Traits-and-Data-Types) | `Encoder`, `ModulatedEncoder`, `SpikeEvent`, errors, time model, `SpikeSink`, `StreamingEncoder` |
| [3. Encoder Implementations](3-Encoder-Implementations) | Rate, Population, Delta, Phase, Latency, Derivative, Predictive, Temporal, Poisson, EmbeddingRate, BaselineHoldTernary (unreleased) |
| [4. Neuromodulation System](4-Neuromodulation-System) | `EncodingGains`, `NeuroModulators`, gain curves, sibling-crate rule |
| [5. ndarray Integration](5-ndarray-Integration) | `NdarrayEncoderExt` (feature `ndarray`) |
| [6. Serialization and State Persistence](6-Serialization-and-State-Persistence) | `serde` checkpoints, legacy migration, cross-release goldens |
| [7. RNG Subsystem](7-RNG-Subsystem) | `rng` helpers, `*_with_rng` replay, WASM entropy |
| [8. Examples](8-Examples) | All 15 example programs |
| [9. Performance and Benchmarks](9-Performance-and-Benchmarks) | Criterion throughput and allocation counters |
| [10. Infrastructure and CI](10-Infrastructure-and-CI) | CI jobs, MSRV pins, devcontainer, quality gates |
| [11. Testing and Validation](11-Testing-and-Validation) | Sink parity, time, checkpoints, streaming, decode oracles |
| [12. Glossary](12-Glossary) | Terms |

<details>
<summary><b>Full index</b> (49 pages)</summary>

- [1. Overview](1-Overview)
- [1.1. Getting Started](1.1-Getting-Started)
- [1.2. Architecture and Design Principles](1.2-Architecture-and-Design-Principles)
- [1.3. Encoder Guide, Docs, and Release History](1.3-Encoder-Guide-Docs-and-Release-History) *(new)*
- [2. Core Traits and Data Types](2-Core-Traits-and-Data-Types)
- [2.1. Encoder and ModulatedEncoder Traits](2.1-Encoder-and-ModulatedEncoder-Traits)
- [2.2. Output Types: SpikeEvent and EncodedOutput](2.2-Output-Types-SpikeEvent-and-EncodedOutput)
- [2.3. Error Handling and Validation](2.3-Error-Handling-and-Validation)
- [2.4. Spike Time Model: TickOffset, Timebase, TimeModel](2.4-Spike-Time-Model-TickOffset-Timebase-TimeModel)
- [2.5. SpikeSink and Zero-Allocation Encoding](2.5-SpikeSink-and-Zero-Allocation-Encoding)
- [2.6. StreamingEncoder: Bounded Buffering and Flush Policies](2.6-StreamingEncoder-Bounded-Buffering-and-Flush-Policies) *(new)*
- [3. Encoder Implementations](3-Encoder-Implementations)
- [3.1. RateEncoder](3.1-RateEncoder)
- [3.2. PopulationEncoder](3.2-PopulationEncoder)
- [3.3. DeltaEncoder](3.3-DeltaEncoder)
- [3.4. Temporal Encoders: Phase, Latency, and Derivative](3.4-Temporal-Encoders-Phase-Latency-and-Derivative)
- [3.5. PredictiveEncoder and TemporalEncoder](3.5-PredictiveEncoder-and-TemporalEncoder)
- [3.6. PoissonEncoder and Stochastic Spike Generation](3.6-PoissonEncoder-and-Stochastic-Spike-Generation)
- [3.7. EmbeddingRateEncoder](3.7-EmbeddingRateEncoder)
- [4. Neuromodulation System](4-Neuromodulation-System)
- [4.1. NeuroModulators and GainCurves](4.1-NeuroModulators-and-GainCurves)
- [4.2. Sibling-Crate Architecture and Adapter Pattern](4.2-Sibling-Crate-Architecture-and-Adapter-Pattern)
- [5. ndarray Integration](5-ndarray-Integration)
- [5.1. NdarrayEncoderExt API Reference](5.1-NdarrayEncoderExt-API-Reference)
- [5.2. ndarray Usage Patterns and Examples](5.2-ndarray-Usage-Patterns-and-Examples)
- [6. Serialization and State Persistence](6-Serialization-and-State-Persistence)
- [6.1. Serde Feature and Supported Types](6.1-Serde-Feature-and-Supported-Types)
- [6.2. Legacy Migration and Custom Deserializers](6.2-Legacy-Migration-and-Custom-Deserializers)
- [6.3. Wire-Format Compatibility: Fixtures and Golden Tests](6.3-Wire-Format-Compatibility-Fixtures-and-Golden-Tests) *(new)*
- [7. RNG Subsystem](7-RNG-Subsystem)
- [7.1. RNG API and Thread-Local Generator](7.1-RNG-API-and-Thread-Local-Generator)
- [7.2. WASM Compatibility and Reproducible Experiments](7.2-WASM-Compatibility-and-Reproducible-Experiments)
- [8. Examples](8-Examples)
- [8.1. Encoder Examples Walkthrough](8.1-Encoder-Examples-Walkthrough)
- [8.2. Advanced Examples: Timebase, Sinks, ndarray, and Sibling Gains](8.2-Advanced-Examples-Timebase-Sinks-ndarray-and-Sibling-Gains)
- [8.3. Streaming, Modulation, and Visualization Examples](8.3-Streaming-Modulation-and-Visualization-Examples) *(new)*
- [9. Performance and Benchmarks](9-Performance-and-Benchmarks)
- [9.1. Throughput Benchmarks](9.1-Throughput-Benchmarks)
- [9.2. Allocation Benchmarks](9.2-Allocation-Benchmarks)
- [10. Infrastructure and CI](10-Infrastructure-and-CI)
- [10.1. CI Pipeline and MSRV Enforcement](10.1-CI-Pipeline-and-MSRV-Enforcement)
- [10.2. Docker and Dev Container](10.2-Docker-and-Dev-Container)
- [10.3. Code Quality, Coverage, and Review Gate](10.3-Code-Quality-Coverage-and-Review-Gate)
- [11. Testing and Validation](11-Testing-and-Validation)
- [11.1. Behavioral and Sink Tests](11.1-Behavioral-and-Sink-Tests)
- [11.2. Time Semantics, Public API, and Checkpoint Tests](11.2-Time-Semantics-Public-API-and-Checkpoint-Tests)
- [11.3. Reference Decoders and Property Tests](11.3-Reference-Decoders-and-Property-Tests) *(new)*
- [12. Glossary](12-Glossary)

</details>

---

*Written from code at `main` @ `e1e8ae8` (page 3.1 refreshed for #116 and #117; earlier refreshes noted on each page).*
*Last updated: 2026-10-26 by Wiki Keeper (Grok Bot).*
*Pages 1 to 12 started as a Devin DeepWiki mirror at `0ba9ee3`. The pages touched in this refresh were checked against the source. DeepWiki is used only as a cross-check.*
