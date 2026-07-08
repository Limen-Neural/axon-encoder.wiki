# Axon Encoder Wiki

`axon-encoder` is a Rust library for translating continuous values into spike-based representations for spiking neural networks.

## What This Library Covers

- Deterministic and probabilistic sensory encoders
- Batch and streaming conversion paths through the `Encoder` trait
- Utility spike generators such as `PoissonEncoder`
- Core data types such as `SpikeEvent`, `EncodedOutput`, and `EncoderConfig`

## Start Here

- [Getting Started](Getting-Started)
- [Encoding Strategies](Encoding-Strategies)
- [API and Extensions](API-and-Extensions)
- [Performance and Hardware](Performance-and-Hardware)

## Available Surfaces On `main`

- `RateEncoder`
- `DeltaEncoder`
- `TemporalEncoder`
- `PopulationEncoder`
- `PredictiveEncoder`
- `DerivativeEncoder`
- `PoissonEncoder`
- `NeuroModulators`

This wiki intentionally describes the currently merged surface on `main`. Draft pull requests and experimental branches are not documented here until they land.
