# LMA1980

<p align="center">
  <a href="https://hook.lma1980.duckdns.org/jobs">
    <img src="https://hook.lma1980.duckdns.org/cards/LMA1980/lma1980.github.io/card.svg" alt="lma1980.github.io Factory Scorecard" width="520"/>
  </a>
</p>

<p align="center">
  <a href="https://hook.lma1980.duckdns.org/jobs"><img src="https://hook.lma1980.duckdns.org/badges/LMA1980/lma1980.github.io/status.svg" alt="CI Status"/></a>
  <a href="https://hook.lma1980.duckdns.org/jobs"><img src="https://hook.lma1980.duckdns.org/badges/LMA1980/lma1980.github.io/score.svg" alt="Quality Score"/></a>
  <a href="https://hook.lma1980.duckdns.org/jobs"><img src="https://hook.lma1980.duckdns.org/badges/LMA1980/lma1980.github.io/coverage.svg" alt="Coverage"/></a>
  <a href="https://hook.lma1980.duckdns.org/jobs"><img src="https://hook.lma1980.duckdns.org/badges/LMA1980/lma1980.github.io/benchmark.svg" alt="Benchmark"/></a>
</p>

______________________________________________________________________

Welcome to the project portal for open-source systems, heterogeneous RISC-V compute infrastructure, and AI inference runtimes.

## Mu-Console, Mu-CI & Platform Ecosystem

<p align="center">
  <a href="https://github.com/LMA1980/mu-console">
    <img src="assets/logos/muconsole-vector-badge.svg" alt="MuConsole (무 / 無 — Void Console) Vector Badge (>_∅ P1+P3)" width="160"/>
  </a>
</p>

<p align="center">
  <a href="https://hook.lma1980.duckdns.org/jobs"><img src="https://hook.lma1980.duckdns.org/badges/LMA1980/mu-console/status.svg" alt="MuConsole CI Status"/></a>
  <a href="https://hook.lma1980.duckdns.org/jobs"><img src="https://hook.lma1980.duckdns.org/badges/LMA1980/mu-console/score.svg" alt="MuConsole Quality Score"/></a>
  <a href="https://hook.lma1980.duckdns.org/jobs"><img src="https://hook.lma1980.duckdns.org/badges/LMA1980/mu-console/coverage.svg" alt="MuConsole Coverage"/></a>
  <a href="https://hook.lma1980.duckdns.org/jobs"><img src="https://hook.lma1980.duckdns.org/badges/LMA1980/mu-console/benchmark.svg" alt="MuConsole Benchmark"/></a>
</p>

Modular, Rust-native CI/CD control plane, zero-trust authorization core, artifact registry, and dual-skin WebAssembly operator console engineered for heterogeneous `x86_64`, `aarch64`, and bare-metal RISC-V (SpacemiT Key Stone K3) environments.

