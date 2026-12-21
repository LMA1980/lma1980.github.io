# Model-Runner Operator Deployment & Maintenance Guide

This guide describes production deployment, resource isolation, systemd orchestration, storage maintenance, and safe garbage collection for the Model-Runner platform on SpacemiT Key Stone K3 hardware (16 heterogeneous RISC-V cores, 32 GB unified memory).

______________________________________________________________________

## 1. Systemd Architecture & Service Units

Model-Runner decouples memory holding from control-plane orchestration and compute worker execution across dedicated systemd service units contained within `jero-runner.slice` (Phase 1 dual-stack fallback alias: `k3.slice`):

```
/sys/fs/cgroup/jero-runner.slice/
├── control/                     # jero-manager.service (cores 6–7)
│   ├── cpuset.cpus = "6-7"
│   └── cgroup.procs = [pid_manager]
├── kv/                          # jero-kv-cache.service (isolated arena holder)
│   └── cgroup.procs = [pid_kv]
└── engines/                     # Delegated compute worker leaves (jero-engine.service / jero-runner.service)
    ├── qwen2.5-7b/              # k3-worker (cores 8–15 on A100)
    │   ├── cpuset.cpus = "8-15"
    │   └── cgroup.procs = [pid_worker_1]
    └── synthetic-demo/          # k3-worker (cores 0–5 on X100)
        ├── cpuset.cpus = "0-5"
        └── cgroup.procs = [pid_worker_2]
```

> **Canonical Service Units (`<repo>.service`)**: Across the Phase 1 → Phase 2 systemd alignment, the runtime splits cleanly into `jero-runner.service` (top-level runtime), `jero-manager.service` (control plane & catalog), `jero-kv-cache.service` (KV arena holder), `jero-engine.service` (compute worker), `jero-manager-gc.{service,timer}` (scheduled storage GC), and `jero-manager-ext@.service` (templated external source/adapter instances). Phase 1 dual-stack hosts may temporarily retain `k3.slice`, `k3-kv.service`, `model-runner.service`, and `k3-store-gc.{service,timer}` aliases during cutover.

### 1.1 Slice Definition (`/etc/systemd/system/jero-runner.slice`)

```ini
[Unit]
Description=Jero-Runner Unified Isolation Slice
Documentation=https://lma1980.github.io/model-runner/
Before=slices.target

[Slice]
CPUAccounting=yes
MemoryAccounting=yes
IOAccounting=yes
TasksAccounting=yes
Delegate=cpu cpuset io memory pids
```

### 1.2 Policy-Free KV Memory Holder (`/etc/systemd/system/jero-kv-cache.service`)

The KV holder service allocates and pre-faults shared-memory arenas via `memfd_create` and `mlock`. It contains zero scheduling policy and does not terminate when workers or managers restart.

```ini
[Unit]
Description=Jero KV Context Memory Holder Daemon
Documentation=https://lma1980.github.io/model-runner/
After=network.target jero-runner.slice
PartOf=jero-runner.slice

[Service]
Type=simple
Slice=jero-runner.slice
User=jero-runner
Group=jero-runner
RuntimeDirectory=jero-runner
RuntimeDirectoryMode=0755
# Legacy alias: /usr/local/bin/k3-kv
ExecStart=/usr/local/bin/jero-kv-cache --socket /run/jero-runner/kv.sock
Restart=always
RestartSec=2

# Hard memory bounds: 28 GiB ceiling (K suffix required in systemd), preserving ~3.3 GiB OS headroom
LimitMEMLOCK=29360128K
MemoryMax=28G

# Sandboxing
ProtectSystem=strict
ProtectHome=read-only
ReadWritePaths=/run/jero-runner
PrivateTmp=yes
CapabilityBoundingSet=CAP_IPC_LOCK

[Install]
WantedBy=multi-user.target
```

### 1.3 Compute Worker & Control Plane Daemons (`/etc/systemd/system/jero-runner.service`, `jero-manager.service`, `jero-engine.service`)

The runtime service (`jero-runner.service`, paired with `jero-manager.service` and `jero-engine.service`) executes neural network forward passes with pinned core affinity and attaches to `jero-kv-cache.service` shared-memory arenas over Unix Domain Sockets:

