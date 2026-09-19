# Randomness and Reproducibility

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

**Module:** `src/rng.rs`

Stochastic encoders (`RateEncoder` batch, `PopulationEncoder`, `PoissonEncoder`) sample unit floats in `[0, 1)`:

| Helper | Behavior |
|--------|----------|
| `gen_unit_f32()` | Thread-local `rand` — **not** cross-run reproducible |
| `gen_unit_f32_with_rng(&mut rng)` | Inject seeded RNG (e.g. `StdRng`) for experiments |

These helpers are for **sensory / spike sampling**, not cryptography.

## Determinism and checkpoint continuation

With `features = ["serde"]`, stateful encoders round-trip their state (e.g.
`EmbeddingRateEncoder`'s per-channel membrane potentials), so a session can be
checkpointed and resumed mid-stream with identical continuation — proven by the
replay tests in `tests/checkpoint_continuation.rs` (#86).

## Related

- [Encoding Strategies](Encoding-Strategies)
- [WASM](WASM)

---

*Last updated: 2026-09-18*
*Updated by: Devin (Cognition)*
*Package tip reference: `0ba9ee3` (main, v0.4.0 — crates.io + GHCR)*
*Cubic: [page-home](https://www.cubic.dev/wikis/Limen-Neural/axon-encoder?page=page-home) (outdated vs publish; topology only)*
*Devin DeepWiki: [axon-encoder](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/axon-encoder?branch=main) @ `0ba9ee3`*
