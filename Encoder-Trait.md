# Encoder Trait

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## `Encoder`

```rust
pub trait Encoder {
    fn encode(&mut self, input: &[f32]) -> EncodedOutput;      // batch
    fn encode_step(&mut self, input: &[f32]) -> EncodedOutput; // streaming (default → encode)
    fn reset(&mut self);
}
```

Stateful encoders override `encode_step` and `reset`.

## `ModulatedEncoder`

Object-safe extension of `Encoder` for neuromodulator-driven gains:

```rust
pub trait ModulatedEncoder: Encoder {
    fn encode_with_gains(&mut self, input: &[f32], gains: EncodingGains) -> EncodedOutput;
    fn encode_step_with_gains(&mut self, input: &[f32], gains: EncodingGains) -> EncodedOutput;
    fn encode_with_modulators(...);
    fn encode_step_with_modulators(...);
}
```

Use `&mut dyn ModulatedEncoder` when the concrete type is erased. Concrete types also expose **inherent** `encode_with_modulators` wrappers so call sites need not import the trait.

**Note:** `DerivativeEncoder` historically may not implement full modulator path — prefer encoders listed in modulators tests / docs.

## Related

- [Neuromodulation](Neuromodulation)
- [Data Types](Data-Types)


---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `2c13ba9` (main, v0.4.0)*
*Cubic wiki outline: [page-home](https://www.cubic.dev/wikis/Limen-Neural/axon-encoder?page=page-home)*