```ini
# /etc/systemd/system/jero-runner.service
[Unit]
Description=Jero-Runner Compute Worker Daemon
Documentation=https://lma1980.github.io/model-runner/
Requires=jero-kv-cache.service
After=jero-kv-cache.service jero-runner.slice
PartOf=jero-runner.slice

[Service]
Type=simple
Slice=jero-runner.slice
User=jero-runner
Group=jero-runner
RuntimeDirectory=jero-runner
RuntimeDirectoryMode=0755
Environment=K3_STORE_ROOT=/var/lib/jero-manager
Environment=K3_CATALOG_PATH=/var/lib/jero-manager/catalog.duckdb
Environment=JERO_DOMAIN_ENFORCEMENT_MODE=strict
Environment=RUST_LOG=info
# Legacy binary alias: /usr/local/bin/k3-worker
ExecStart=/usr/local/bin/jero-engine --socket /run/jero-runner/worker.sock --listen --model /var/lib/jero-manager/blobs/sha256/b7e9411c52109403a73c1f4e04f981e1136b6f38aa70494cf0785f79a0b98bc9 --cluster x100 --threads 6
Restart=always
RestartSec=2

# Locked memory ceiling & delegation (K suffix required in systemd)
LimitMEMLOCK=29360128K
MemoryMax=28G

# Sandboxing & Storage Access
ProtectSystem=full
ProtectHome=read-only
ReadWritePaths=/run/jero-runner /var/lib/jero-manager /sys/fs/cgroup/jero-runner.slice
PrivateTmp=yes
CapabilityBoundingSet=CAP_SYS_NICE CAP_SYS_RESOURCE CAP_IPC_LOCK

[Install]
WantedBy=multi-user.target
```

### 1.4 Scheduled Storage Garbage Collection (`jero-manager-gc.service` & `.timer`)

```ini
# /etc/systemd/system/jero-manager-gc.service
[Unit]
Description=Jero-Manager Safe Storage Garbage Collection Sweep
Documentation=https://lma1980.github.io/model-runner/
After=local-fs.target

[Service]
Type=oneshot
User=jero-runner
Group=jero-runner
# Legacy binary alias: /usr/local/bin/k3-store
ExecStart=/usr/local/bin/jero-manager-gc gc --store-root /var/lib/jero-manager
ProtectSystem=full
ReadWritePaths=/var/lib/jero-manager
```

```ini
# /etc/systemd/system/jero-manager-gc.timer
[Unit]
Description=Daily Jero-Manager Storage Garbage Collection Timer
Documentation=https://lma1980.github.io/model-runner/

[Timer]
OnCalendar=*-*-* 03:00:00 UTC
Persistent=true

[Install]
WantedBy=timers.target
```

______________________________________________________________________

## 2. Linux Cgroup v2 Isolation & Top-Down Delegation

Model-Runner enforces hardware core isolation using native cgroup v2 domain controllers without container runtimes (runc/Docker):

1. **Top-Down Controller Delegation**: intermediate ancestor directories between `/sys/fs/cgroup/jero-runner.slice` and `.../engines/<model>` strictly write `+cpuset` to `cgroup.subtree_control` in top-down hierarchy order before creating leaf nodes.
1. **Control Leaf Placement**: `k3-manager` (`jero-manager.service`) moves its process ID into `/sys/fs/cgroup/jero-runner.slice/control/cgroup.procs` and restricts `cpuset.cpus` to cores `6-7` (`0x00C0`), guaranteeing uninterrupted control-plane execution during forward-pass saturation.
1. **Engine Leaf Placement**: when spawning a worker process (`jero-engine.service`), `k3-manager` creates `/sys/fs/cgroup/jero-runner.slice/engines/<model_id>`, writes the assigned physical core list to `cpuset.cpus` (e.g. `0-5` for X100, `8-15` for A100), and writes the worker PID to `cgroup.procs`.
1. **Strict Mode vs. Dev Fallback**: With `JERO_DOMAIN_ENFORCEMENT_MODE=strict` (enabled in production `jero-manager.service`), cgroup delegation errors propagate fail-closed and orphaned `engines/<model>` leaves are removed on exit. Unprivileged local development harnesses outside systemd can opt into `sched_setaffinity` fallback.

______________________________________________________________________

## 3. SpacemiT HMP Kernel Invariant: `/proc/set_ai_thread`

On the SpacemiT vendor Linux kernel (`spacemit-hmp`), threads binding to Cluster 1 (`A100`, cores `8–15`, mask `0xFF00`) must switch from `HMP_REGULAR` to `HMP_AI` mode:

