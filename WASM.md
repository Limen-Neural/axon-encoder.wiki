# WASM

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

When targeting `wasm32-unknown-unknown`, configure a working **getrandom** backend for that target (often JS/browser features required by your toolchain). Stochastic encoders depend on `rand` / OS or host entropy.

For browsers, Web Workers, or supported Node.js hosts (Node.js 19+) on
`wasm32-unknown-unknown`, enable this crate's opt-in **`wasm-js`** feature to
select getrandom's supported `wasm_js` backend (#91). The feature stays opt-in
so non-JS and non-Web WASM consumers can select a backend appropriate to their
runtime at the final binary or application layer.

Deterministic encoders (delta, latency, many temporal paths) do not require entropy.

## Related

- [Randomness and Reproducibility](Randomness-and-Reproducibility)

---

*Last updated: 2026-09-18*
*Updated by: Devin (Cognition)*
*Package tip reference: `0ba9ee3` (main, v0.4.0 — crates.io + GHCR)*
*Cubic: [page-home](https://www.cubic.dev/wikis/Limen-Neural/axon-encoder?page=page-home) (outdated vs publish; topology only)*
*Devin DeepWiki: [axon-encoder](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/axon-encoder?branch=main) @ `0ba9ee3`*
