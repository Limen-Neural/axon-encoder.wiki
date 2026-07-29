# Architecture

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## Owns

- Sensory encoding algorithms (rate, delta, temporal, population, predictive, derivative, latency, phase)
- Continuous → spike event translation
- Deterministic and stochastic (Poisson) pipelines
- Neuromodulator gain evaluation for encoding scales
- Optional ndarray view helpers / serde (feature-gated)

## Does not own

| Concern | Elsewhere |
|---------|-----------|
| SNN simulation / STDP / network topology | synaptic-mesh, plasticity-lab, neuromod |
| Domain experiments (finance, mining) | Application crates |
| FPGA / ASIC / GPU backends | silicon-bridge, myelin-accelerator |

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


---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `2c13ba9` (main, v0.4.0)*
*Cubic wiki outline: [page-home](https://www.cubic.dev/wikis/Limen-Neural/axon-encoder?page=page-home)*

