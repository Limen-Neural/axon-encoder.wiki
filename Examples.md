# Examples

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

From a git checkout of the crate:

| Example | Command |
|---------|---------|
| Rate | `cargo run --example rate_encoding` |
| Delta | `cargo run --example delta_encoding` |
| Latency | `cargo run --example latency_encoding` |
| Population | `cargo run --example population_encoding` |
| Predictive | `cargo run --example predictive_encoding` |
| Temporal | `cargo run --example temporal_encoding` |
| Ndarray | `cargo run --example ndarray_encoding --features ndarray` |
| Gain adapter | `cargo run --example sibling_gains_adapter` |

`sibling_gains_adapter` shows mapping **application-owned** state into `EncodingGains` without taking a crate dependency on an external neuromodulator runtime.

## Related

- [Getting Started](Getting-Started)
- [Encoding Strategies](Encoding-Strategies)
- [Ecosystem](Ecosystem)

---

*Last updated: 2026-08-13*
*Updated by: Grok Build: Grok 4.6 (xhigh)*
*Package tip reference: `102946f` (main, v0.4.0 — crates.io + GHCR)*
*Cubic: [page-home](https://www.cubic.dev/wikis/Limen-Neural/axon-encoder?page=page-home) (outdated vs publish; topology only)*
*Devin DeepWiki: [axon-encoder](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/axon-encoder?branch=main) @ `102946f`*
