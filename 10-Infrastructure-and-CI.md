<!-- DeepWiki source=Limen-Neural/axon-encoder branch=main locale=en commit=0ba9ee36 generated_at=2026-09-19T01:12:16.393605 -->

# Infrastructure and CI

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.deepsource.toml](https://github.com/Limen-Neural/axon-encoder/blob/main/.deepsource.toml)
- [.github/workflows/ci.yml](https://github.com/Limen-Neural/axon-encoder/blob/main/.github/workflows/ci.yml)
- [LICENSE-APACHE-2.0](https://github.com/Limen-Neural/axon-encoder/blob/main/LICENSE-APACHE-2.0)
- [LICENSE-MIT](https://github.com/Limen-Neural/axon-encoder/blob/main/LICENSE-MIT)
- [rust-toolchain.toml](https://github.com/Limen-Neural/axon-encoder/blob/main/rust-toolchain.toml)

</details>



The `axon-encoder` project employs a rigorous CI/CD infrastructure designed to ensure cross-platform compatibility, strict Minimum Supported Rust Version (MSRV) enforcement, and high code quality. The infrastructure is built around GitHub Actions, Docker containers for reproducible development, and automated quality gates for linting and testing.

For details on each sub-topic, refer to the child pages:
- CI Pipeline and MSRV Enforcement: [CI Pipeline and MSRV Enforcement](#10.1)
- Docker and Dev Container: [Docker and Dev Container](#10.2)
- Code Quality, Coverage, and Review Gate: [Code Quality, Coverage, and Review Gate](#10.3)

> [!NOTE]
> **Current (2026-10-14, Wiki Keeper (Grok Bot), `bf5ded1`):** MSRV pins are **1.99.0** everywhere. `ci.yml` has three jobs: `wasm` (browser-WASM check), `audit` (`cargo-audit` 0.22.2 → `cargo audit`), and `validate` (OS matrix). `coverage.yml` (cargo-llvm-cov → Codecov + Codacy) uses the same pin. **There is no release/publish workflow and no production Docker image.** Docker release packaging was retired in `0ba9ee3` (#92), and the crates.io 0.6.0 publish has no matching tag. Only `.devcontainer/` remains, plus `.agents/setup` and `.agents/resume` for orbs, which read `rust-toolchain.toml`.

## CI Pipeline and Toolchain Pinning

The project uses a centralized toolchain management strategy where the Rust version is pinned across all configuration files. This "Single Source of Truth" approach ensures that developers, CI runners, and Docker containers all operate on the exact same compiler version (`1.98.1`) [.github/workflows/ci.yml:29-57](), [rust-toolchain.toml:1-4]().

### MSRV Enforcement
The CI workflow includes a specialized bash script that parses multiple files to verify that the MSRV pins are synchronized [.github/workflows/ci.yml:61-112](). If any of the configuration files disagree on the Rust version, the build fails:
*   `Cargo.toml` (`rust-version` field) [.github/workflows/ci.yml:66]()
*   `rust-toolchain.toml` (`channel` field) [.github/workflows/ci.yml:67]()
*   `.github/workflows/ci.yml` (`toolchain:` pin) [.github/workflows/ci.yml:54-57]()
*   `.devcontainer/Dockerfile` (`FROM rust:` tag) [.github/workflows/ci.yml:102-108]()

### Automated Workflow
The primary CI job runs across an OS matrix (`ubuntu-latest`, `macos-latest`, `windows-latest`) to guarantee cross-platform reliability [.github/workflows/ci.yml:40-45](). The pipeline executes formatting checks [.github/workflows/ci.yml:117-119](), clippy lints [.github/workflows/ci.yml:121-122](), feature matrix tests (`default`, `serde`, `all-features`) [.github/workflows/ci.yml:124-131](), and documentation verification [.github/workflows/ci.yml:133-135](). Additionally, a dedicated `wasm` job validates the `wasm32-unknown-unknown` target with `serde` and `wasm-js` features [.github/workflows/ci.yml:17-38]().

For details on the specific GitHub Action steps and the MSRV verification logic, see [CI Pipeline and MSRV Enforcement](#10.1).

### CI Toolchain Synchronization
The following diagram illustrates how the CI pipeline synchronizes the environment across different configuration entities.

**MSRV Synchronization Map**
```mermaid
graph TD
    subgraph "Config_Space"
        A["Cargo.toml (rust-version)"]
        B["rust-toolchain.toml (channel)"]
        C[".devcontainer/Dockerfile (FROM rust:tag)"]
    end

    subgraph "Execution_Space"
        D["ci.yml (dtolnay/rust-toolchain)"]
        E["Verify_MSRV_pins_agree_script"]
    end

    A --- E
    B --- E
    C --- E
    D --- E
    E -->|"Fails CI if mismatched"| F["Build_Status"]
```
Sources: [.github/workflows/ci.yml:52-112](), [rust-toolchain.toml:1-5]()

## Docker and Containerization

The project provides container configurations to support reproducible development and container-based workflows. The setup aligns closely with the MSRV pins to ensure compilation consistency across host environments.

For the `.devcontainer` setup, see [Docker and Dev Container](10.2-Docker-and-Dev-Container). Automated image publishing no longer exists.

## Code Quality and Monitoring

Beyond standard CI tests, `axon-encoder` integrates static analysis tools such as DeepSource [.deepsource.toml:1-13](), licensing frameworks under MIT and Apache-2.0 [LICENSE-MIT:1-19](), [LICENSE-APACHE-2.0:1-137](), and review checklists to protect public API surfaces.

For details on coverage configuration and quality gates, see [Code Quality, Coverage, and Review Gate](#10.3).

### Infrastructure Component Interaction
This diagram shows how the infrastructure components interact to validate a single Pull Request.

**PR Validation Flow**
```mermaid
sequenceDiagram
    participant Dev as "Developer (Local)"
    participant GHA as "GitHub Actions (CI)"
    participant Quality as "DeepSource/Linters"

    Dev->>GHA: git push (Trigger main/PR)
    GHA->>GHA: Verify MSRV (bash script)
    GHA->>GHA: cargo test --all-features
    GHA->>Quality: Static Analysis
    Quality-->>GHA: Quality Gates Pass/Fail
    GHA-->>Dev: Green Checkmark
```
Sources: [.github/workflows/ci.yml:4-135](), [.deepsource.toml:1-13]()

| Tool | Purpose | Source |
| :--- | :--- | :--- |
| `rust-toolchain.toml` | Local developer toolchain pinning | [rust-toolchain.toml:1-5]() |
| `rust-cache` | Accelerates CI by caching dependencies | [.github/workflows/ci.yml:114-115]() |
| `clippy` | Static analysis and linting | [.github/workflows/ci.yml:121-122]() |
| `DeepSource` | Static analysis and secrets scanning | [.deepsource.toml:1-13]() |

Sources: [.github/workflows/ci.yml:1-135](), [rust-toolchain.toml:1-5](), [.deepsource.toml:1-13]()
