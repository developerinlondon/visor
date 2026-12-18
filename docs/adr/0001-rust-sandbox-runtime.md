# ADR 0001: visor as an all-Rust sandbox runtime for AI agents

**Status**: Accepted (direction). The user-space kernel backend is gated on the prototype in [§7](#7-prototype-gate-for-visor-sentry).
**Version**: 1
**Date**: 2026-12-18
**Tracking**: developerinlondon/visor#11

## Summary

visor becomes the sandbox runtime for AI coding agents on any Linux host, including hosts without
`/dev/kvm` (managed Kubernetes pods, cloud VMs without nested virtualisation) and small devices. It
stays one Rust binary. Five decisions:

1. **All Rust, no Go control plane.** Agent Substrate is a reference for scheduling, fencing and
   snapshot transport, not a component.
2. **Two execution backends behind `ExecutionBackend`**: the existing KVM microVM, and a new Rust
   user-space kernel, `visor-sentry`, for hosts without KVM. `visor-sentry` replaces the planned
   "Container (degraded)" mode.
3. **Full memory and disk snapshots** on both backends: running-state snapshots, per-instance
   copy-on-write disks, lazy restore and dirty-page incremental saves.
4. **Automatic sandbox lifecycle**: idle detection, suspend, resume on demand, LRU eviction under a
   RAM budget, snapshot garbage collection.
5. **Kubernetes**: an operator plus a node DaemonSet first (Mode B), a containerd shim with a
   `RuntimeClass` second (Mode A).

![visor node: one daemon, two execution backends](0001/architecture.svg)

The research behind this ADR is kept beside it so it does not have to be repeated:

| Appendix                                                                | What it covers                                                        |
| ----------------------------------------------------------------------- | --------------------------------------------------------------------- |
| [research-agent-substrate.md](0001/research-agent-substrate.md)         | Substrate architecture, lifecycle, snapshot path, worker contract     |
| [research-gvisor.md](0001/research-gvisor.md)                           | gVisor sentry, platforms, Go-runtime costs, checkpoint/restore, size  |
| [research-visor-snapshot-gaps.md](0001/research-visor-snapshot-gaps.md) | What visor's snapshot and lifecycle code does today, gap list by file |

## 1. Context

### 1.1 Agent Substrate

Agent Substrate (github.com/agent-substrate/substrate, studied at `5235b243`) was donated to the CNCF
with gVisor in November 2026. It is about 173k lines of non-test Go across ateapi (gRPC control plane
on Postgres), atecontroller (WorkerPool CRD), atelet (per-node DaemonSet), ateworker-gvisor and
ateworker-microvm, atenet (Envoy plus two Rust dynamic modules) and an object-store plugin.

What matters for visor:

- **A worker pod is not one sandbox.** Each worker pod hosts up to `--max-actors` actors (default
  1000) under one shared resource budget. Actors are `runsc` sandboxes (sandbox class `gvisor`, the
  default) or Cloud Hypervisor v53.1 microVMs (class `microvm`). The class list is a closed enum in
  `pkg/sandboxclass/sandboxclass.go:24`, so a third backend needs upstream changes.
- **gVisor is the default** because managed Kubernetes nodes usually have no `/dev/kvm`.
- **No automatic suspend.** `docs/reference/api-guide.md` says "Substrate does not suspend the actor
  for you"; the harness has to call `SuspendActor`. A `RequestActorSuspend` path exists but nothing
  imports it.
- **Snapshots are full every time**: sparse zstd upload to GCS/S3 and a full download before restore.
  Cloud Hypervisor v53 prefaults every page under on-demand restore, so Substrate forces eager copy
  restore (16 MiB vs 158 MiB idle footprint on their own demo).
- **Worker contract**: 6 gRPC RPCs (`RunWorkload`, `CheckpointWorkload`, `RestoreWorkload`,
  `GetWorkloadStats`, `GetActiveWorkloadStats`, `TerminateWorkload`) plus atelet callbacks
  (`AcquireWorkerEpoch`, `RegisterWorker`, ...). A non-Go worker must also reimplement per-actor
  networking, the mTLS tunnel, cgroup accounting and wakeup probes, which live in Go `internal/`
  packages.
- **Hard dependencies**: Kubernetes 1.36+ with PodCertificate feature gates, Postgres, an object
  store. There is no single-host mode.
- **Performance claims** (resume under 500 ms, 10x density) have no committed measurements.

### 1.2 gVisor

gVisor (studied at `ab42d66`) is about 579k non-test Go lines: sentry 233k, netstack 93k, runsc 64k.
It runs a Linux-ABI kernel in a user process and traps application syscalls with **systrap** (seccomp
`RET_TRAP`, the default, no KVM needed), ptrace (deprecated) or KVM.

- **Syscall cost** (`website/performance/syscall.csv`): runc 1.9 µs, runsc-ptrace 38 µs, runsc-kvm
  0.76 µs. Systrap sits between ptrace and KVM.
- **Density** (`website/performance/density.csv`): an empty runsc sandbox uses 23.7 MB against 4.1 MB
  for runc; a node app uses 124 MB against 77 MB.
- **The Go runtime is fought, not used**: 515 `//go:nosplit`, 27 `//go:linkname` into the runtime,
  about 7.2k lines of assembly, three patches to the Go toolchain, per-Go-release copies of runtime
  struct layouts, and custom analysers (checklocks, checkescape) that enforce what Rust's type system
  gives for free. `g3doc/proposals/runtime_dedicate_os_thread.md` documents the Go scheduler P
  hand-off on every trap and was deprioritised in 2020 "due to issues with GC".
- **Checkpoint** serialises the kernel object graph (1,172 `+stateify savable` types) plus page files.
  It is full, not incremental, with zero-page elision and background lazy restore. Established TCP
  connections are reset on restore.
- **GPU/TPU**: nvproxy (7.9k lines, NVIDIA ioctl proxy pinned to driver versions) and tpuproxy (2.5k
  lines, Google Cloud TPU).
- **A test oracle exists**: 307 files and 166k lines of C++ syscall tests, runtime-agnostic through
  `test/runner/main.go`. Any Linux-ABI implementation can be scored against them.

### 1.3 visor today

visor (114k lines of Rust) is an in-process VMM: KVM on Linux, HVF on macOS, a WHP stub on Windows,
with its own virtio devices, a userspace vsock muxer, a Docker API subset, a warm pool, and the
smallest binary and footprint among the runtimes compared. Its snapshot code is a boot cache, not a
running-state snapshot:

| Fact                                                                   | Evidence                                         |
| ---------------------------------------------------------------------- | ------------------------------------------------ |
| vCPU state saved is regs, sregs and FPU only (no XSAVE, MSRs, LAPIC)   | `crates/visor-vmm/src/snapshot.rs:73-77,126-133` |
| Device state is always an empty `Vec`                                  | `crates/visor-vmm/src/vm/mod.rs:631`             |
| Snapshot taken before the first `KVM_RUN`: a boot template             | `crates/visor-runtime/src/vm.rs:734`             |
| Restore opens the shared snapshot rootfs read-write                    | `crates/visor-vmm/src/vm/linux.rs:416`           |
| Linux vCPU count hardcoded to 1                                        | `crates/visor-vmm/src/vm/linux.rs:259`           |
| Memory slot registered with flags 0, so no dirty logging               | `crates/visor-vmm/src/platform/linux.rs:102`     |
| `dirty_tracking.rs` and `migration.rs` have no callers outside tests   | `crates/visor-vmm/src/`                          |
| Guest RAM is anonymous mmap, so a full copy is the only way to save it | `crates/visor-vmm/src/memory.rs:270`             |
| `VmState` has no Paused or Suspended state                             | `crates/visor-types/src/lib.rs:541`              |

The cheap restore path (mmap `MAP_PRIVATE` of the memory file) already exists. Everything else in
[§4](#4-full-memory-and-disk-snapshots) is new.

## 2. Decision: all Rust, no Go control plane

An earlier draft of this analysis argued that Substrate's Go control plane is I/O-bound and not worth
rewriting. That was wrong for visor's goals, for three reasons:

- **Footprint is the product.** visor's advantage is one small static binary with a low idle
  footprint. A Go control plane adds a second runtime, a GC heap and Postgres, which is exactly what
  a small device cannot afford.
- **Per-node processes are not I/O-bound.** atelet and the worker run on every node. Their memory and
  CPU are paid per node, and Rust layouts (arenas, intrusive lists, no GC headers, `repr(C)` state
  structs that serialise directly) are not available in Go.
- **Snapshot ownership.** Substrate's restore is bounded by its own choices (single-threaded zstd
  decode, download before restore, CH's eager prefault). visor owns its VMM and its snapshot format,
  so it can fix these at the source.

What visor takes from Substrate is design, not code: worker epochs and activation IDs for fencing,
request parking during resume, the fidelity ladder (volumes < rootfs < memory), node affinity for
local snapshots, and sparse, parallel snapshot transport.

## 3. Decision: two execution backends

```text
      ExecutionBackend (visor-types/src/lib.rs:622)
      create / create_from_snapshot / list / ...
             |                          |
    /dev/kvm present              no /dev/kvm
             |                          |
Backend A: KVM microVM        Backend B: visor-sentry
guest Linux kernel            Rust user-space kernel
hardware syscall path         systrap-style trap path
strongest isolation           runs in any pod or VM
```

The daemon picks the backend per host at start and reports it in `/v1/info`. A sandbox spec may pin
one; an unsatisfiable pin fails admission rather than falling back silently.

### 3.1 Options considered for hosts without KVM

| Option                                                     | What it is                                | Isolation                  | Footprint                             | Verdict                                                                                |
| ---------------------------------------------------------- | ----------------------------------------- | -------------------------- | ------------------------------------- | -------------------------------------------------------------------------------------- |
| A. Drive `runsc` as a backend                              | visor calls gVisor's CLI                  | gVisor-grade               | Go sentry per sandbox (23.7 MB empty) | Fallback only. Works on day one, but adds a Go dependency and caps density at gVisor's |
| **B. visor-sentry (own Rust user-space kernel)**           | A Rust sentry scoped to agent workloads   | gVisor-class once hardened | Target well under runsc               | **Chosen, behind the prototype gate**                                                  |
| C. Namespaces + cgroups + seccomp ("Container (degraded)") | The plan in `docs/plans/07-deployment.md` | Shared host kernel         | Smallest                              | Rejected as the default: an agent running arbitrary code shares the host kernel        |
| D. KVM only                                                | Require `/dev/kvm` everywhere             | Strongest                  | Small                                 | Rejected: excludes most managed Kubernetes and many cloud VMs                          |

Option A stays available as an interim backend if the prototype passes but parity takes longer than
planned.

### 3.2 Why a Rust user-space kernel can beat gVisor

The hypothesis, stated so the prototype can refute it:

- **Trap path without a Go scheduler.** Each gVisor trap crosses the Go scheduler (P hand-off,
  goroutine migration on futex wake). A Rust sentry can run one OS thread per guest task with no
  runtime between the trap and the handler.
- **No GC over the kernel object graph.** Deterministic memory makes the empty-sandbox footprint
  smaller and flat.
- **Snapshot designed in.** gVisor's cheap checkpoint relies on Go's free-form pointer graph. A Rust
  sentry built on arenas and handles can serialise its state as plain data, and visor can add the two
  things gVisor's own roadmap lists as missing: incremental checkpoints and memory shared between
  restored copies.

What does not change: the trap itself (seccomp signal or binary-rewritten `syscall`), and VFS and
netstack design costs. gVisor's own performance docs blame those, not Go. Expected gain on
syscall-heavy loops is therefore moderate, with the larger win in footprint and snapshot behaviour.
Confidence: moderate.

### 3.3 Scope of visor-sentry

The agent-workload subset of gVisor is about 150k lines. It keeps: task/signal/futex/epoll core, mm,
VFS with tmpfs, overlay, procfs, devpts and a host-file passthrough, pipes, Unix sockets, ptys,
`/proc`. It **drops**: the userspace netstack (use host networking through a filtered socket proxy,
as gVisor's hostinet does in 2.8k lines), nvproxy/tpuproxy, FUSE, io_uring, EROFS, cgroupfs, the
ptrace and KVM platforms.

Targets: x86-64 and arm64 from the first prototype, since small devices are mostly arm64.

### 3.4 Effort, with confidence

Two estimates exist and they disagree. Both are recorded.

| Estimate                                                   | Basis                                                                       | Figure                                                                                                             | Confidence   |
| ---------------------------------------------------------- | --------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ | ------------ |
| Human team, gVisor-grade subset                            | gVisor's history and LOC ([research-gvisor.md §5](0001/research-gvisor.md)) | 25-50 person-years to run real agent toolchains, 2-3x that to harden                                               | low-moderate |
| Agent-driven build with the gVisor syscall suite as oracle | Scope in §3.3, the C++ test suite as a ready conformance target             | prototype running bash, python and git: 2-3 months; agent-workload parity: 6-12 months; security maturity: ongoing | low          |

The gap between them is the main uncertainty in this ADR. The prototype in §7 exists to measure it
before committing.

## 4. Full memory and disk snapshots

Copy gVisor's product design, implement it at the VMM level, and add what gVisor lacks.

### 4.1 KVM backend

| Area            | Work                                                                                                                                                                                                   | Reference                                              |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------ |
| vCPU            | Add XSAVE, XCRS, full MSR list, LAPIC, vCPU events, mp_state, debug regs, TSC                                                                                                                          | Cloud Hypervisor `hypervisor/src/kvm/mod.rs:2348-2447` |
| VM              | `KVM_GET/SET_IRQCHIP`, `PIT2`, `KVM_GET/SET_CLOCK` (save clock on pause)                                                                                                                               | CH `vmm/src/vm.rs:3064`                                |
| Devices         | `snapshot_state()/restore_state()` on `VirtioDevice` (`transport/mod.rs:190`); serde on `MmioTransport` and `VirtQueue`. vsock and TCP connections are reset with `VIRTIO_VSOCK_EVENT_TRANSPORT_RESET` | CH `vm-migration/src/lib.rs:58,175,226`                |
| Pause           | Kick vCPUs out of `KVM_RUN` with `immediate_exit` plus a signal; quiesce the vsock and net pollers                                                                                                     | none today                                             |
| Memory          | Back RAM with a memfd; enable `KVM_MEM_LOG_DIRTY_PAGES`; save sparse (`SEEK_DATA`), zero pages elided, dirty pages only after the first save                                                           | gVisor `pgalloc/save_restore.go`                       |
| Restore         | `mmap(MAP_PRIVATE)` of `pages.img` (exists), shared page cache across clones, `userfaultfd` only for remote or compressed images                                                                       | existing `snapshot.rs:227`                             |
| Disk            | Per-instance CoW upper via `FICLONE` reflink or a qcow2-style overlay; flush before pause; never open a shared snapshot rootfs read-write                                                              | fixes `linux.rs:416`                                   |
| Format          | Versioned `manifest.json` + device state + `pages_meta` + `pages.img`; record CPU features and refuse restore on a host missing them                                                                   | gVisor `kernel.go:1137`                                |
| Guest           | visor-init gains `quiesce` and a post-restore hook: reseed RNG, step the clock, report "restored"                                                                                                      | gVisor `/proc/gvisor/checkpoint`                       |
| Golden snapshot | Take it after the guest agent is ready, not before the first instruction                                                                                                                               | moves `vm.rs:734`                                      |

Multi-vCPU (`linux.rs:259`) is required before snapshot work is called complete; the vCPU state above
becomes a vector.

### 4.2 visor-sentry backend

The sentry owns guest memory directly, so it gets what a VMM has to emulate: it sees every page fault
on its own memory file and can prioritise demand-paged ranges during background restore, as gVisor
does. Kernel state lives in arenas with index handles so a snapshot is a copy of plain data, not a
graph walk. Dirty tracking comes from the sentry's own page tables.

### 4.3 Shared semantics, both backends

- Clocks: monotonic frozen across suspend, realtime and boottime stepped on resume.
- Network: established connections reset, listeners recreated, guest told it was restored.
- Integrity: per-chunk keyed hash on images read from shared storage, fail closed.
- Fidelity ladder as in Substrate: volumes, rootfs, memory.

## 5. Automatic sandbox lifecycle

![Sandbox lifecycle state machine](0001/lifecycle.svg)

- `VmState` gains Paused, Suspended and Resuming. Each sandbox tracks `last_activity` and a
  `keep_alive` policy.
- **Activity signals**: exec, attach, port-forward traffic, guest vsock and net packets.
- **Supervisor task** in the daemon (beside the pool refill loop): idle past `keep_alive`, or host
  RAM budget exceeded (LRU), moves a sandbox to Paused, then Suspended.
- **Resume on demand**: the daemon keeps forwarded port listeners and the exec endpoint alive while a
  sandbox is suspended; the first connection or call resumes it. Requests park during resume instead
  of failing.
- **Capacity**: host RAM budget, maximum live sandboxes, admission control at create, snapshot disk
  quota with GC.
- New lifecycle code goes in its own module; `backend.rs` is already over the file-size limit.

## 6. Kubernetes

![Substrate worker pods versus visor on Kubernetes](0001/kubernetes.svg)

**Mode B first: operator plus node daemon.** A `visor-operator` (kube-rs) owns a `Sandbox` CRD,
places sandboxes on nodes, prefers the node holding a sandbox's local snapshot, and fences with
epochs. A visor DaemonSet pod per node runs many sandboxes, on KVM where the node exposes
`/dev/kvm` and on visor-sentry otherwise. This matches Substrate's density model (many sandboxes per
pod) without Postgres or a Go control plane; operator state lives in the CRDs.

**Mode A second: containerd shim.** `containerd-shim-visor-v2` with a `RuntimeClass: visor`, so an
ordinary pod spec with `runtimeClassName: visor` runs in a visor sandbox. One pod is one sandbox,
which is simpler for users but gives up node-level packing. Rust shim support exists in
containerd/rust-extensions (`containerd-shim` crate; moderate confidence, check before building).

A visor worker for Substrate itself (a third sandbox class) is possible but needs upstream changes to
Substrate's closed class enum and reimplementation of its Go-internal worker plumbing. It is not
planned.

## 7. Prototype gate for visor-sentry

A 2-3 week prototype decides whether Backend B proceeds.

**Build**: Rust systrap-style trap path (seccomp `RET_TRAP` with a shared-memory stub, plus
binary-rewrite of `syscall` sites if time allows), about 60 syscalls, static busybox and python
running, on x86-64 and arm64.

**Benchmark against** `runsc` with systrap, `--network=host` and directfs enabled, on the same host:

| Metric                                            | Pass                                      |
| ------------------------------------------------- | ----------------------------------------- |
| Raw syscall round trip (`getpid` loop)            | at least 1.5x faster than runsc-systrap   |
| Empty-sandbox RSS                                 | at most half of runsc (23.7 MB reference) |
| Sandbox start to first exec                       | faster than runsc                         |
| gVisor syscall tests for the implemented syscalls | all pass                                  |

**Fail**: if the syscall path is not clearly faster and the footprint not clearly smaller, Backend B
stops, and hosts without KVM use Option A (`runsc`) until the case changes.

## 8. Small devices and accelerators

The target includes dedicated boxes and resource-poor devices (Jetson, Raspberry Pi class, mini PCs)
running AI coding agents in sandboxes.

- **Inference stays on the host.** llama.cpp or ollama owns the GPU or NPU; sandboxes reach it
  through a Unix socket (vsock bridged on KVM). One model in memory serves every sandbox, which is
  what a small device can afford.
- **GPU inside a sandbox**, when a workload truly needs it: on visor-sentry, an ioctl proxy per
  accelerator family (the nvproxy pattern) allows sharing one device across sandboxes; on KVM, VFIO
  passthrough gives one VM per device. Proxies are per family (NVIDIA desktop, Jetson nvgpu, Coral,
  Hailo, Rockchip and Intel NPUs, Apple ANE) and each is pinned to driver ABIs. This is a later phase.
- arm64 is a first-class target from the prototype onward.

## 9. Consequences and risks

- **Security is the dominant risk.** A user-space kernel is an attack surface. gVisor has years of
  hardening and fuzzing. visor-sentry needs a defence-in-depth seccomp filter on the sentry itself,
  syzkaller-style fuzzing in CI, and the syscall suite as a gate. Rust removes memory-safety bugs, not
  logic bugs in permission checks.
- **Compatibility long tail.** Agent toolchains (git, node, python, package managers, compilers) hit
  many rarely used syscalls and `/proc` files. The syscall suite and real-toolchain smoke tests are
  the guard.
- **Snapshot format longevity.** The device-state format must be versioned, since snapshots will
  outlive the binary that wrote them.
- **The "Container (degraded)" mode is superseded** by this ADR; `docs/plans/10-risks-and-decisions.md`
  points here.
- **Host `/dev/kvm` permissions** are a deployment prerequisite; see the nspawn gid note in
  [research-visor-snapshot-gaps.md §5](0001/research-visor-snapshot-gaps.md).

## 10. Order of work

1. Correctness: per-instance CoW disk; golden snapshot after agent ready.
2. Full KVM snapshot state (§4.1) with pause, plus multi-vCPU.
3. API and states: `POST /v1/sandboxes/{id}/suspend|resume`, Paused and Suspended.
4. Lifecycle supervisor (§5).
5. Dirty-log incremental snapshots, memfd RAM, optional `userfaultfd`.
6. visor-sentry prototype (§7), in parallel with 2-5 since it shares no code.
7. Kubernetes Mode B, then Mode A.
8. Accelerator proxies.

## Sources

- Agent Substrate: github.com/agent-substrate/substrate at `5235b243`
- gVisor: github.com/google/gvisor at `ab42d66`
- Cloud Hypervisor: github.com/cloud-hypervisor/cloud-hypervisor at `fd6891d`
- visor: this repository at `fd43700`
- Quark (github.com/QuarkContainer/Quark): Rust and gVisor-shaped, but its kernel runs inside a KVM
  guest, so it does not address hosts without KVM.
