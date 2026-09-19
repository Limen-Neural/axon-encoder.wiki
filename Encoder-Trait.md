# Encoder Trait

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## `Encoder`

```rust
pub trait Encoder {
    fn encode(&mut self, input: &[f32]) -> EncodedOutput;      // batch
    fn encode_step(&mut self, input: &[f32]) -> EncodedOutput; // streaming (default → encode)
    fn encode_into(&mut self, input: &[f32], sink: &mut dyn SpikeSink);      // batch, no allocation
    fn encode_step_into(&mut self, input: &[f32], sink: &mut dyn SpikeSink); // streaming, no allocation
    fn time_model(&self) -> TimeModel;   // how a call maps onto the caller's timeline
    fn reset(&mut self);
}
```

Stateful encoders override `encode_step` and `reset`; a stateful encoder that
overrides `encode_step` must also override `encode_step_into`, or the two
streaming paths drift apart. `PoissonEncoder` implements no `Encoder` path at
all (documented exception in `src/lib.rs`).

## `SpikeSink` — allocation-reusing output

`encode` hands back an owned `EncodedOutput`, which means a fresh
`Vec<SpikeEvent>` per call. `SpikeSink` is the no-allocate seam: a
single-method, object-safe trait for "somewhere spikes can be written".
`encode_into` / `encode_step_into` write through it instead of allocating.
The crate ships adapters for `Vec<SpikeEvent>` and `EncodedOutput`; downstream
event buffers, ring queues, hardware FIFOs, and format translators implement
the trait themselves.

Contract (from `src/sink.rs`):

- Encoders **append** — never clear, truncate, or reorder. Clear the sink
  between calls if you want one step per buffer.
- Spikes arrive in the same order, channels, `TickOffset`s, and polarities the
  returning APIs would produce.
- Only spikes travel this path: `EncodedOutput::embeddings` is not produced by
  sink-based encoders in this crate.
- A sink that **panics** ends the call (spikes already accepted stay); the
  encoder's state is then unspecified — reuse it only after `reset()`.

```rust
let mut encoder = DeltaEncoder::try_new(0.1, 3)?;
let mut buffer: Vec<SpikeEvent> = Vec::new();
for step in [[0.5, 0.0, 0.0], [0.5, 0.9, 0.0]] {
    buffer.clear(); // keeps the capacity, drops last step's contents
    encoder.encode_step_into(&step, &mut buffer);
}
```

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

*Last updated: 2026-09-18*
*Updated by: Devin (Cognition)*
*Package tip reference: `0ba9ee3` (main, v0.4.0 — crates.io + GHCR)*
*Cubic: [page-home](https://www.cubic.dev/wikis/Limen-Neural/axon-encoder?page=page-home) (outdated vs publish; topology only)*
*Devin DeepWiki: [axon-encoder](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/axon-encoder?branch=main) @ `0ba9ee3`*
