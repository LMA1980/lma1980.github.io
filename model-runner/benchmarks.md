# SpacemiT K3 AI Runtime Benchmark Report (`mu-bench`)

Live, machine-readable benchmark results and regression dashboards for the **SpacemiT Key Stone K3 (`riscv64`, `worker-riscv64`)** platform are published continuously by [**`mu-bench`**](https://github.com/LMA1980/mu-bench) at:

> **Live Interactive Benchmark Portal**: **[https://bench.lma1980.duckdns.org](https://bench.lma1980.duckdns.org)**
>
> Machine-readable batch index: [`/data/batches/index.json`](https://bench.lma1980.duckdns.org/data/batches/index.json)

This report replaces the previous static November 2026 5-way Markdown snapshot (`2026-11`, `57` models × `5` runtime profiles). Ongoing monthly and milestone campaigns publish directly to the interactive WebAssembly dashboard, recording exact upstream commit SHAs, companion lockfiles, compiler flags, stage-split latencies, multimodal artifacts, and `N = 3` greedy determinism checks.

______________________________________________________________________

## 1. Live Dashboard Views (`bench.lma1980.duckdns.org`)

| Dashboard View                                                                                | Purpose                                                                                                                                                                                     |
| :-------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [**Stages (`?tab=stages`)**](https://bench.lma1980.duckdns.org/?tab=stages)                   | Stage-split (`Load · Prefill · Compute · Decode`) latency, peak RSS, effective memory bandwidth, and token throughput explorer across batches and clusters.                                 |
| [**Capabilities (`?tab=capabilities`)**](https://bench.lma1980.duckdns.org/?tab=capabilities) | `Modality × Runtime/Profile` matrix across `13` `ModelModality` families and `11` enabled runtimes, plus inline sandboxed `Review Outputs` media, SVG, and 3D artifact previews.            |
| [**Progress (`?tab=progress`)**](https://bench.lma1980.duckdns.org/?tab=progress)             | Live cell-level execution matrix (`models × runtime/profiles`) with status filtering (`pending`, `processing`, `finished`).                                                                 |
| [**Accuracy (`?tab=accuracy`)**](https://bench.lma1980.duckdns.org/?tab=accuracy)             | 5-pillar open-source answer accuracy (`MMLU-Pro`, `GSM8K`, `HumanEval`, `IFEval`, `TruthfulQA`), quantitative multimodal evaluation, and `N = 3` greedy `T = 0.0` determinism verification. |
| [**History (`?tab=history`)**](https://bench.lma1980.duckdns.org/?tab=history)                | Batch-over-batch regression and capability transition tracking across `2026-11`, `2026-12`, and `2026-12a`.                                                                                 |
| [**Reproduce (`?tab=reproduce`)**](https://bench.lma1980.duckdns.org/?tab=reproduce)          | Exact upstream repository URLs, commit SHAs, companion lockfiles, compiler/runtime flags, and sanitized reproduction scripts.                                                               |
| [**Raw Data (`?tab=raw`)**](https://bench.lma1980.duckdns.org/?tab=raw)                       | Direct downloads for [`index.json`](https://bench.lma1980.duckdns.org/data/batches/index.json), per-batch `manifest.json`, `results.json`, and `results.csv`.                               |

______________________________________________________________________

## 2. Hardware Isolation & Stage-Split Methodology

All published batches execute sequentially (single model, single runtime, quiescent host) on a dedicated **SpacemiT Key Stone K3 (`riscv64`, `Linux 6.18.3-generic`)** reference node (`worker-riscv64`) with **32 GiB LPDDR5** and a bounded **28 GiB (`29,360,128 KB`)** `RLIMIT_MEMLOCK` ceiling preserving ~3.3 GiB strictly for Linux kernel and OS services:

- **Cluster 0 (`X100`, cores `0–7`, mask `0x00FF`)**: Out-of-Order general-purpose cores (`2.15 GHz`, `VLEN = 256` / `vlenb = 32`). Supports the RISC-V Hypervisor (`H`) extension (`/dev/kvm`); does not support `XSMTVDotII` matrix instructions.
- **Cluster 1 (`A100`, cores `8–15`, mask `0xFF00`)**: In-Order AI/Matrix cores (`1.80 GHz`, `VLEN = 1024` / `vlenb = 128`). Supports `XSMTVDotII` (`smt.vpack.vv` / `smt.vmadot`, `8×16` `i8` × `8×16` `i8` → `8×8` `i32`). On SpacemiT-patched kernels where `/proc/set_ai_thread` is present, worker threads register `SYS_gettid` before calling `sched_setaffinity`.

Each runtime runs through a repeatable lifecycle (`fetch`, `build`, `install`, `configure`, `execute`, `measure`) separating build/install wall-clock timing from inference timing across **`79` catalog models** spanning **Waves 1–8** and **`32` distinct architectures** (`76` `causal_lm`, `1` `encoder`, `2` `numerical_tensor`). Every cell measures:

- **Load**: checkpoint load duration, weight footprint (`MiB`), and peak resident RSS (`MiB`).
- **Prefill**: TTFT (`ms`) and prompt processing throughput (`tok/s`).
- **Compute**: per-token forward-pass latency, effective memory bandwidth (`GB/s`), and estimated `GOPS`.
- **Decode**: TPOT (`ms`) and autoregressive generation throughput (`tok/s`).
- **Verification**: 5-pillar open-source accuracy (`config/eval_suite.jsonl`), multimodal fidelity (`config/modality_eval_suite.jsonl`), and `N = 3` greedy `T = 0.0` determinism.

______________________________________________________________________

## 3. Published December 2026 Campaign Summary

Direct machine-readable archives on `bench.lma1980.duckdns.org`:

- **`2026-12`** (*latest — 10-Profile Multi-Runtime Matrix + M12 Review Outputs*): [`manifest.json`](https://bench.lma1980.duckdns.org/data/batches/2026-12/manifest.json) | [`results.json`](https://bench.lma1980.duckdns.org/data/batches/2026-12/results.json) | [`results.csv`](https://bench.lma1980.duckdns.org/data/batches/2026-12/results.csv)
- **`2026-12a`** (*M11 Jero Engine Architecture & Zero-Copy Paging Pass*): [`manifest.json`](https://bench.lma1980.duckdns.org/data/batches/2026-12a/manifest.json) | [`results.json`](https://bench.lma1980.duckdns.org/data/batches/2026-12a/results.json) | [`results.csv`](https://bench.lma1980.duckdns.org/data/batches/2026-12a/results.csv)
- **`2026-11`** (*archived 57-model 5-way baseline*): [`manifest.json`](https://bench.lma1980.duckdns.org/data/batches/2026-11/manifest.json) | [`results.json`](https://bench.lma1980.duckdns.org/data/batches/2026-11/results.json) | [`results.csv`](https://bench.lma1980.duckdns.org/data/batches/2026-11/results.csv)

### 3.1 Batch `2026-12` — 10-Profile Multi-Runtime Matrix (`latest_batch_id`, updated `2026-12-22 04:38 UTC`)

`85` models (`79` catalog + `6` native-recipe M12 media pipelines) × `10` runtime profiles = **`808`** evaluated cells (**`437` supported pairs**, batch mean accuracy **`30.0%`**, `323` cells with `verification.items` / `2,044` non-empty outputs, and **`18` live review artifacts** across all 6 generative media kinds served with sandboxed SVG CSP and byte-range streaming via `bench.lma1980.duckdns.org`). *(Original `2026-12-21 02:26 UTC` causal/baseline sweep: `79` models × `10` profiles = `790 / 790` cells, `419` supported pairs, `29.46%` mean accuracy.)*

| Runtime (`profile_id`)                      | Commit / Pkg | Supported | Prefill Mean / Med / Max (`tok/s`) | Decode Mean / Med / Max (`tok/s`) | Peak RSS (`MiB`) | Mean 5-Pillar Acc | `T=0` Det (`N=3`) |
| :------------------------------------------ | :----------- | :-------: | :--------------------------------: | :-------------------------------: | :--------------: | :---------------: | :---------------: |
| `ollama-upstream` (`x100-rvv`)              | `5823000c`   | `68 / 79` |    `105.31 / 32.71 / 1,223.14`     |       `4.54 / 2.22 / 21.70`       |    `25,430.9`    | `45.0%` (`n=68`)  |     `61 / 68`     |
| `llama-cpp-upstream` (`x100-rvv`)           | `7258196b`   | `65 / 79` |      `22.14 / 14.43 / 161.05`      |       `6.09 / 3.56 / 30.40`       |    `30,652.3`    | `22.2%` (`n=65`)  |     `28 / 65`     |
| `llama-cpp-spacemit` (`hmp-ime2`)           | `ed76dac3`   | `57 / 79` |      `21.65 / 15.57 / 104.96`      |       `6.03 / 3.80 / 26.46`       |    `30,688.8`    | `25.4%` (`n=57`)  |     `28 / 57`     |
| `bitnet-cpp` (`x100-rvv`)                   | `0b341e58`   | `52 / 79` |      `24.24 / 15.44 / 158.47`      |       `6.83 / 4.18 / 30.25`       |    `30,602.5`    |  `0.0%` (`n=52`)  |     `0 / 52`      |
| `ollama-spacemit` (`hmp-ime2`)              | `pkg-0.0.13` | `42 / 79` |    `184.47 / 56.98 / 1,560.36`     |       `6.40 / 4.21 / 24.36`       |    `25,382.2`    | `36.0%` (`n=42`)  |     `30 / 42`     |
| `jero-engine` (`x100-rvv`, pre-M11)         | `25cbde65`   | `42 / 79` |       `6.73 / 3.86 / 37.13`        |       `3.08 / 2.01 / 14.56`       |    `19,733.8`    | `43.2%` (`n=34`)  |   **`42 / 42`**   |
| `jero-engine` (`both-phase-split`, pre-M11) | `25cbde65`   | `39 / 79` |       `4.30 / 2.19 / 21.04`        |       `3.25 / 2.20 / 14.44`       |    `19,004.0`    | `39.7%` (`n=31`)  |   **`39 / 39`**   |
| `jero-engine` (`a100-ime`, pre-M11)         | `25cbde65`   | `33 / 79` |       `4.94 / 2.34 / 21.09`        |       `1.16 / 0.75 / 4.31`        |    `19,002.2`    | `37.2%` (`n=18`)  |   **`33 / 33`**   |
| `candle` (`x100-rust`)                      | `27c71477`   | `19 / 79` |       `4.50 / 2.34 / 17.55`        |       `2.44 / 1.46 / 6.82`        |    `11,738.8`    |     — (`n=0`)     |   **`19 / 19`**   |
| `ik-llama-cpp` (`x100-rvv`)                 | `578feec6`   | `2 / 79`  |      `18.09 / 20.98 / 20.98`       |       `6.49 / 8.53 / 8.53`        |    `1,042.9`     |  `20.0%` (`n=2`)  |    **`2 / 2`**    |

*Note*: `ik-llama-cpp` recorded `64` `build_failed` cells under the RVA23 non-IQK fallback path on `riscv64`.

### 3.2 Batch `2026-12a` — M11 Jero Engine Architecture & Zero-Copy Paging Pass (`2026-12-22 03:39 UTC`)

Evaluating `LMA1980/jero-engine` `main` @ `261014b0` with zero-copy shared `mmap` paging (`--no-mlock`) across all `79` catalog models × `3` cluster profiles = **`237 / 237`** cells completed (**`228 / 237` = `96.2%` supported**; `100%` of all `76` staged checkpoints, `0` `unsupported_arch`, `0` `runtime_error`, `0` `memlock_exceeded`; `3` optional unstaged checkpoints skipped).

| `jero-engine` Profile (`261014b0`)             | Mask / Threads   |   Supported   | Prefill Mean / Med / Max (`tok/s`) | Decode Mean / Med / Max (`tok/s`) | Peak RSS (`MiB`) | Mean 5-Pillar Acc | `T=0` Det (`N=3`) |
| :--------------------------------------------- | :--------------- | :-----------: | :--------------------------------: | :-------------------------------: | :--------------: | :---------------: | :---------------: |
| `x100-rvv` (`X100` RVV 1.0, `--no-mlock`)      | `0x00FF` / `8T`  | **`76 / 79`** |       `5.22 / 3.08 / 25.61`        |       `2.49 / 1.45 / 13.70`       |    `28,750.9`    | `35.5%` (`n=13`)  |   **`75 / 75`**   |
| `a100-ime` (`A100` `XSMTVDotII`, `--no-mlock`) | `0xFF00` / `8T`  | **`76 / 79`** |     **`7.87 / 3.41 / 57.04`**      |       `1.12 / 0.51 / 6.48`        |    `28,751.5`    |  `14.4%` (`n=8`)  |   **`75 / 75`**   |
| `both-phase-split` (`A100` pp / `X100` tg)     | `0xFFFF` / `16T` | **`76 / 79`** |     **`7.85 / 3.42 / 56.66`**      |     **`2.71 / 1.55 / 13.91`**     |    `28,751.6`    | `31.8%` (`n=14`)  |   **`75 / 75`**   |

*Note*: `75 / 75` counts all evaluated causal models; the 76th supported model (`ibm-granite-ttm-r2`) is a non-causal `numerical_tensor` recipe. Cross-cluster phase splitting (`both-phase-split`) preserves `A100` IME prefill throughput (`7.85` vs `7.87 tok/s`) while lifting mean decode throughput `2.42×` over `A100`-only execution (`2.71` vs `1.12 tok/s`).

### 3.3 Key Technical Takeaways

- **Oversized MoE Streaming Beyond 32 GiB RAM**: Zero-copy shared `mmap` paging (`--no-mlock`) enables `jero-engine` in `2026-12a` to execute **`llama4:scout-109b`** (`0.53 / 0.45 tok/s`) and **`qwen4:35b-a3b-q4_K_M`** (`36 GB`, `2.80 / 1.52 tok/s`) on 32 GiB LPDDR5 where all `10` full-`mlock` profiles in `2026-12` hit `memlock_exceeded`, alongside exclusive support (`0 / 6` peer runtimes in `2026-12`) for `ibm-granite-ttm-r2` (`tinytimemixer`), `dory1.0-4b` (`dory`), and `mistral-small3.2:24b-instruct-2506-q4_K_M` (`mistral3`).
- **M11 Decode Parity & `XSMTVDotII` Matrix Speedups**: On native K3 silicon (`N = 3`, `T = 0.0`), M11 `jero-engine` `X100` exceeds `llama.cpp` decode throughput on `Qwen3.5-0.8B-Q8_0` (`10.35` vs `7.01` / `5.08 tok/s` at `n_ctx = 128`; `7.51 tok/s` at `n_ctx = 2048` in `2026-12a`), `NVIDIA-Nemotron-3.5-Bolt-E4B-Q8_0` (`2.05` vs `1.44` / `1.59 tok/s`), `NVIDIA-Nemotron-3.5-Lightning-30B-A3B-Q4_0` (`2.55` vs `2.43` / `2.49 tok/s`), `nimble:latest` (`1.23` vs `0.91` / `1.18 tok/s`), and `qwen4-35b-a3b-ggml-q2_k` (`1.50` vs `1.34 tok/s`). On `A100`, `bitnet-2b4t-tq2_0` issues `146,534,400` `smt.vmadot` instructions (`4.57×` `A100` decode speedup to `4.34 tok/s`) with exact cross-cluster greedy digest agreement.
- **Direct `SafeTensors BF16` Container Overhead**: On `Qwen2.5-0.5B-Instruct`, `SafeTensors` header parsing finishes in **`1.10 ms`** vs `31.6–32.4 ms` for `GGUF` (**`28.8×` faster**), and direct `BF16` shift-widening delivers a **`4.44×`** (`X100`) / **`4.26×`** (`A100`) prefill speedup over unquantized `F16` GGUF.

______________________________________________________________________

## 4. M12 Multimodal, Spatial, Generative Media, CAD/DFM & Specialized Verticals

`mu-bench` tracks `13` `ModelModality` families (`causal_lm`, `encoder`, `token_classification`, `numerical_tensor`, `graph_scientific`, `audio_understanding`, `text_to_speech`, `text_to_audio`, `text_to_graphic_raster`, `text_to_graphic_vector`, `text_to_video`, `geometry_3d`, `spatial_vision`) across `11` enabled runtimes (adding `whisper-cpp`, `stable-diffusion-cpp`, and `sherpa-onnx` gated via `supported_modalities`). Bounded review artifacts (`<= 8 MiB` per file, fail-closed SVG XSS sanitizer) are published to replicated object storage and served at `bench.lma1980.duckdns.org` with portal CSP (`media-src 'self' data: blob:; frame-src 'self';`), sandboxed `/*.svg` headers (`sandbox; default-src 'none'; img-src 'self' data:; style-src 'unsafe-inline';`, `Referrer-Policy: no-referrer`), and HTTP byte-range streaming (`206 Partial Content`) for inline previews in the [`Capabilities`](https://bench.lma1980.duckdns.org/?tab=capabilities) drawer.

On-target SpacemiT K3 certification (`N = 3`, `X100` `0x003F` / `6T` / `vlenb = 32` vs `A100` `0xFF00` / `8T` / `vlenb = 128`, `jero-engine` @ `470a0bc`, `jero-kernels-rvv` @ `efed4af`, `rlimit_memlock_kb = 29,360,128`) verified:

- **`6 / 6` generative media parity pipelines** (`kokoro`, `stable-audio`, `sana`, `svg`, `wan2.1`, `triposr`) producing bit-identical cross-cluster SHA-256 outputs at **`120.0 dB` SNR/PSNR** (`overall_passed = true`, `6 / 6` `det = true`) with fail-closed rejection of unsafe SVG scripts, non-watertight meshes, and quality regressions. Live `jero-diag --export-media-dir` execution published `18` verified review artifacts (`sample.wav`, `sample.png`, `sample.svg`, `sample_frame0.png`, `sample.glb`) across `3` cluster profiles in batch `2026-12`.
- **Weight-hydrated video & prompt-driven OpenSCAD `2026.x` synthesis**: `Wan21VideoRecipe` and `LtxVideoRecipe` (`jero-engine` @ `470a0bc`, `generate_with_weights` / `prefill_step`) hydrate real SafeTensors/GGUF `3D-DiT` and `3D-VAE` `causal_conv3d` tensors (`F32`/`F16`/`BF16`/`Q8_0`) with deterministic fallback when absent; `OpenScadManifoldRecipe` adds prompt-driven parametric CSG synthesis (`synthesize_from_prompt`) and live `OpenScadCliGate` execution (`--render --backend=Manifold --export-format=binstl --enable lazy-union` `.3mf` + 4 orthographic PNGs + fail-closed log gate), wired into `jero-manager` @ `753fd5a` (`/v1/cad/{synthesize,verify-dfm}`) with fail-closed HTTP `422` directive rejection (`include`, `use`, `import`, `surface`) and real compiled STL topology verification when `openscad >= 2026.x` is available on the host.
- **`27 / 27` extended workloads** (`0` `SIGILL`, `det = true` across `N = 3`) spanning TTS/TTA/diffusion/SVG/video/3D, BIO token NLP, CSR GNN, ESM-2 protein encoding, lossless MTP speculative decoding, Anime4K/RIFE/Audio-QoE/OmniParser/FIM-NextEdit, OpenSCAD/STEP CAD-DFM geometry checks, and V1–V8 vertical solvers (`SmolVLA`, `Audio2Blendshape`, `Bayer14`/`NILUT`, `WAM` provenance, clinical Hounsfield/ECG, `SocraticTutor`/`FSRS`, `PointPillars`, and CVRP/job-shop/FEA solvers).

______________________________________________________________________

## 5. Querying & Reproducing Results

```bash
# 1. Fetch the live batch index from bench.lma1980.duckdns.org:
curl -sSL https://bench.lma1980.duckdns.org/data/batches/index.json

# 2. Verify bounded 28 GiB RLIMIT_MEMLOCK on worker-riscv64:
ulimit -l  # Expected: 29360128 (KiB)

# 3. Run standalone real-GGUF stage-split verification via jero-diag:
jero-diag --model <checkpoint.gguf> --cluster x100 --cores 0x00FF --threads 8 \
  --n-ctx 2048 --max-tokens 64 --repeat 3 --no-mlock --json

# 4. Run cross-cluster phase-split execution (A100 prefill / X100 decode):
jero-diag --model <checkpoint.gguf> --phase-policy a100-prefill-x100-decode \
  --cores 0xFFFF --threads 16 --ime on --coord rayon --no-mlock --repeat 3 --json

# 5. Query catalogued benchmark regressions in MuObserve:
muobserve-cli benchmark-gate --repo LMA1980/jero-engine --candidate-commit HEAD --baseline-branch main
```

## Related Documentation

- [**Live Interactive Benchmark Portal (`bench.lma1980.duckdns.org`)**](https://bench.lma1980.duckdns.org)
- [**`LMA1980/mu-bench` Source & Schema Repository**](https://github.com/LMA1980/mu-bench)
- [**Model-Runner Portal Home**](index.md) | [**Quickstart Guide**](quickstart.md) | [**Hardware Tuning Guide**](tuning.md)
- [**MuObserve Distributed Observability & Regression Engine**](docs/crates/muobserve.md)
