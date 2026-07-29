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

## Related

- [Encoding Strategies](Encoding-Strategies)
- [WASM](WASM)


---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `2c13ba9` (main, v0.4.0)*
*Cubic wiki outline: [page-home](https://www.cubic.dev/wikis/Limen-Neural/axon-encoder?page=page-home)*

