# Architecture

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## Owns

- Sensory encoding algorithms (rate, delta, temporal, population, predictive, derivative, latency, phase)
- Continuous → spike event translation
- Deterministic and stochastic (Poisson) pipelines
- Encoding-local gain evaluation (`EncodingGains`, optional named modulator bags)
- Optional ndarray view helpers / serde (feature-gated)

## Does not own

- Full SNN simulation, network topology, or synaptic plasticity (STDP)
- Long-horizon biological neuromodulator *dynamics* or reward loops (this crate only provides encoding-local gain helpers)
- FPGA / ASIC / GPU device bindings

Apps that need both encoding and a separate neuromodulator runtime combine them with an **adapter** that maps external state into `EncodingGains`. Neither crate should depend on the other. See [Ecosystem](Ecosystem).

## Design principles

- **Simplicity & focus** — encoding only
- **Performance** — tight encode loops, minimal alloc
- **Accessibility** — prelude, examples, fallible constructors

## Module map

```text
src/
├── lib.rs          # Encoder, ModulatedEncoder, prelude
├── encoder.rs      # re-exports / shared encoder surface
├── encoders/       # concrete strategies
├── poisson.rs      # PoissonEncoder
├── modulators.rs   # NeuroModulators, GainCurve, EncodingGains
├── types.rs        # SpikeEvent, EncodedOutput, EncoderConfig
├── error.rs        # EncoderError
├── rng.rs          # unit-float sampling
└── ndarray_ext.rs  # feature = "ndarray"
```

## Related

- [Encoder Trait](Encoder-Trait)
- [Ecosystem](Ecosystem)
- [Neuromodulation](Neuromodulation)

---

*Last updated: 2026-08-13*
*Updated by: Grok Build: Grok 4.6 (xhigh)*
*Package tip reference: `102946f` (main, v0.4.0 — crates.io + GHCR)*
*Cubic: [page-home](https://www.cubic.dev/wikis/Limen-Neural/axon-encoder?page=page-home) (outdated vs publish; topology only)*
*Devin DeepWiki: [axon-encoder](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/axon-encoder?branch=main) @ `102946f`*
