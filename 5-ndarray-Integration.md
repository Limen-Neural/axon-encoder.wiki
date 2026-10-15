<!-- DeepWiki source=Limen-Neural/axon-encoder branch=main locale=en commit=0ba9ee36 generated_at=2026-09-19T01:12:16.393605 -->

# ndarray Integration

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [examples/ndarray_encoding.rs](https://github.com/Limen-Neural/axon-encoder/blob/main/examples/ndarray_encoding.rs)
- [src/ndarray_ext.rs](https://github.com/Limen-Neural/axon-encoder/blob/main/src/ndarray_ext.rs)

</details>



The `axon-encoder` crate provides optional integration with the `ndarray` ecosystem via the `ndarray` feature gate [Cargo.toml:46-46](). This integration is exposed through the `NdarrayEncoderExt` extension trait, which equips any type implementing `Encoder` with methods to process `ArrayView1` and `ArrayView2` types directly [src/ndarray_ext.rs:13-13]().

This is a parent page. For detailed API specifications, see [NdarrayEncoderExt API Reference](#5.1). For practical workflows, non-contiguous layout strategies, and walkthroughs, see [ndarray Usage Patterns and Examples](#5.2).

## The NdarrayEncoderExt Trait and Feature Gate

The `NdarrayEncoderExt` trait bridges the slice-based core encoding API and `ndarray` data structures, providing both allocating methods (returning `EncodedOutput` or `Vec<EncodedOutput>`) and zero-allocation streaming/batch `*_into` counterparts that write directly into caller-owned [`SpikeSink`] implementations [src/ndarray_ext.rs:4-12]().

**Diagram: Array View to Code Entities**
```mermaid
graph TD
    subgraph "Natural Language Space"
        A["1D Array View Input"]
        B["2D Array View Input"]
        C["Sink-based Zero-Allocation Path"]
    end

    subgraph "Code Entity Space"
        A --> VIEW1["ArrayView1<'_, f32>"]
        VIEW1 --> M1["NdarrayEncoderExt::encode_array1"]
        VIEW1 --> M2["NdarrayEncoderExt::encode_array1_into"]
        B --> VIEW2["ArrayView2<'_, f32>"]
        VIEW2 --> M3["NdarrayEncoderExt::encode_array2"]
        VIEW2 --> M4["NdarrayEncoderExt::encode_step_array2"]
        C --> SINK["&mut dyn SpikeSink / &mut [S]"]
        M2 --> SINK
        M4 --> SINK
    end
```
Sources: [src/ndarray_ext.rs:4-152]()

---

## Independent vs. Stateful Modes

When processing 2D arrays (`ArrayView2`), `NdarrayEncoderExt` supports two distinct operational semantics depending on whether the rows represent independent samples or a continuous temporal stream.

| Mode | Trait Method | Behavior |
| :--- | :--- | :--- |
| **Independent** | `encode_array2` / `encode_array2_into` | Snapshots the encoder via `Clone` for each row; state is not carried across rows [src/ndarray_ext.rs:31-38](). |
| **Streaming** | `encode_step_array2` / `encode_step_array2_into` | Threads a single mutable `self` across rows; state accumulates sequentially [src/ndarray_ext.rs:60-67](). |

**Diagram: 2D Encoding Modes and Code Entities**
```mermaid
graph TD
    subgraph "Natural Language Space"
        IND["Independent Batch Rows"]
        STR["Continuous Streaming Rows"]
    end

    subgraph "Code Entity Space"
        IND --> A2["NdarrayEncoderExt::encode_array2"]
        A2 --> CLONE["Clone::clone"]
        CLONE --> EN1["Encoder::encode"]
        
        STR --> S2["NdarrayEncoderExt::encode_step_array2"]
        S2 --> MUT["&mut self mutation"]
        MUT --> EN2["Encoder::encode_step"]
    end
```
Sources: [src/ndarray_ext.rs:31-75]()

For concrete examples on selecting between these modes, see [ndarray Usage Patterns and Examples](#5.2).

---

## Memory Layout Handling and Optimization

To minimize allocation overhead, `NdarrayEncoderExt` inspects the memory layout of incoming views. Contiguous standard-layout views are passed directly as slices, while non-contiguous layouts are copied into scratch buffers only when necessary [src/ndarray_ext.rs:16-18](). The `*_into` methods allow reuse of caller-owned buffers across multiple array views [examples/ndarray_encoding.rs:7-23]().

Sources: [src/ndarray_ext.rs:16-146](), [examples/ndarray_encoding.rs:7-23]()
