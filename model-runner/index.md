# Model-Runner Documentation Portal

Welcome to the documentation portal for **Model-Runner**, a high-performance, distributed AI inference runtime and control plane engineered specifically for the **SpacemiT Key Stone K3 SoC** (16 heterogeneous 64-bit RISC-V cores across general-purpose and vector/matrix clusters, 32 GB unified memory).

Model-Runner delivers cycle-exclusive execution, systemd cgroup isolation, zero-flash-wear shared memory context caching, and hardware-accelerated RVV 1.0 / A100 IME compute kernels with native OpenAI and Anthropic Claude API compatibility.

______________________________________________________________________

## 📚 Portal Navigation

### 1. End-User Guides

Actionable walkthroughs for model ingestion, standalone benchmarking, and connecting AI clients and coding agents.

- [**Quickstart Guide**](quickstart.md) — 5-minute onboarding walkthrough: ingesting GGUF and `SafeTensors` models from Hugging Face or Ollama, evaluating inference locally with `jero-diag` (`--no-mlock` supported for oversized MoE streaming), starting system services, and connecting Python SDKs, cURL, and AI coding agents (Cline, Cursor, Roo-Code).
- [**SpacemiT K3 AI Runtime Benchmark Report (`mu-bench`)**](benchmarks.md) — Updated `mu-bench` report covering the `2026-12` 10-profile matrix, `2026-12a` M11 Jero Engine pass (`76 / 79` supported), and M12 multimodal certification, linking directly to the live interactive portal at [`https://bench.lma1980.duckdns.org`](https://bench.lma1980.duckdns.org).
- [**Full Reference Manual**](manual.md) — Comprehensive technical reference: `jero-manager-gc` (`k3-store` compatibility alias) CLI commands, TOML configuration schema, OpenAI `/v1/chat/completions`, Anthropic Claude `/v1/messages`, and M12 multimodal/QoE/CAD-DFM/vertical API specifications.

### 2. Operator Runbooks

Technical documentation for systems engineers and platform administrators managing production RISC-V deployments.

- [**Deployment & Maintenance Guide**](deployment.md) — Production architecture: systemd service isolation (`jero-runner.slice`, `jero-kv-cache.service`, `jero-runner.service`, `jero-manager.service`, `jero-engine.service`, `jero-manager-gc.{service,timer}`, `jero-manager-ext@.service`), Linux cgroup v2 top-down delegation, conditional `/proc/set_ai_thread` registration, bounded 28 GiB `RLIMIT_MEMLOCK` ceiling, DuckDB catalog schema, and scheduled dual-gate garbage collection.
- [**Troubleshooting Guide**](troubleshooting.md) — Diagnostic procedures and incident runbooks for `K3Error` variants (`InsufficientLockableMemory`, `CapabilityMismatch`, `ContextLengthExceeded`, `QueueSaturated`), stale derived weight recovery, lock inspection with `k3-store who-uses`, and watchdog preemption.
- [**Hardware Tuning & Sizing Guide**](tuning.md) — Hardware-specific microarchitectural tuning for SpacemiT K3: Cluster 0 (`X100`, cores 0–7) vs Cluster 1 (`A100`, cores 8–15), core partition masks, KV cache arena sizing tables, admission queue depth, and dynamic idle core spillover.

### 3. Architecture & Developer Reference

In-depth crate architecture guides and machine-generated Rustdoc API documentation.

- [**Crate Reference Guides**](docs/crates/index.md) — Architecture and subsystem guide covering all 11 library crates and 3 binary executables across Model-Runner and ActionRunner CI.
- [**Unified Rustdoc API Reference**](api/index.html) — Machine-generated Rust API browser covering all 14 crate entries with full type signatures, traits, and search index.

______________________________________________________________________

## ⚡ Architecture at a Glance

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                       SpacemiT Key Stone K3 (16 Cores)                       │
├──────────────────────────────────────┬───────────────────────────────────────┤
│ Cluster 0: X100 General-Purpose Pool │  Cluster 1: A100 AI / Matrix Engine   │
│ Cores: 0 – 7 (Mask: 0x00FF)          │  Cores: 8 – 15 (Mask: 0xFF00)         │
│ 2.15 GHz Out-of-Order, VLEN = 256    │  1.80 GHz In-Order, VLEN = 1024       │
│                                      │                                       │
│ • Cores 6–7 (0x00C0): Active Control │ • Cores 8–15 (0xFF00): Matrix Compute │
│   (HTTP/SSE server, tokenization)    │ • XSMTVDotII (8×16 i8 → 8×8 i32)      │
│ • Core 5 (0x0020): Watchdog Monitor  │ • 8× 384 KiB Coupled TCM (3.0 MiB)    │
│ • Cores 0–5 (0x003F): General Compute│ • /proc/set_ai_thread registration    │
└──────────────────────────────────────┴───────────────────────────────────────┘
```

### Core Architectural Invariants:

1. **Zero Context Leakage**: Memory holder daemon (`jero-kv-cache`; legacy alias `k3-kv`) pre-faults and pins shared memory arenas (`memfd_create` + `mlock`). When compute workers restart or fail, context memory survives intact.
1. **Bounded Locked Memory**: `RLIMIT_MEMLOCK` is configured to a strict 28 GiB ceiling (`29360128K` / `29360128 KB`) on 32 GiB hardware, preserving ~3.3 GiB strictly for the headless Linux kernel and OS services.
1. **Zero-SQLite Invariant**: All metadata, token budgets, model manifests, tuning profiles, and session states are managed using DuckDB (`duckdb`).
1. **Safe Dual-Gate Garbage Collection**: Physical weight reclamation (`jero-manager-gc gc` / `k3-store gc`) is protected by Gate 1 (`flock`) and Gate 2 (`/proc/*/maps`), preventing unlinking of active weight files even when the control daemon is offline.
1. **Non-Blocking Control Plane**: Fast HTTP parsing, Jinja chat template application, prompt tokenization, and admission queue queries execute on dedicated control threads without ever blocking on long-running forward passes.

______________________________________________________________________

## 🔗 Related Repositories

- [**LMA1980/jero-runner**](https://github.com/LMA1980/jero-runner) *(private)* — Top-level repository and workspace orchestration.
- [**jero-core**](https://github.com/LMA1980/jero-core) | [**jero-kv-cache**](https://github.com/LMA1980/jero-kv-cache) | [**jero-engine**](https://github.com/LMA1980/jero-engine) | [**jero-manager**](https://github.com/LMA1980/jero-manager) | [**jero-kernels-rvv**](https://github.com/LMA1980/jero-kernels-rvv) | [**jero-tokenizer**](https://github.com/LMA1980/jero-tokenizer)
- **Architecture Recipes (13)**: [**synthetic**](https://github.com/LMA1980/jero-arch-synthetic) | [**llama**](https://github.com/LMA1980/jero-arch-llama) | [**mistral**](https://github.com/LMA1980/jero-arch-mistral) | [**phi3**](https://github.com/LMA1980/jero-arch-phi3) | [**bitnet**](https://github.com/LMA1980/jero-arch-bitnet) | [**dory**](https://github.com/LMA1980/jero-arch-dory) | [**gemma**](https://github.com/LMA1980/jero-arch-gemma) | [**qwen**](https://github.com/LMA1980/jero-arch-qwen) | [**ssm**](https://github.com/LMA1980/jero-arch-ssm) | [**encoder**](https://github.com/LMA1980/jero-arch-encoder) | [**vision**](https://github.com/LMA1980/jero-arch-vision) | [**whisper**](https://github.com/LMA1980/jero-arch-whisper) | [**machine**](https://github.com/LMA1980/jero-arch-machine)
- **Platform & Benchmarking**: [**mu-bench**](https://github.com/LMA1980/mu-bench) ([live](https://bench.lma1980.duckdns.org)) | [**mu-console**](https://github.com/LMA1980/mu-console) | [**mu-ci**](https://github.com/LMA1980/mu-ci) | [**mu-cd**](https://github.com/LMA1980/mu-cd) | [**mu-observable**](https://github.com/LMA1980/mu-observable) | [**mu-registry**](https://github.com/LMA1980/mu-registry) | [**mu-auth**](https://github.com/LMA1980/mu-auth)
