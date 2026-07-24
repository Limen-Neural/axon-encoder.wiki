# Randomness and Reproducibility

Stochastic encoders in `axon-encoder` turn continuous values into spikes by
comparing intensities (or tuning responses) to unit floats in `[0, 1)`. That
pattern follows classic **rate** and **population** coding ideas in neural
systems, where information is carried by firing density or ensemble activity
rather than a single deterministic bit ([1][2][3]).

As of **PR #50**, those unit floats come from **`rand` 0.10.2** via
thread-local generation (`rand::rng()` / `rng.random::<f32>()`), not a shared
global xorshift seed on an `AtomicU64`.

## Which encoders sample?

| Encoder | Role of randomness |
|---------|-------------------|
| `RateEncoder` | Batch path: spike if unit float &lt; Poisson probability `1-exp(-rate_hz·dt)` (rate-style intensity coding [1][2]); streaming `encode_step` is deterministic (phase + pending queue, no sample) |
| `PopulationEncoder` | Spike if unit float &lt; Gaussian tuning rate (population / ensemble representation [1][2]) |
| `PoissonEncoder` | Independent Bernoulli draws per step (stochastic train generation) |

Streaming `RateEncoder::encode_step` uses a fractional phase plus exact whole-spike
queue and does **not** sample per step; batch `encode` does (Poisson probability
from rate × `dt_seconds`). Pure rate codes have known limits in biology and
theory ([4]); this library still offers temporal, latency, and phase encoders
when timing matters more than average rate.

## Public API

```rust
/// Thread-local draw in [0, 1). Not reproducible across process runs.
pub fn gen_unit_f32() -> f32;

/// Draw from a caller-provided RNG (seeded StdRng for experiments).
pub fn gen_unit_f32_with_rng<R: rand::Rng + ?Sized>(rng: &mut R) -> f32;
```

Implementation depends on the Rust [`rand`](https://docs.rs/rand) crate
(0.10.x APIs: `rng()`, `random`) ([9]). Production encode loops for Rate /
Population / Poisson obtain **one** `rand::rng()` handle per call and reuse it
via `gen_unit_f32_with_rng`, avoiding a TLS lookup per sample.

## Default vs reproducible experiments

Pseudorandom generators produce sequences that *look* random but are fully
determined by algorithm and seed; knowing the seed reproduces the stream ([5]).
That property is essential for debugging and scientific workflows.

| Mode | How | Result |
|------|-----|--------|
| Default | `gen_unit_f32()` / internal `rand::rng()` | Different spike trains across runs (OS entropy) |
| Seeded | `StdRng::seed_from_u64(seed)` + `gen_unit_f32_with_rng` | Same sequence for same seed and algorithm |

For scientific computation and simulation, **reproducibility and speed** are
often prioritized over cryptographic hardness when statistical quality is
adequate ([7]). Prefer an explicit seeded generator when experiments must match
across machines or paper revisions.

Example (experiments / tests):

```rust
use axon_encoder::rng::gen_unit_f32_with_rng;
use rand::{rngs::StdRng, SeedableRng};

let mut rng = StdRng::seed_from_u64(42);
let u = gen_unit_f32_with_rng(&mut rng); // deterministic for this seed
```

Stock encoder methods (`RateEncoder::encode`, etc.) still use the default
thread-local generator. For full encoder-level determinism, drive sampling with
the helpers above where your pipeline allows.

## Security note

Most PRNGs are **not** cryptographically secure: they pass everyday statistical
checks but do not resist reverse-engineering or state-compromise the way a
**CSPRNG** must ([5][6]). NIST and crypto literature reserve “cryptographic PRNG”
properties for secret-seed, attack-resistant generators ([6]).

These helpers are for **sensory / spike sampling**, not for cryptographic
secrets, tokens, keys, or nonces. Do not treat `gen_unit_f32` as a CSPRNG API.

*(Optional context only: NIST publishes statistical test suites such as
SP 800-22 for evaluating RNG bitstreams [8]. This crate does **not** claim
compliance with that suite.)*

## WebAssembly

Targets such as `wasm32-unknown-unknown` need a working
[`getrandom`](https://docs.rs/getrandom) backend for that platform ([10]) (often
a JS/browser feature set). Without it, building or running stochastic encoders
can fail at link or runtime.

## Related pages

- [Encoding Strategies](Encoding-Strategies) — where sampling appears in the math
- [Getting Started](Getting-Started) — install and examples
- [Performance and Hardware](Performance-and-Hardware) — LIM-807 and benches

## References

1. Wikipedia contributors. *Neural coding*.  
   https://en.wikipedia.org/wiki/Neural_coding
2. Recent advances in spike-based neural coding for tactile perception.  
   *Microsystems & Nanoengineering* (2025).  
   https://www.nature.com/articles/s41378-025-01074-3
3. Neural Coding in Spiking Neural Networks: A Comparative Study…  
   https://pmc.ncbi.nlm.nih.gov/articles/PMC7970006/
4. Gerstner, W. et al. *Neuronal Dynamics* — §7.6 The Problem of Neural Coding.  
   https://neuronaldynamics.epfl.ch/online/Ch7.S6.html
5. Wikipedia contributors. *Random number generation*.  
   https://en.wikipedia.org/wiki/Random_number_generation
6. Wikipedia contributors. *Cryptographically secure pseudorandom number generator*;  
   NIST CSRC glossary: *PRNG*.  
   https://en.wikipedia.org/wiki/Cryptographically_secure_pseudorandom_number_generator  
   https://csrc.nist.gov/glossary/term/prng
7. Computational Statistics with R — Random number generation (scientific vs cryptographic priorities).  
   https://cswr.nrhstat.org/random-number-generation
8. NIST SP 800-22 Rev. 1a — Statistical Test Suite for RNG/PRNG (context only; no compliance claim).  
   https://nvlpubs.nist.gov/nistpubs/legacy/sp/nistspecialpublication800-22r1a.pdf
9. Rust `rand` crate documentation.  
   https://docs.rs/rand  
   https://crates.io/crates/rand
10. Rust `getrandom` crate documentation.  
    https://docs.rs/getrandom

---

*Last updated: July 24, 2026*
*Updated by: Grok Build agent: Grok 4.5*
*Crate tip reference: `8fff049` (main, through PR #57)*
