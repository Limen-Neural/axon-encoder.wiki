# Neuromodulation

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

**Module:** `src/modulators.rs`

## State

`NeuroModulators` tracks levels that decay over time (dopamine, cortisol, acetylcholine, tempo — see source for decay constants).

## Gains

| Type | Role |
|------|------|
| `GainCurve` | Map modulator level → multiplier |
| `ModulatorGainCurves` / `NeuromodulatorGainCurves` | Per-modulator / composed curves |
| `EncodingGains` | Scales: threshold, sensitivity, firing rate, latency (`sanitize` for implementors) |

Zero-scale semantics (summary):

- threshold scale 0 → maximum sensitivity  
- sensitivity / rate scale 0 → suppression  
- latency scale 0 → instantaneous (timestamp 0)  

## Apply

```rust
// Via ModulatedEncoder / inherent wrappers
encoder.encode_with_modulators(&input, &modulators, &gain_curves);
encoder.encode_step_with_modulators(&input, &modulators, &gain_curves);
```

## Related

- [Encoder Trait](Encoder-Trait)
- [Testing](https://github.com/Limen-Neural/axon-encoder/blob/main/tests/modulated_encoder_tests.rs)

---

*Last updated: 2026-08-13*
*Updated by: Grok Build: Grok 4.6 (xhigh)*
*Package tip reference: `102946f` (main, v0.4.0 — crates.io + GHCR)*
*Cubic: [page-home](https://www.cubic.dev/wikis/Limen-Neural/axon-encoder?page=page-home) (outdated vs publish; topology only)*
*Devin DeepWiki: [axon-encoder](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/axon-encoder?branch=main) @ `102946f`*
