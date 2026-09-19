# axon-encoder

[![DeepWiki](https://deepwiki.com/badge.svg)](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/axon-encoder?branch=main)

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

**Flexible sensory encoding for spiking neural networks — continuous data → spike events.**

| | |
|--|--|
| **Version** | **0.4.0** (first crates.io release, experimental pre-1.0) |
| **Tip (main)** | [`0ba9ee3`](https://github.com/Limen-Neural/axon-encoder/commit/0ba9ee3) |
| **Tag** | [v0.4.0](https://github.com/Limen-Neural/axon-encoder/releases/tag/v0.4.0) |
| **crates.io** | https://crates.io/crates/axon-encoder |
| **docs.rs** | https://docs.rs/axon-encoder |
| **Edition / MSRV** | 2024 / **Rust 1.98.1** |
| **License** | MIT OR Apache-2.0 |
| **Image** | `ghcr.io/limen-neural/axon-encoder:0.4.0` |

Bridge between analog telemetry/sensor streams and event-driven SNN inputs. Deterministic and stochastic encoders, encoding-local gain curves, optional `ndarray` / `serde`. Not an SNN simulator, plasticity engine, or FPGA backend.

## Features

| Area | Capability |
|------|------------|
| Encoders | Rate, Delta, Temporal, Population, Predictive, Derivative, Latency, Phase, EmbeddingRate |
| Sinks | `SpikeSink` + `encode_into` / `encode_step_into` — allocation-reusing spike output |
| Time | Call-relative `TickOffset` timestamps, `Timebase`, `TimeCursor` (checked arithmetic) |
| Stochastic | Poisson + rate sampling via thread-local `rand` |
| Traits | `Encoder`, object-safe `ModulatedEncoder`, object-safe `SpikeSink` |
| Validation | Fallible `try_new` → `EncoderError` |
| Time | Explicit `dt_seconds` on rate / Poisson Hz paths |
| Features | `ndarray`, `serde` (no `cuda` feature in 0.4.0) |

## Start Here

| Page | Description |
|------|-------------|
| [Overview](Overview) | Dual sources (Cubic + Devin + package) + wiki map |
| [Release Notes](Release-Notes) | v0.4.0 publish (crates.io, GHCR, tag) |
| [Getting Started](Getting-Started) | Install, quick start, dt semantics |
| [Architecture](Architecture) | Owns / does not own |
| [Encoder Trait](Encoder-Trait) | `Encoder` + `ModulatedEncoder` |
| [Data Types](Data-Types) | SpikeEvent, EncodedOutput, config |
| [Encoding Strategies](Encoding-Strategies) | All encoders |
| [Neuromodulation](Neuromodulation) | Gains and modulators |
| [Randomness and Reproducibility](Randomness-and-Reproducibility) | RNG |
| [Error Handling](Error-Handling) | EncoderError |
| [API and Extensions](API-and-Extensions) | Features, custom encoders |
| [Examples](Examples) | Gallery |
| [Performance and Hardware](Performance-and-Hardware) | Benches, REVIEW gate |
| [CI and Quality](CI-and-Quality) | Workflows, Docker publish |
| [WASM](WASM) | WebAssembly notes |
| [Ecosystem](Ecosystem) | Sibling crates (no mutual deps) |
| [Glossary](Glossary) | Terms |

## Quick start

```toml
[dependencies]
axon-encoder = "0.4"
```

```rust
use axon_encoder::prelude::*;

let mut encoder = RateEncoder::try_new(5.0, 100.0, (0.0, 1.0), 0.010)
    .expect("valid RateEncoder");
let input: Vec<f32> = (0..256).map(|i| i as f32 / 255.0).collect();
let output = encoder.encode(&input);
```

## License

Dual-licensed under MIT or Apache-2.0 at your option.

---

*Last updated: 2026-09-18*
*Updated by: Devin (Cognition)*
*Package tip reference: `0ba9ee3` (main, v0.4.0 — crates.io + GHCR)*
*Cubic: [page-home](https://www.cubic.dev/wikis/Limen-Neural/axon-encoder?page=page-home) (outdated vs publish; topology only)*
*Devin DeepWiki: [axon-encoder](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/axon-encoder?branch=main) @ `0ba9ee3`*
