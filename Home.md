# axon-encoder

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

**Flexible sensory encoding for spiking neural networks — continuous data → spike events.**

**Version:** 0.4.0 | **Edition:** 2024 | **License:** MIT OR Apache-2.0

Bridge between analog telemetry/sensor streams and event-driven SNN inputs. Deterministic and stochastic encoders, neuromodulator gain curves, optional `ndarray` / `serde` features. Not an SNN simulator, plasticity engine, or FPGA backend.

## Features

| Area | Capability |
|------|------------|
| Encoders | Rate, Delta, Temporal, Population, Predictive, Derivative, Latency, Phase |
| Stochastic | Poisson + rate sampling via thread-local `rand` |
| Traits | `Encoder`, object-safe `ModulatedEncoder` |
| Validation | Fallible `try_new` → `EncoderError` |
| Time | Explicit `dt_seconds` on rate / Poisson Hz paths |
| Features | `ndarray`, `serde`; empty `cuda` flag reserved |

## Start Here

| Page | Description |
|------|-------------|
| [Overview](Overview) | Wiki map + Cubic outline |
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
| [CI and Quality](CI-and-Quality) | Workflows |
| [WASM](WASM) | WebAssembly notes |
| [Ecosystem](Ecosystem) | Sibling crates |
| [Glossary](Glossary) | Terms |

## Quick start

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

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `2c13ba9` (main, v0.4.0)*
*Cubic wiki outline: [page-home](https://www.cubic.dev/wikis/Limen-Neural/axon-encoder?page=page-home)*

