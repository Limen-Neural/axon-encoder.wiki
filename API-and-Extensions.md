# API and Extensions

## Core Trait

The main extension point is the `Encoder` trait:

```rust
pub trait Encoder {
    fn encode(&mut self, input: &[f32]) -> EncodedOutput;
    fn encode_step(&mut self, input: &[f32]) -> EncodedOutput;
    fn reset(&mut self);
}
```

Implement `encode()` when your encoder can process a complete sample at once, and override `encode_step()` when streaming state matters.

## Output Types

- `SpikeEvent`: one spike with channel, timestamp, and polarity
- `EncodedOutput`: spike vector plus optional embeddings and metadata
- `EncoderConfig`: convenience configuration for default channel counts

## Writing A Custom Encoder

Typical pattern:

1. Store constructor parameters and any streaming state in a struct.
2. Normalize or clamp input values inside `encode()` or `encode_step()`.
3. Push `SpikeEvent`s into an `EncodedOutput`.
4. Reset accumulated state in `reset()`.

## Current Modulation Surface

The crate currently exposes `NeuroModulators` as a small state container:

- `dopamine`
- `cortisol`
- `acetylcholine`
- `tempo`

`NeuroModulators::decay()` applies built-in decay factors to those fields. There is not currently a separate public `Modulator` trait on `main`.

## Prelude Usage

Most consumers should start with:

```rust
use axon_encoder::prelude::*;
```

The prelude re-exports the common encoders, types, and traits needed for typical usage.