- **Invariant**: Any worker process or thread pinning to cores 8–15 **must** write its thread ID (`SYS_gettid`) to `/proc/set_ai_thread` before calling `sched_setaffinity`.
- Attempting to bind regular threads to cores 8–15 without this registration returns `EINVAL`.
- On vanilla Linux kernels where `/proc/set_ai_thread` does not exist, the runtime skips this registration conditionally.

______________________________________________________________________

## 4. Memory Bounds: Bounded `RLIMIT_MEMLOCK` Ceiling

Setting `RLIMIT_MEMLOCK` to `unlimited` on embedded hardware risks catastrophic hard lockups: if 100% of RAM is locked by user space, Linux slab allocators cannot allocate page tables, network buffers, or SSH shells.

### 4.1 Headroom Budget (32 GiB Board)

| Component                      | Allocation                   | Rationale                                                    |
| ------------------------------ | ---------------------------- | ------------------------------------------------------------ |
| **Linux Kernel & OS Headroom** | `3.3 GiB` – `4.0 GiB`        | Kernel slab, TCP buffers, page tables, systemd, DuckDB WAL   |
| **Model Weights & KV Arenas**  | `28.0 GiB` (`29,360,128 KB`) | Bounded locked ceiling (`LimitMEMLOCK=29360128K` in systemd) |

### 4.2 Security Limits Configuration (`/etc/security/limits.d/99-modelrunner.conf`)

```ini
# /etc/security/limits.d/99-modelrunner.conf
# Preserves ~3.3 GiB OS headroom on 32 GiB SpacemiT K3 boards
jero-runner soft   memlock   29360128
jero-runner hard   memlock   29360128
```

Verify the limits under the target service account:

```bash
sudo -u jero-runner bash -c "ulimit -l"
# Expected output: 29360128
```

______________________________________________________________________

## 5. Content-Addressed Model Store Layout

The store root defaults to `/var/lib/jero-manager` (Phase 1 fallback: `/var/lib/k3` or `/var/lib/k3-store`; configurable via `K3_STORE_ROOT` or `--store-root`):

```
/var/lib/jero-manager/
├── catalog.duckdb               # Relational catalog & session metadata
├── catalog.duckdb.wal           # DuckDB write-ahead log
├── blobs/
│   └── sha256/
│       ├── 9f86d081884c7d659a2f... # Immutable model weights (0644)
│       └── a4b1c2d3e4f506172839... # Converted / derived weight layouts
├── manifests/
│   └── sha256/
│       └── 3b7c8d9e0f1a2b3c4d5e...json # Canonical model metadata manifests
├── models/                      # Human-browsable relative symlink tree
│   └── huggingface/
│       └── Qwen/
│           └── Qwen2.5-7B-Instruct/
│               └── latest -> ../../../../manifests/sha256/3b7c8d9e...json
├── staging/                     # Atomic download staging (UUID.part)
└── derived/                     # Hardware-repacked IME tile layouts (8x16 i8)
```

### Security & Path Invariants:

