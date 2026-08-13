# WASM

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

When targeting `wasm32-unknown-unknown`, configure a working **getrandom** backend for that target (often JS/browser features required by your toolchain). Stochastic encoders depend on `rand` / OS or host entropy.

Deterministic encoders (delta, latency, many temporal paths) do not require entropy.

## Related

- [Randomness and Reproducibility](Randomness-and-Reproducibility)

---

*Last updated: 2026-08-13*
*Updated by: Grok Build: Grok 4.6 (xhigh)*
*Package tip reference: `102946f` (main, v0.4.0 — crates.io + GHCR)*
*Cubic: [page-home](https://www.cubic.dev/wikis/Limen-Neural/axon-encoder?page=page-home) (outdated vs publish; topology only)*
*Devin DeepWiki: [axon-encoder](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/axon-encoder?branch=main) @ `102946f`*