- [**`mu-console`**](https://github.com/LMA1980/mu-console) — Unified CI/CD and cluster **Void Console** (*Mu* / `무` / `無` = Void / Null) spanning 8 capability-gated areas (`system`, `ci`, `cd`, `ab_deploy`, `repository`, `observability`, `model_runner`, `platform`) with `HtmlCoreSkin` (default) and `WireframeSkin` (opt-in), Protocol v12 (`ApplicationSelector`, compact `SparklineCard` grids, 500-line server-side observability log pagination/filtering, `*:unredacted.read` redaction gating, and M12 UX/QoE/DFM/provenance views). Driven by dual WebAssembly modules ([`mu-console-ui`](https://github.com/LMA1980/mu-console-ui) on the main thread and [`mu-console-data`](https://github.com/LMA1980/mu-console-data) in a dedicated Web Worker) exchanging versioned `postcard` frames via [`mu-console-protocol`](https://github.com/LMA1980/mu-console-protocol), styled with [`mu-console-theme`](https://github.com/LMA1980/mu-console-theme) and [`mu-console-layout`](https://github.com/LMA1980/mu-console-layout). Vector and logo assets (`>_∅` Void Prompt, P1+P3) are published in [`assets/logos/`](assets/logos/).
- [**`mu-auth`**](https://github.com/LMA1980/mu-auth) — `#![no_std]` + `alloc` (`#![forbid(unsafe_code)]`) policy, composable folio DAG, independent role-lease, `*:unredacted.read` policies, session introspection DTOs, and optional `github-oauth` / WebAuthn Passkey verification core shared across the platform.
- [**`mu-bench`**](https://github.com/LMA1980/mu-bench) ([**Live Portal**](https://bench.lma1980.duckdns.org)) — Automated monthly RVA23 / SpacemiT K3 stage-split AI runtime benchmark suite covering `13` modalities, `11` enabled runtimes, `79` catalog models, inline sandboxed output review artifacts, and public Leptos WebAssembly regression dashboard.
- [**`mu-ci`**](https://github.com/LMA1980/mu-ci) — Declarative CI orchestration suite:
  - [**`mu-ci-controller`**](https://github.com/LMA1980/mu-ci-controller) — GitHub webhook ingestion, coalescing FIFO job queue with combinatorial DAG stage priority scoring and split-conformal ETA advisories, pipeline quality scoring (`cargo llvm-cov`, `cargo clippy`, `cargo audit`, benchmarks), `/api/auth/*` authority, and dynamic SVG scorecards.
  - [**`mu-ci-worker`**](https://github.com/LMA1980/mu-ci-worker) — WebSocket stage execution agent supporting automated workspace sync, distributed `sccache` caching (`SccacheMode::Try` / `Mandatory`), isolated `.sandbox_tmp` scratch provisioning, and `mu-sandbox-exec` stage execution.
  - [**`mu-ci-ipc`**](https://github.com/LMA1980/mu-ci-ipc) — Shared WebSocket and IPC frame definitions connecting controller and workers.
  - [**`mu-ci-tools`**](https://github.com/LMA1980/mu-ci-tools) — Compile-time `ToolAdapter` registry including Rust toolchain, documentation, and `CargoDeployAdapter` tasks.
  - [**`mu-ci-isolation`**](https://github.com/LMA1980/mu-ci-isolation) — Dual-backend monotonic sandboxing engine featuring the single-threaded `mu-sandbox-exec` (`SYS_clone3`/`openat2`/`pivot_root`) launcher, Landlock `ABI::V6`/`V7` (`CompatLevel::HardRequirement`), `polkit`-scoped transient unit `RestrictedCidrs` egress, `AUDIT_ARCH_*` seccomp across `x86_64`/`aarch64`/`riscv64`, and `qemu-system-*` + Rust `virtiofsd` `HypervisorSandbox`.
  - [**`mu-ci-web`**](https://github.com/LMA1980/mu-ci-web) — Leptos (CSR) WebAssembly queue monitor and job drill-down dashboard.
- [**`mu-cd`**](https://github.com/LMA1980/mu-cd) — Continuous delivery A/B deployment suite:
  - [**`mu-cd-controller`**](https://github.com/LMA1980/mu-cd-controller) — `CdAuthorizer`-gated release promotion, `git merge-tree` concurrent 2-parent SSH-signed PR merge verification, canary coordination, and cluster lease orchestration.
  - [**`mu-cd-agent`**](https://github.com/LMA1980/mu-cd-agent) — Unprivileged node deployment agent with `polkit` privilege split (`mu-cd-slot-actuate@.service`), `mu-cd-canary` UID-drop transient sandboxes, Btrfs `@a`/`@b` subvolume snapshots, atomic swaps, health watchdogs, and sub-second rollbacks.
  - [**`mu-cd-ipc`**](https://github.com/LMA1980/mu-cd-ipc) — Continuous delivery IPC protocol and contract types.
- [**`mu-registry`**](https://github.com/LMA1980/mu-registry) — Content-addressed SHA-256 artifact store, DuckDB metadata catalog, Cargo Sparse HTTP registry front-end, and canary integration test bundle API.

## Jero AI Runtime Solution

Distributed AI inference runtime and control plane engineered specifically for the SpacemiT Key Stone K3 SoC (16 heterogeneous RISC-V cores across general-purpose and vector/matrix clusters, 32 GB unified memory). Built around cycle-exclusive execution, systemd cgroup isolation, and hardware-accelerated RVV 1.0 / IME compute kernels.

Public repositories composing the solution:

- [**`jero-core`**](https://github.com/LMA1980/jero-core) — Foundational core abstractions, quantization types (`QuantType`), zero-copy tensor views (`TensorView`), single-prompt execution contexts, and structured platform diagnostics (`K3Error`).
- [**`jero-kernels-rvv`**](https://github.com/LMA1980/jero-kernels-rvv) — Low-level RISC-V Vector (RVV 1.0) and SpacemiT K3 A100 `XSMTVDotII` IME (`smt.vpack.vv` / `smt.vmadot`) matrix acceleration kernels.
- [**`jero-tokenizer`**](https://github.com/LMA1980/jero-tokenizer) — Tokenizer abstractions with deterministic fallback token handling for automated prompt evaluation.
- [**`jero-kv-cache`**](https://github.com/LMA1980/jero-kv-cache) — Policy-free context memory holder daemon managing bounded `mlock` shared-memory arenas and passing arena file descriptors over Unix Domain Sockets (`SCM_RIGHTS`) to survive worker restarts.
- [**`jero-engine`**](https://github.com/LMA1980/jero-engine) — Compute runtime executing tensor graphs, direct `SafeTensors` (`BF16`/`F32`) and oversized `--no-mlock` zero-copy `mmap` model streaming, thread-group synchronization, paged KV cache allocation, and M12 generative media, CAD/DFM, speculative/MTP, QoE, and embodied runtimes over `jero-kernels-rvv` and `jero-kv-cache`.
- [**`jero-manager`**](https://github.com/LMA1980/jero-manager) — Orchestration daemon and control plane handling strict `cgroup v2` domain delegation, session state and content-addressed model catalogs in DuckDB, IPC serialization over Unix Domain Sockets + shared memory, modular OpenAI/Anthropic/media/QoE/CAD-DFM/vertical APIs, `mu-auth` policy gating (`/api/mr/v1/*`), and `mu-observable-ipc` telemetry emission.
- [**`jero-arch-synthetic`**](https://github.com/LMA1980/jero-arch-synthetic) — Synthetic transformer architecture fixture for deterministic kernel, KV-cache, and integration verification.
- [**`jero-arch-llama`**](https://github.com/LMA1980/jero-arch-llama) — Meta Llama family (`llama`, `llama4` iRoPE) architecture recipe.
- [**`jero-arch-mistral`**](https://github.com/LMA1980/jero-arch-mistral) — Mistral, Mixtral (SWA / Sparse MoE), and `mistral3` architecture recipe.
- [**`jero-arch-phi3`**](https://github.com/LMA1980/jero-arch-phi3) — Microsoft Phi architecture recipe (fused slicing and LongRoPE).
- [**`jero-arch-bitnet`**](https://github.com/LMA1980/jero-arch-bitnet) — Native 1.58-bit ternary architecture recipe (BitNet b1.58, BitLinear, SubLN, A100 `XSMTVDotII`).
- [**`jero-arch-dory`**](https://github.com/LMA1980/jero-arch-dory) — NVIDIA Nemotron-Labs Dory1.0 looped latent-recurrent nGPT and `inkling2_loop` architecture recipe.
- [**`jero-arch-gemma`**](https://github.com/LMA1980/jero-arch-gemma) — Google Gemma 2, Gemma 3, and Gemma 4 architecture recipes.
- [**`jero-arch-qwen`**](https://github.com/LMA1980/jero-arch-qwen) — Qwen 2/3/3.5 MoE, `qwen4exp`, Qwen3-Embedding, and DeepSeek2 MLA architecture recipes.
- [**`jero-arch-ssm`**](https://github.com/LMA1980/jero-arch-ssm) — State-space and hybrid recurrent-transformer recipes (Mamba, Mamba2, RWKV6/7, Jamba, Zamba2, Granite, LFM2).
- [**`jero-arch-encoder`**](https://github.com/LMA1980/jero-arch-encoder) — Zero-KV bidirectional encoder, dense embedding, and cross-encoder reranker recipes (BERT, ModernBERT, Nomic, BGE, DeBERTa-v3).
- [**`jero-arch-vision`**](https://github.com/LMA1980/jero-arch-vision) — Multimodal Vision Transformer recipes (CLIP, SigLIP) and VLM soft-prompt `mmproj` bridge.
- [**`jero-arch-whisper`**](https://github.com/LMA1980/jero-arch-whisper) — Encoder-decoder speech recognition recipe (Whisper ASR) with cross-attention KV cache.
- [**`jero-arch-machine`**](https://github.com/LMA1980/jero-arch-machine) — Non-tokenized machine-model recipes (TTM, FT-Transformer, TabPFN-v2, DecisionTransformer) and `MmprojLatentBridge`.

### Documentation Portal

Complete architectural, developer, and operator documentation for the Jero / Model-Runner ecosystem is published in the portal:

- [**Model Runner Documentation Portal**](model-runner/) — Comprehensive portal landing page.
- [**SpacemiT K3 AI Runtime Benchmark Report (`mu-bench` / `bench.lma1980.duckdns.org`)**](model-runner/benchmarks.md) — Updated `mu-bench` report summarizing the `2026-12` 10-profile matrix (`85` models, `808` evaluated cells, `18` live M12 review artifacts), `2026-12a` M11 Jero Engine pass (`76 / 79` supported, `100%` of staged checkpoints), and M12 multimodal/CAD-DFM certification, linking directly to the live interactive portal at [`https://bench.lma1980.duckdns.org`](https://bench.lma1980.duckdns.org).
- **End-User Guides**: [Quickstart Guide](model-runner/quickstart.md) | [Full Reference Manual](model-runner/manual.md)
- **Operator Runbooks**: [Deployment & Maintenance Guide](model-runner/deployment.md) | [Troubleshooting Guide](model-runner/troubleshooting.md) | [Hardware Tuning Guide](model-runner/tuning.md)
- **Architecture & API**: [Crate Reference Guides](model-runner/docs/crates/) | [Rustdoc API Reference](model-runner/api/)

______________________________________________________________________

## Jero-Mu Platform Architecture & Milestone 2 Guides

Comprehensive architectural specifications, security models, and developer guides for the Milestone 2 (*Declarative Configuration, Isolation & Continuous Delivery*) platform:

- [**Jero-Mu Milestone 2 Documentation Portal**](content/docs/index.md) — Central portal landing page and architectural index.
- [**Declarative `mu-ci` (`.muci/mu-ci.yml` / `ActionRunner.yml`) Syntax Reference**](content/docs/actionrunner-syntax.md) — Complete 3-tier pipeline schema (`tasks`, `stages`, `on_action`), compile-time `ToolAdapter` registry (`mu-ci-tools`), distributed `sccache` compiler caching policy reference, DAG cycle detection, and 3-phase configuration migration.
- [**Operator & Workflow Guide: Distributed `sccache` Compilation Caching**](content/docs/sccache-guide.md) — End-to-end operator guide covering how `sccache` influences build timings (cold vs. warm runs), `CARGO_INCREMENTAL=0` trade-offs, cross-node toolchain/architecture cache sharing, `x86_64` and `riscv64` installation, Local Disk vs. S3/Garage/MinIO backend setup, and verification walkthroughs.
- [**`mu-ci-isolation` (`MuIsolation`) Dual-Backend Sandbox Model**](content/docs/isolation-model.md) — 3-layer monotonic privilege attenuation ($\\text{Ceiling} \\cap \\text{Desired} \\cap \\text{Task}$), fail-closed `SecurityGrantDenied`, Landlock/cgroupv2/seccomp `KernelSandbox`, and KVM microVM `HypervisorSandbox`.
- [**`mu-registry` (`MuRegist`) Cargo Sparse Registry Guide**](content/docs/muregist-guide.md) — Cargo Sparse HTTP Index protocol, SHA-256 CAS, DuckDB metadata catalog, and canary release promotion API with `step-ca` mTLS authentication.
- [**`mu-cd` (`MuConDe`) Continuous Delivery A/B Deployment Guide**](content/docs/muconde-guide.md) — Declarative `.mucd/MuConDe.yml` / `.muconde/MuConDe.yml` contracts, idle cluster lease negotiation, Btrfs `@a`/`@b` subvolume snapshots, atomic symlink swaps, post-swap health watchdog, and sub-second rollback.

______________________________________________________________________

## Mu-Observable Distributed Observability & Antigravity MCP

Distributed OpenTelemetry collection, 3-tier DuckDB/Parquet telemetry lake, hardware-stratified regression analytics, and native Antigravity AI Model Context Protocol (MCP) server ([`mu-observable`](https://github.com/LMA1980/mu-observable)):

- [**`mu-observable-hub`**](https://github.com/LMA1980/mu-observable-hub) ([Crate Architecture Guide](model-runner/docs/crates/muobserve.md)) — Centralized ingestion server with zero-trust `step-ca` mTLS SAN identity binding, `MuAuthFolioVerifier` policy gating, line-indexed `otel_logs` with DuckDB inverted token index (`log_inverted_index`), 3-tier storage architecture (7-day `hot.duckdb` + periodic in-process Hive-partitioned cold Zstd Parquet compaction + FIFO eviction + unified `v_*` views), M12 UX/QoE, DFM, and provenance analytical views, hardware-stratified regression engine isolating X100 ($VLEN=256$) from A100 ($VLEN=1024$), rolling 30-day test flakiness scoring, and Antigravity MCP server with **12** analytical tools.
- [**`mu-observable-collector`**](https://github.com/LMA1980/mu-observable-collector) ([Architecture Guide](model-runner/docs/crates/muobserve-collector.md)) — Sandboxed edge telemetry collector daemon supporting loopback OTLP HTTP (`/v1/traces`, `/v1/metrics`, `/v1/logs`) and native `MUOB` Arrow IPC streams, streaming zero-ReDoS secret redaction, bounded 256 MiB ring-buffer WAL with 3-tier priority eviction, and `mu-ci-isolation` `KernelSandbox` confinement.
- [**`mu-observable-sentinel`**](https://github.com/LMA1980/mu-observable-sentinel) — Edge SLO monitoring and anomaly detection sentinel tracking canary health, host metrics, and threshold alerts across cluster nodes.
- [**`mu-observable-ipc`**](https://github.com/LMA1980/mu-observable-ipc) ([Wire & Schema Reference](model-runner/docs/crates/muobserve-ipc.md)) — Zero-copy 24-byte `IpcHeader` wire framing (`*b"MUOB"`), Apache Arrow columnar schemas for logs, spans, metrics, test runs, and benchmarks, W3C `traceparent` context propagation, and Apache Fory RPC control envelopes.
