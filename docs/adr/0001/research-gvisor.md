# Research: gVisor

Appendix to [ADR 0001](../0001-rust-sandbox-runtime.md). Read-only study of github.com/google/gvisor at ab42d66 (2026-12-18), docs dated up to 2026-11.

Paths are relative to the gVisor tree unless stated. Confidence tags: [H] verified in tree, [M] inferred from tree, [L] from my memory of outside projects.

## 0. Size (measured, not quoted)

- Non-test Go: 579k lines in whole tree (tools/test included); pkg/sentry 233k, pkg/tcpip 93k, runsc 64k, pkg/sentry/platform 24k, pkg/sentry/fsimpl 58k, kernel 34k, socket 27.5k, syscalls 17.5k, vfs 15k, pkg/state 12k, lisafs 8k, mm 7k. Test Go: 297k more.
- 1,172 `+stateify savable` types, 485 go:generate/+marshal uses (a lot of this is generated code at build time, so hand-written LOC is smaller than raw count) [H].
- 3,366 `+checklocks`/`+checkescape`/`+checkaligned*` annotations: gVisor builds its own static analyzers (tools/checklocks, checkescape, checkaligned, checklinkname, nogo) to enforce what Rust's borrow checker/Send/Sync gives for free [H].

## 1. Architecture and where overhead comes from

Components (g3doc/architecture_guide/intro_to_gvisor.md, platforms.md, security.md):

