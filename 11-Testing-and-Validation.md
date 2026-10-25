<!-- DeepWiki source=Limen-Neural/axon-encoder branch=main locale=en commit=0ba9ee36 generated_at=2026-09-19T01:12:16.393605 -->

# Testing and Validation

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [tests/encode_into_tests.rs](https://github.com/Limen-Neural/axon-encoder/blob/main/tests/encode_into_tests.rs)
- [tests/modulated_encoder_tests.rs](https://github.com/Limen-Neural/axon-encoder/blob/main/tests/modulated_encoder_tests.rs)
- [tests/serde_tests.rs](https://github.com/Limen-Neural/axon-encoder/blob/main/tests/serde_tests.rs)

</details>



## Purpose and Scope

The `axon-encoder` integration test suite, housed within the `tests/` directory, ensures functional correctness, zero-allocation sink parity, neuromodulatory compliance, and state serialization robustness across all encoder variants. This parent page provides a high-level overview of the testing infrastructure, test organization, and feature-gated execution suites. 

For granular details on specific test modules, consult the child pages:
- **11.1 Behavioral and Sink Tests**: Covers sink parity against allocating paths, gain/modulator dynamics, and per-encoder invariants (`encode_into_tests.rs` and `modulated_encoder_tests.rs`). For details, see [Behavioral and Sink Tests](#11.1).
- **11.2 Time Semantics, Public API, and Checkpoint Tests**: Covers time tick contracts, public API surface guards, and state round-trip serialization (`serde_tests.rs`, `time_types.rs`, `time_semantics.rs`, `public_api.rs`, and `checkpoint_continuation.rs`). For details, see [Time Semantics, Public API, and Checkpoint Tests](#11.2).

- **11.3 Reference Decoders and Property Tests** *(new)*: in-tree inverse oracles (`tests/reference_decoders/`) and the `property_support` samplers. See [11.3](11.3-Reference-Decoders-and-Property-Tests).

### Test inventory at `bf5ded1` (0.6.0)

*Updated 2026-10-14 by Wiki Keeper (Grok Bot); `decode_consistency` row added 2026-10-25 for #119.*

| Test target | Feature gate | Focus |
|---|---|---|
| `tests/encode_into_tests.rs` | — | Sink parity with the allocating paths. Since 0.6.0 also checks that one-spike encoders reserve only the channels they process. |
| `tests/modulated_encoder_tests.rs` | — | `&mut dyn ModulatedEncoder` dispatch |
| `tests/time_types.rs`, `tests/time_semantics.rs` | — | Tick/time contracts. Since 0.6.0 also checks that `encode_step` calls export absolute ticks through `TimeCursor`. |
| `tests/public_api.rs` | — | API guards. *New:* `seeded_public_apis_replay_all_stochastic_encoders` and `prelude_exports_the_streaming_types`. |
| `tests/streaming_encoder_tests.rs` *(new)* | — | `StreamingEncoder` policies, backpressure, reset, panic safety ([2.6](2.6-StreamingEncoder-Bounded-Buffering-and-Flush-Policies)) |
| `tests/reference_decoders/` *(new)* | — | Latency, phase, rate, and population inverse oracles; formulas shared via `tests/common/oracles.rs` since #119 ([11.3](11.3-Reference-Decoders-and-Property-Tests)) |
| `tests/decode_consistency.rs` | — | Decoder contract: probe-grid round-trips, polarity, emission versus time order, overlapping Phase windows (#119, `410c942`; [11.3](11.3-Reference-Decoders-and-Property-Tests)) |
| `tests/serde_compat/` *(new)* | `serde` | Cross-release JSON goldens v0.3/v0.4/v0.5/head ([6.3](6.3-Wire-Format-Compatibility-Fixtures-and-Golden-Tests)) |
| `tests/serde_tests.rs`, `tests/checkpoint_continuation.rs` | `serde` | Round-trips and deterministic resume |
| `src/**` unit tests (incl. `src/streaming/tests.rs`, `property_tests` in rate/population) | some need `ndarray`/`serde` | Per-module behavior |

Sources: `tests/encode_into_tests.rs:1-31`, `tests/serde_tests.rs:1-10`

---

## 11.1 Behavioral and Sink Tests Overview

Behavioral and sink integration tests guard the equivalence between standard allocating return paths (such as `encode` and `encode_step`) and zero-allocation sink-based counterparts (`encode_into`, `encode_step_into`, and gain-modulated variants) [tests/encode_into_tests.rs:1-70](). They verify that backing buffers advance state identically, backlogs drain correctly across steps, and trait object dispatch (`&mut dyn ModulatedEncoder`) behaves as expected [tests/encode_into_tests.rs:171-196](), [tests/modulated_encoder_tests.rs:24-87]().

### Sink Equivalence Architecture

```mermaid
graph TD
    NaturalLanguage["Natural Language: Zero-Allocation Sink Parity"] --> CodeEntities
    subgraph CodeEntities
        A["tests/encode_into_tests.rs:assert_paths_agree"]
        B["tests/encode_into_tests.rs:assert_batch_paths_agree"]
        C["tests/encode_into_tests.rs:assert_gain_paths_agree"]
        D["tests/modulated_encoder_tests.rs:encode_via_dyn"]
    end
    A --> E["Concrete Encoders (Delta, Rate, Latency, etc)"]
    B --> E
    C --> E
    D --> F["Trait Object Dispatch (&mut dyn ModulatedEncoder)"]
```
Sources: `tests/encode_into_tests.rs:15-70`, `tests/modulated_encoder_tests.rs:5-22`

For comprehensive coverage of sink invariants, stateful backlog draining, and modulator scaling behavior, see [Behavioral and Sink Tests](#11.1).

Sources: `tests/encode_into_tests.rs:1-197`, `tests/modulated_encoder_tests.rs:1-88`

---

## 11.2 Time Semantics, Public API, and Checkpoint Tests Overview

The test suite validates time progression semantics, public API stability, and serialization round-trips when the `serde` feature flag is active [tests/serde_tests.rs:1-129](). Tests explicitly check that wire formats remain backwards-compatible, configuration parameters deserialize correctly, and malformed inputs trigger validation errors rather than undefined behavior [tests/serde_tests.rs:132-161]().

### State Persistence and Serde Integration

```mermaid
graph TD
    NaturalLanguage2["Natural Language: Serialization & Schema Validation"] --> CodeEntities2
    subgraph CodeEntities2
        G["tests/serde_tests.rs:test_serde_core_io"]
        H["tests/serde_tests.rs:test_serde_encoders_and_state"]
        I["tests/serde_tests.rs:test_serde_validation_failures"]
    end
    G --> J["SpikeEvent & EncodedOutput Wire Format"]
    H --> K["RateEncoder, DeltaEncoder, PredictiveEncoder States"]
    I --> L["Malformed JSON & Invariant Violation Handling"]
```
Sources: `tests/serde_tests.rs:1-161`

For detailed breakdowns of time step/span contracts, public API surface tests, and checkpoint continuation semantics, see [Time Semantics, Public API, and Checkpoint Tests](#11.2).

Sources: `tests/serde_tests.rs:1-161`

---

## Running Feature-Gated Test Suites

Because several modules and tests rely on optional features, testing requires appropriate Cargo flags.

| Suite / Feature | Command | Description |
| :--- | :--- | :--- |
| **Default Tests** | `cargo test` | Runs core unit and integration tests without optional features. |
| **Serde Tests** | `cargo test --features serde` | Executes serialization round-trips and deserialization validation tests [tests/serde_tests.rs:1]() |
| **All Features** | `cargo test --all-features` | Runs the complete test matrix across ndarray, serde, and other integrations. |

Sources: `tests/serde_tests.rs:1-5`