- All path components (source, namespace, name, tag) are validated against directory traversal (`..`, `.`, `/`, `\`, control characters, null bytes).
- Maximum path component length: 128 characters.
- Weight files are addressed strictly by 64-character lowercase SHA-256 hexadecimal digests (`^[a-f0-9]{64}$`).
- Downloaded files are verified in `staging/` before atomic `rename()` promotion into `blobs/sha256/`.

______________________________________________________________________

## 6. DuckDB Catalog Schema & Maintenance

Model-Runner enforces a strict **Zero-SQLite Invariant**: all metadata, token budgets, tuning profiles, single-row session histories, and blob reference counts reside in DuckDB (`catalog.duckdb`).

### 6.1 Schema DDL Summary

```sql
CREATE TABLE tenants (id TEXT PRIMARY KEY, name TEXT NOT NULL, created_at BIGINT NOT NULL);
CREATE TABLE projects (id TEXT PRIMARY KEY, tenant_id TEXT NOT NULL REFERENCES tenants(id), name TEXT NOT NULL, token_budget BIGINT, created_at BIGINT NOT NULL);
CREATE TABLE tuning_profiles (model_id TEXT PRIMARY KEY, profile_json TEXT NOT NULL, updated_at BIGINT NOT NULL);
CREATE TABLE session_last_turns (session_id TEXT PRIMARY KEY, project_id TEXT NOT NULL REFERENCES projects(id), tenant_id TEXT NOT NULL REFERENCES tenants(id), model_id TEXT NOT NULL, prompt TEXT NOT NULL, response TEXT NOT NULL, prompt_tokens BIGINT NOT NULL, completion_tokens BIGINT NOT NULL, parameters_json TEXT NOT NULL, updated_at BIGINT NOT NULL);
CREATE TABLE model_blobs (digest TEXT PRIMARY KEY, size_bytes BIGINT NOT NULL, blob_type TEXT NOT NULL, created_at BIGINT NOT NULL, last_accessed_at BIGINT NOT NULL, ref_count INTEGER NOT NULL DEFAULT 0);
CREATE TABLE model_manifests (manifest_digest TEXT PRIMARY KEY, weight_digest TEXT NOT NULL REFERENCES model_blobs(digest), format TEXT NOT NULL, architecture_id TEXT NOT NULL, recipe_version TEXT NOT NULL, quantization TEXT NOT NULL, context_length BIGINT NOT NULL, license TEXT, origin TEXT, manifest_json TEXT NOT NULL, created_at BIGINT NOT NULL);
CREATE TABLE model_aliases (alias_id TEXT PRIMARY KEY, source TEXT NOT NULL, namespace TEXT NOT NULL, name TEXT NOT NULL, tag TEXT NOT NULL, manifest_digest TEXT NOT NULL REFERENCES model_manifests(manifest_digest), weight_digest TEXT NOT NULL REFERENCES model_blobs(digest), alias_path TEXT NOT NULL, created_at BIGINT NOT NULL);
CREATE TABLE derived_blobs (derived_digest TEXT PRIMARY KEY REFERENCES model_blobs(digest), source_digest TEXT NOT NULL REFERENCES model_blobs(digest), recipe_version TEXT NOT NULL, target_layout TEXT NOT NULL, status TEXT NOT NULL, created_at BIGINT NOT NULL);
CREATE TABLE blob_references (ref_id TEXT PRIMARY KEY, blob_digest TEXT NOT NULL REFERENCES model_blobs(digest), ref_type TEXT NOT NULL, ref_source TEXT NOT NULL, created_at BIGINT NOT NULL);
CREATE TABLE storage_config (config_key TEXT PRIMARY KEY, config_value TEXT NOT NULL, updated_at BIGINT NOT NULL);
```

### 6.2 Catalog Maintenance & Backups

```bash
# Checkpoint the DuckDB WAL
duckdb /var/lib/jero-manager/catalog.duckdb "CHECKPOINT;"

# Check database size and integrity
duckdb /var/lib/jero-manager/catalog.duckdb "PRAGMA database_size;"

# Export atomic backup to Parquet directory
duckdb /var/lib/jero-manager/catalog.duckdb "EXPORT DATABASE '/var/backups/jero-manager/snapshot-$(date +%Y%m%d)' (FORMAT PARQUET);"
```

______________________________________________________________________

## 7. Safe Dual-Gate Garbage Collection (`k3-store gc`)

Model deletion unlinks only the alias symlink and manifest; physical blobs are reference-counted in DuckDB. Physical reclamation is executed via `k3-store gc`, protected by a mandatory two-gate safety protocol that works even when `k3-manager` is stopped:

1. **Gate 1 (`flock` Advisory Check)**: Active compute workers hold `flock(LOCK_SH)` on their mapped weight blobs. GC attempts to acquire a non-blocking exclusive lock (`flock(fd, LOCK_EX | LOCK_NB)`). If an engine holds a shared lock, Gate 1 fails and the blob is skipped.
1. **Gate 2 (`/proc/*/maps` Process Scan)**: While holding `LOCK_EX`, GC scans `/proc/*/maps` across all running processes to confirm zero PIDs map the blob's canonical path. If any process maps the blob, Gate 2 fails and the blob is skipped.
1. **TOCTOU Elimination**: GC verifies device and inode identity (`m_fd.dev() == m_path.dev() && m_fd.ino() == m_path.ino()`) immediately before unlinking.

### Operational GC Commands:

```bash
# Preview unreferenced candidates without deleting
k3-store gc --dry-run

# Execute real reclamation sweep
k3-store gc

# Inspect active holders and memory mappings for a specific blob
k3-store who-uses <sha256_digest>
```