- Sentry (pkg/sentry): Linux-ABI application kernel in Go, in one user process. Tasks = goroutines. Owns VFS (pkg/sentry/vfs, fsimpl/*), mm (pkg/sentry/mm), scheduler-free (Go scheduler schedules task goroutines), signals, futex, epoll, ptys, /proc, sockets.
- Gofer (runsc/gofer, pkg/lisafs): separate more-trusted process serving host files over LISAFS RPC; "directfs" (2023) lets the Sentry operate on donated host FDs directly (g3doc/user_guide/filesystem.md:76-82; website/blog/2023-06-27-directfs.md: stat 2x faster, 12% less absolute time on real workloads, lines 119-126).
- Platforms (pkg/sentry/platform):
  - systrap (default since mid-2023; platforms.md:51-59, :73): seccomp RET_TRAP -> SIGSYS in a stub thread; shared-memory signal-frame/sysmsg protocol; C/asm stub in pkg/sentry/platform/systrap/sysmsg (1,668 lines C/asm) [H]. README pkg/sentry/platform/systrap/README.md. Optimization: binary-rewrite `mov $sysno,%eax; syscall` into `jmp *%gs:off` to skip seccomp+signal (website/blog/2023-04-28-systrap-release.md:82-98).
  - KVM (pkg/sentry/platform/kvm + pkg/ring0): Sentry is both guest kernel and VMM; app runs in guest ring3, Sentry Go code runs in guest ring0 via "bluepill". Lowest syscall cost, bad under nested virt (platforms.md:38-49).
  - ptrace (deprecated, platforms.md:63-76): PTRACE_SYSEMU, "high context switch overhead".
  - slimvm (pkg/sentry/platform/slimvm), a KVM-like variant.
- netstack (pkg/tcpip, 93k lines): full TCP (Reno, Cubic, SACK, RACK: pkg/tcpip/transport/tcp/{cubic,reno,rack,sack}.go), UDP, ICMP, IPv4/6, nftables, conntrack, AF_PACKET/AF_XDP links (g3doc/architecture_guide/networking.md:52). `--network=host` uses hostinet (trades isolation for native speed, networking.md:63-64).
- runsc (runsc/): OCI runtime CLI + sandbox/boot/container lifecycle (runsc/cmd/*.go).

Official overhead breakdown (g3doc/architecture_guide/performance.md): splits into "structural" (platform interception, gofer boundary) vs "implementation" costs (VFS, netstack) :

- Syscalls: structural, platform-dependent (performance.md:134-147). Data website/performance/syscall.csv (older, ptrace-era graph): runc 1,939 ns, runsc(ptrace) 38,219 ns, runsc-kvm 763 ns per raw syscall. No systrap number in text (it is in an SVG only). So: KVM beats native-with-mitigations on bare metal; ptrace ~20x native; systrap in between [H for csv, M for the ordering].
- Compute (sysbench/tensorflow/ffmpeg): ~native; no overhead when no syscalls (performance.md:73,117-127).
- Redis/node/ruby small-op servers: high overhead, "structural costs ... likely to remain a challenging performance scenario" (performance.md:158-170, 212-220).
- Network: "mostly bound by implementation costs" (performance.md:195-205).
- Files: gofer round trip is structural; "in most cases dominated by implementation costs, due to an internal VFS implementation that needs improvement" (performance.md:226-234); httpd 100k overhead blamed on VFS serialization points + netstack (:258-266).
- Memory density: fixed per-sandbox Sentry overhead (performance.md:89-109).
  Conclusion: the dominant costs are architectural (every syscall crosses a trap boundary; file ops cross to gofer; netstack in userspace, no TSO/GRO hardware offload parity), not language. A Rust port keeps the same trap (systrap/KVM) and the same RPC boundary.

## 2. Is the Go runtime itself a material cost?

Evidence of fighting Go (counts from this tree):

- `//go:nosplit`: 666 total; 515 in production pkg/ + runsc/ (rest in analyzer test fixtures). Hot spots: atomicbitops 114 (wrapper funcs), platform/kvm 83, ring0/pagetables 64, ring0 41, slimvm 31, metric 26, cpuid 24, ilist 22, sync 17, systrap 15. KVM/ring0/pagetables/slimvm (~220) are nosplit because Go code runs on a guest ring0 stack with no runtime available [H, counts via grep].
- `//go:linkname`: 27 production directives into runtime (gopark, goready, goyield, wakep, fastrand, semacquire/semrelease, canSpin/doSpin, entersyscall/exitsyscall/entersyscallblock, throw, syscall.runtime_BeforeFork/AfterFork). pkg/sync/runtime_unsafe.go:20-140, platform/kvm/machine_unsafe.go:37-40, rawfile/blockingpoll_yield_unsafe.go:50-53, systrap/subprocess_unsafe.go:38-44. tools/checklinkname exists solely to police these.
- `//go:norace` 17, `//go:noescape` 11, `//go:nocheckptr` 2.
- Assembly: 60 .s/.S files, ~7.2k lines in pkg/runsc (ring0 entry/lib, kvm bluepill, systrap lib/stub, pkg/sync fence/race, spinning). C: 1.7k lines in systrap sysmsg (built with clang, not Go).
- Per-Go-version runtime-layout files: pkg/sync/runtime_go121_unsafe.go, runtime_go124_unsafe.go, runtime_go126_unsafe.go, runtime_exectracer2.tmpl.go: gVisor's mutex/semaphore copies track Go runtime struct layouts release by release [H].
- Patches to the Go toolchain itself: tools/go_static_gomaxprocs.patch (adds runtime hook to set GOMAXPROCS at link time), tools/go-allow-internal.patch, tools/go_types_memoize.patch [H]. pkg/gomaxprocs temporarily bumps GOMAXPROCS during restore (runsc/boot/lifecyclecpus.go).
- Own sync primitives: pkg/sync (2.5k lines: Mutex/RWMutex derived from Go 1.10 sync, seqcount, atomicptr, atomicptrmap, gate, locking order checker), pkg/syncevent, pkg/sleep, pkg/spinlock, pkg/ringdeque, pkg/pool, pkg/buffer (chunk pooling to avoid GC: pkg/buffer/chunk.go:36; blog 2022-10-24-buffer-pooling.md). copyScratchBuffer per task "prevents buffers being allocated/zeroed each syscall and eventually garbage collected" (pkg/sentry/kernel/task.go:654-661).
- 174 files import "unsafe"; 273 files use sync/atomic or atomicbitops.
- App memory is NOT in the Go heap: MemoryFile (pkg/sentry/pgalloc) is a host file mapped into stubs; GC only scans Sentry object graph. This is why GC pauses are not the headline cost [M]. Explicit GC tuning is minimal: only metricserver SetGCPercent(40) (runsc/metricserver/metricserver.go:1054-1055) and boot-time FreeOSMemory (runsc/boot/loader.go:718); `runtime.GC()` at exit for refcount leak checking (pkg/refs/refcounter.go:188-194).
- The scheduler/goroutine cost is acknowledged by gVisor itself: g3doc/proposals/runtime_dedicate_os_thread.md (status: deprioritized, "difficult ... due to issues with GC"): task goroutines block in syscalls that run app code; three bad options: (a) hold the P (limits app threads to GOMAXPROCS; Go scheduler "scales poorly with GOMAXPROCS", lines 36-47), (b) entersyscallblock (extra FUTEX_WAKE to hand P off, extra latency on exit), (c) entersyscall (sysmon steals P after 20us; "most effective in microbenchmarks"). Blocking/wakeup via channels causes goroutine migration across Ps/cores on every futex wake -> cache loss (lines 58-90). LockOSThread (32 prod uses) avoids migration but raises wakeup latency. [H]

Assessment (confidence moderate):

- Real, quantifiable Go costs: (1) scheduler interaction on every app-thread trap/wake (the proposal doc above); (2) write barriers/GC on a huge pointer-rich kernel object graph (368k objects in a 27B-model checkpoint, per the C/R blog) and GC assist under load; (3) no stack-allocated/zero-cost intrusive structures: they hand-roll ilist, segment sets, pools; (4) bounds checks, interface dispatch in VFS hot paths; (5) engineering tax: ~515 nosplit + 27 linkname + toolchain patches + per-release runtime layout shims + custom analyzers.
- But: gVisor's own perf docs do not blame Go. They blame trap-boundary structure, VFS serialization points and netstack maturity. Unfixed algorithmic issues (VFS locks, tcpip) would port 1:1. A Rust rewrite removes the runtime-coupling tax and the P/M scheduling interaction, and gives deterministic memory, but would give a big speedup only on syscall-dense microbenchmarks (redis/node small ops), where the trap itself (systrap ~ microseconds) is still the floor. My estimate: 1.2x-2x on syscall-heavy loops, ~1x on compute and IO-bound loads; no published measurement exists in the tree to confirm (no Rust-vs-Go data; grep for Rust finds only the DedicateOSThread doc comparing to spawn_blocking).
- For visor: a KVM microVM has hardware-virtualized syscalls (guest Linux kernel handles them natively, no trap to a user-space kernel). visor already avoids gVisor's structural cost. A Rust gVisor is a solution to a problem visor does not have, unless the goal is a shared-kernel-free sandbox without a guest Linux (density/boot time).

## 3. Checkpoint / restore (how it really works)

Entry points: runsc/cmd/checkpoint.go (flags at :74-86), runsc/cmd/restore.go (flags :81-93), container/container.go:1112 (Checkpoint), :606 (Restore), sandbox/sandbox.go:2314 (Checkpoint), :682 (Restore); control RPC into Sentry -> pkg/sentry/state/state.go (SaveOpts.Save) -> kernel.SaveTo (pkg/sentry/kernel/kernel.go:815, saveToLocked :854) / Kernel.LoadFrom (:1116). User doc: g3doc/user_guide/checkpoint_restore.md; narrative: website/blog/2026-11-12-checkpoint-restore.md.

Save sequence (kernel.go:854-985):

1. k.Pause(); ReceiveTaskStates; stop watchdog (state/state.go Save).
2. invalidateUnsavableMappings (drop host-FD-backed mmaps) :858.
3. vfs.PrepareSave: per-FS hooks; gofer evicts cached dentries, buffers pipe data, refuses to save host-bound sockets with multiple links and invalidated dentries (fsimpl/gofer/save_restore.go:49-70,122,202-207); host FDs identified by checkpoint.ResourceID (pkg/sentry/checkpoint/checkpoint.go; fsimpl/host/save_restore.go MakeResourceID, beforeSave drains pipes, panics if inode not savable :49). tmpfs requires a savable MemoryFile.
4. In parallel (:ParallelMFSave): goroutine saves MemoryFiles (pages_meta.img + pages.img) while the main goroutine saves CPUID FeatureSet then the whole Kernel object graph (state.Save(ctx, stateFile, k)) -> checkpoint.img.
5. Network: root netns Stack.Pause() (:~935) ; TCP endpoints: beforeSave terminates established connections unless AllowLiveTCPMigration / connected-on-save (pkg/tcpip/transport/tcp/endpoint_state.go:44-80); on restore netstack config is reset and re-applied from new host network args (kernel.go:1167-1176), endpoints re-registered (endpoint_state.go:138-145). Doc: hostinet connected sockets get ECONNRESET after restore; listeners are recreated (checkpoint_restore.md "Networking"). So established TCP connections do NOT survive restore by default.
6. Optional: split filesystem bundles (FSSave; kernel/fscheckpoint.go) for tmpfs/overlay upper layers.
7. Clocks: MONOTONIC frozen across checkpoint, BOOTTIME/REALTIME jump (checkpoint_restore.md "Clocks"); CPU features must be a superset on restore host (kernel.go:1137-1146).

What is captured: entire Sentry object graph (tasks, FDs, mounts/dentries, sockets, timers, pipes, mm/VMAs/pma tables, futexes, signal state) via generated StateSave/StateLoad on 1,172 `+stateify savable` types; registers/FP state of tasks; app memory (MemoryFile); tmpfs contents (private MemoryFiles); network stack state. NOT captured: host files behind gofer (re-walked by path at restore: gofer/inode_impl.go:557-600; ValidateMetadata option checks size/mtime, vfs/save_restore.go:163-166), host FDs (re-supplied by ResourceID), GPU (via cuda-checkpoint hook, TPU via tpuproxy).

Serialization engine: pkg/state (12k lines, README pkg/state/README.md). Graph engine default (reflection-free, unsafe-pointer, schema fingerprint; stream only loadable by same binary), legacy "wire" reflect engine selectable (--state-engine=wire|graph, checkpoint.go:86). Handles cycles, interior pointers, shared slice backing, interface by registered type name, load callbacks. Version coupling: image only restorable by same runsc build (fs_snapshot.md prerequisites: "can only be restored by the same runsc binary").

Memory: FULL, not incremental. MemoryFile.SaveTo (pkg/sentry/pgalloc/save_restore.go:189-583) writes every non-zero committed page; zero pages detected by scan and elided (ExcludeCommittedZeroPages, :165-186; default true since release-20261102.0, checkpoint.go:77); SEEK_DATA hole skipping used to avoid scanning sparse backing (:584-650, hostFileDataSeeker). Async writer goroutine batches contiguous pages into AIO writes (AsyncPagesFileSave :652-1100). No dirty-page tracking, no uffd, no parent/child diff chain: blog "What's next" lists "Incremental checkpoints" and "Sharing memory between restored copies" as TODO (blog:~400-412). `grep userfaultfd|uffd` over pgalloc and state: no hits.

Compression: optional, off by default (statefile.go:98-103; checkpoint.go:76 `none|flate-best-speed`). Blog: compression only helps text-like data (2x), costs ~300 MiB extra resident after restore and 1.7x save time; compression disables parallel load/background restore/O_DIRECT (checkpoint_restore.md "Compression").

Restore & latency (blog 2026-11-12 measured on 32 vCPU GCE, 2 GiB random app memory, systrap):

- Old single compressed stream: 5,106 ms (slow disk ~450 MB/s), 651 ms page-cache.
- Split + parallel (kernel load || memory load): 5,067 ms / 322 ms (disk-bound).
- `--background` (default now, restore.go:85): app resumes once kernel objects load, memory loads behind it: 939 ms cold disk, 71 ms warm page cache for 2 GiB.
  Mechanics: pages.img is raw; AsyncPagesFileLoad (pgalloc/save_restore.go:1344+) reads in the background with a priority queue; when the app faults a page that is not loaded yet, the Sentry-level waiter boosts that range (`priority` deque :1354, awaitLoad :1612-1623). This is implemented in the Sentry's own mm/MemoryFile layer (app memory is a memfd the Sentry owns, so the Sentry sees faults on pma), NOT via userfaultfd or page-cache mmap. Restore reads use a bounded reader pool (12 readers beat 128: lock contention in host kernel, blog) and optional O_DIRECT (`--direct-io`). Kernel object decode: 369k objects in 522 ms with the new graph engine (1,895 ms old; a pathological O(n^2) decoder was 2m30s for 368k objects before fix) -> kernel state is the floor for background restore latency. Restoring a sandbox with many objects takes seconds, not ms.
  Other: integrity-key hashing in <=1 MiB chunks (fails closed), GCS-backed images via a separate "checkpoint gofer" process (runsc/checkpointgofer), app-driven checkpoint via /proc/gvisor/checkpoint, multi-container pod checkpoints, save-restore-exec hook binary run in-sandbox before save/after restore.

## 4. Disk state

- Default rootfs: overlay (pkg/sentry/fsimpl/overlay) with tmpfs upper over the gofer/EROFS lower. `--overlay2=root:self|memory|dir=/path` (g3doc/user_guide/filesystem.md:12-54): `memory` = upper backed by app memory; `self` = upper is a file inside the mount itself (disk-backed tmpfs, own private MemoryFile); `dir=` = file in a host dir. `self` is the typical default (:52). Writes never reach the lower layer; whole rootfs delta lives in tmpfs pages in a MemoryFile (blog 2023-05-08-rootfs-overlay.md; "~speeds up filesystem ops on upper layer", :98).
- In the memory checkpoint: overlay/tmpfs dentries and metadata are part of the kernel graph; file contents are pages in the tmpfs MemoryFile, saved by the same pgalloc.SaveTo path (kernel.go:866-872 collects `mfsToSave` keyed by ResourceID; tmpfs/save_restore.go:32-49,85-106). `memory` overlay -> content in the main app MemoryFile; `self`/`dir` -> private MemoryFile saved as its own pages blob.
- Three separate snapshot products:
  1. Full `runsc checkpoint`: memory + kernel + (overlay upper via MemoryFiles).
  2. `runsc fscheckpoint` (fs_snapshot.md; kernel/fscheckpoint.go:107+): filesystem-only, all containers in the sandbox, multi-file dir, restored via `runsc create --fs-restore-image-path`; requires disk-backed tmpfs upper; same-runsc-binary only; sparse files stored efficiently; containers may start while fs restore is in progress. `--path=all-tmpfs` for non-root tmpfs.
  3. `runsc tar rootfs-upper` (rootfs_snapshot.md): standard tar of the upper layer, restored via annotation `dev.gvisor.tar.rootfs.upper` (needs `--allow-rootfs-tar-annotation`); single container; must wait for restore to complete.
- Lower layer (gofer-backed host files, or EROFS) is not captured; it must be identical (by path) at restore time. Writes are not incremental across checkpoints.

## 5. Size reality check and Rust landscape

Effort estimate (my judgement, confidence low-moderate; no external source in tree):

- Rust LOC would be ~ the same as Go (0.9-1.3x): ~450-600k non-test lines for parity, minus what is generated (marshal/stateify/generics, maybe 15-25%).
- Full parity (all of: Linux ABI ~ 350 syscalls with gVisor-grade compat, VFS + 10+ FS types, tcpip, /proc, ptys, cgroups, seccomp, ptrace, namespaces, GPU/TPU proxies, runsc): 150-300 person-years. gVisor itself has had a Google team for ~8 years; the compat long tail (ADOPTERS/Tencent blog lists hundreds of upstreamed PR-sized compat fixes) dominates, not the headline code.
- Agent-sandbox subset (no GPU/TPU/nvproxy/rdma, no ptrace-platform, no nftables/xdp, trimmed FS set: tmpfs+overlay+9p/virtiofs-like+procfs+devpts, TCP/UDP only, one platform): ~120-180k Rust lines -> 25-50 person-years for a competent team to reach "runs real agent toolchains (git, node, python, gradle, docker-less builds)", and 2-3x that to harden against the compat tail the Tencent post documents (website/blog/2026-04-23-scaling-agentic-rl-sandboxes-to-the-millions-with-gvisor-at-tencent.md).
- Checkpoint-specific: the 1,172-type reflection-free object-graph serializer rests on Go's free-form pointer graphs (cycles, interior pointers, intrusive lists). In Rust this is far harder (ownership, arenas + indices or a custom serializer); a Rust kernel would have to be designed for snapshotability from day 1 (arena + handle-based state). This is a real argument AGAINST a straight port: gVisor's cheap C/R is partly a Go-ism.

Existing Rust projects (from memory, not verified from this tree; confidence in parentheses):

- smoltcp: no_std Rust TCP/IP; poll-based, single-threaded, no hardware offload tuning; has Reno/Cubic congestion control and SACK in recent releases, but nowhere near pkg/tcpip's completeness (RACK, conntrack, nftables, multi-netns) (moderate).
- Asterinas (Ant Group, "framekernel", Linux-ABI-compatible OS kernel in Rust; runs as a guest kernel, not a user-space sentry) (moderate-high). Closest to "Linux ABI in Rust" but you boot it in a VM; potentially a lighter guest than Linux for visor. Others: Starry/ArceOS (Rust, Linux-app compat), Kerla, Maestro (hobby-grade Linux-compat kernels), Redox (own ABI), Theseus (research) (moderate).
- QuarkContainer / Quark (Rust, gVisor-inspired: Qkernel guest-ring0 + QVisor VMM, io_uring based IO, MIT-ish OSS from Alibaba/eBay folk) (moderate: exists and is gVisor-shaped; maturity/compat is low relative to gVisor).
- Occlum (Rust LibOS for SGX with Linux syscall emulation), and Hyperlight/unikernels like Hermit (different goals) (moderate).
- VMM building blocks directly relevant to visor: rust-vmm crates (vm-memory, kvm-ioctls, vm-superio, vhost-user-backend), Firecracker and Cloud Hypervisor (both implement microVM snapshot/restore, Firecracker with diff snapshots via KVM dirty-page logging and UFFD or MAP_PRIVATE file-backed lazy memory loading) (high on existence; moderate on exact flags/format).
- No Rust equivalent of gVisor's compat-tested Sentry exists that I know of (moderate-high confidence).

## 6. What visor should copy from gVisor for full memory+disk snapshots (b)

Because visor is a VMM, gVisor's kernel-object-graph serialization is irrelevant: the guest kernel's state is in guest RAM + vCPU/device state. Copy the PRODUCT design, not the mechanism:

1. Split snapshot files: small device/vCPU state file + page-metadata file + raw uncompressed page file (checkpoint.img / pages_meta.img / pages.img). Uncompressed by default; compression is opt-in because it blocks lazy loading and parallelism (blog "2024: Split the snapshot", compression numbers).
2. Zero-page elision with SEEK_DATA hole skipping so sparse guest RAM costs nothing (pgalloc/save_restore.go:165-186, :584-650). Make it default.
3. Parallel save: device state serialization concurrent with the page dump (kernel.go:911-945). Parallel restore: state || memory.
4. Lazy restore with demand priority: start vCPUs once device state is loaded; fault-in memory behind. gVisor builds this in its own mm layer; visor cannot, so use mmap(MAP_PRIVATE) of the pages file (kernel demand-pages, CoW sharing across clones, page cache warm = their 71 ms case) or userfaultfd with a priority loader thread (copy gVisor's priority-queue + background sequential prefetch, pgalloc/save_restore.go:1344-1420). Cap parallel readers (12 beat 128 on 64 cpus, blog). Offer O_DIRECT for single-use restores, page cache for fan-out.
5. Beyond gVisor (their own "what's next" list): incremental/diff snapshots using KVM dirty logging, and shared base memory across restored copies (MAP_PRIVATE gives this almost free). These are the two features gVisor does not have and visor can have natively.
6. Disk: gVisor's model is "immutable lower + overlay upper captured with the checkpoint, lower identified by path and must match at restore" with three granularities (full, fs-only, tar). visor equivalent: read-only base image + CoW upper (qcow2/dm-snapshot/reflink file); snapshot = freeze/quiesce guest fs (fsfreeze or virtio-fs sync), then capture the upper layer (reflink copy or sparse-file clone, SEEK_DATA/ FIEMAP), and record base-image identity + metadata validation (their ValidateMetadata: size+mtime, vfs/save_restore.go:163). Support fs-only snapshot separate from memory snapshot (fscheckpoint), restore into a fresh VM.
7. Image identity/compat: record CPU feature set and refuse restore on a host missing features, offer an allow-list annotation to stabilise features across a fleet (kernel.go:1137-1146, checkpoint_restore.md "different CPU features"). Same-binary-only restore is acceptable for gVisor; visor should version the device-state format since it will outlive builds.
8. Clock semantics: define MONOTONIC frozen, BOOTTIME/REALTIME stepped on resume (checkpoint_restore.md "Clocks"); inject via kvmclock/pvclock adjustment and a guest agent.
9. Network semantics: established TCP connections do not survive by default (tcp/endpoint_state.go:44-80); listeners are recreated. Decide visor policy explicitly: reset connections (virtio-net state restored, guest sees link flap) and give the guest agent a "restored" event. gVisor's app-driven `/proc/gvisor/checkpoint` (open, write 1, read -> resume|restore|error) is a good template for an in-guest agent API: workload can trigger a snapshot at a chosen point and learn it was restored (checkpoint_restore.md "Application-Driven").
10. Integrity: per-chunk (<=1 MiB) keyed hash verified before use, fail closed (blog "Integrity checks"); for fan-out restore from untrusted storage.
11. Hooks around save/restore: pre-save/post-restore exec in the guest with timeout (checkpoint.go:81-82) for flushing caches, rotating secrets, reseeding RNG (not in gVisor, but notice they needed it).
12. Remote/object-store images: gVisor isolates the cloud client in a separate "checkpoint gofer" process so HTTP code stays outside the sandbox boundary (runsc/checkpointgofer). Same separation applies for visor's VMM process.

## Bottom line

This was the study's view before the owner's goals (smallest footprint, hosts without KVM, small devices) were weighed. ADR 0001 §3 records why a scoped Rust sentry is still pursued, behind a prototype gate.

- (a) Rewriting gVisor in Rust: the Go runtime costs are real but secondary (scheduler/P hand-off on every trap, GC over a big object graph, ~515 nosplit + 27 linkname + 3 toolchain patches + per-Go-release runtime shims), and the documented performance problems are structural (trap boundary, gofer RPC) or implementation (VFS locking, netstack) and would port unchanged. Expect modest gains on syscall-dense loads; cost 25-50 person-years for a useful subset, 150-300 for parity. It also forfeits the cheap Go-graph C/R. Poor ROI for visor, which already has hardware-virtualized syscalls.
- (b) Snapshots: copy gVisor's file layout, zero-page elision, parallel+lazy restore with priority page-in, uncompressed default, CPU-feature gating, clock/network semantics, and the app-driven trigger; implement lazy restore with MAP_PRIVATE/uffd rather than a custom mm layer; add what gVisor lacks (dirty-log incremental, CoW-shared base memory) since both are natural at the VMM level.
