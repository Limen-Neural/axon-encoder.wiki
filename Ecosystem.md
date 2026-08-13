# Ecosystem

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

`axon-encoder` is the **sensory front-end**: continuous values in, `EncodedOutput` / `SpikeEvent`s out. Downstream simulators, topology crates, or hardware backends consume those events. This crate does **not** depend on those packages, and they must not depend on this crate if they are treated as siblings.

## Sibling policy (encoding vs neuromodulator runtime)

| Direction | Allowed? |
|-----------|----------|
| `axon-encoder` → neuromodulator runtime crate | **Forbidden** |
| neuromodulator runtime → `axon-encoder` | **Forbidden** |
| Application / adapter → both | **Required** to combine them |

Map external modulator (or policy) state into generic `EncodingGains` in the app. Pattern: `examples/sibling_gains_adapter.rs`.

## Related

- [Architecture](Architecture)
- [Neuromodulation](Neuromodulation)
- [Examples](Examples)

---

*Last updated: 2026-08-13*
*Updated by: Grok Build: Grok 4.6 (xhigh)*
*Package tip reference: `102946f` (main, v0.4.0 — crates.io + GHCR)*
*Cubic: [page-home](https://www.cubic.dev/wikis/Limen-Neural/axon-encoder?page=page-home) (outdated vs publish; topology only)*
*Devin DeepWiki: [axon-encoder](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/axon-encoder?branch=main) @ `102946f`*
