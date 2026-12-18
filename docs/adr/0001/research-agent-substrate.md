# Research: Agent Substrate

Appendix to [ADR 0001](../0001-rust-sandbox-runtime.md). Read-only study, December 2026.

Tree: github.com/agent-substrate/substrate at 5235b243 (2026-12-18). ~173k lines of non-test, non-generated Go; Rust only in two Envoy dynamic modules. All paths below are relative to that root. Vendor ignored.

## 1. Architecture

### Binaries (cmd/)

| Binary                   | Role                                                                                                                                                                                                                                                                                                                                                                   | Evidence                                                               |
| ------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| ateapi (ate-api-server)  | Control plane gRPC (api/ateapi/v1/ateapi.proto: `Control` ~60 RPCs, plus `WorkerService` at :3688 for atelet->API callbacks). Owns Postgres store, scheduler (cmd/ateapi/internal/scheduling), workflows (cmd/ateapi/internal/controlapi/workflow_*.go), OpenFGA authz embedded                                                                                        | README.md Tour; docs/concepts/architecture.md                          |
| atecontroller            | K8s controller: WorkerPool CRD -> Deployment of worker pods (+ network/egress resources)                                                                                                                                                                                                                                                                               | docs/dev/code-layout.md:74                                             |
| atelet                   | Per-node DaemonSet supervisor. Prepares OCI bundles, fetches sandbox assets, moves snapshots to/from object store via a plugin sidecar, drives the worker pod over gRPC. Implements `Atelet` service (Run, Checkpoint, Restore, PromoteSnapshot, DetachActor, Terminate; internal/proto/ateletpb/atelet.proto:481-534) and `WorkerSupport` (:27-70, called by workers) | cmd/atelet/main.go:849,1006,1651                                       |
| ateworker-gvisor         | In-pod worker (one per worker pod): drives `runsc`                                                                                                                                                                                                                                                                                                                     | cmd/ateworker-gvisor/main.go:680,823,1098                              |
| ateworker-microvm        | In-pod worker: drives stock Cloud Hypervisor (Rust VMM) + stock kata-agent over vsock ttrpc, **no kata shim**, host-merged overlay rootfs over virtio-fs                                                                                                                                                                                                               | cmd/ateworker-microvm/run.go:229-236                                   |
| atenet (router + egress) | Envoy control plane (ext_proc). Router resumes suspended actors on first request, then opens mTLS CONNECT tunnel to worker `atunnel` :8443. Egress gateway does policy + credential injection                                                                                                                                                                          | docs/concepts/architecture.md:407-445; cmd/atenet/README.md            |
| dataplane                | Not a Go binary: Envoy image + two **Rust** dynamic modules (ingress-cache: per-thread actor->worker-IP cache that skips ext_proc; egress-policy listener filter)                                                                                                                                                                                                      | cmd/dataplane/envoy/README.md; .../ingress-cache/README.md             |
| objectstore-plugin       | Sidecar serving `objectstore.v1` gRPC over a unix socket (GCS/S3). Atelet and ateapi never talk to object storage directly                                                                                                                                                                                                                                             | cmd/objectstore-plugin/README.md; api/objectstore/v1/objectstore.proto |
| others                   | ate-idp-server (OIDC discovery for actor JWTs), podcertcontroller (pod cert signer polyfill), credential-provider, ate-setup / ate-bootstrap (installer), kubectl-ate (CLI), benchmarking/*                                                                                                                                                                            | README.md Tour                                                         |

### Transports

gRPC everywhere, protos in api/ (public: ateapi, objectstore, credprovider) and internal/proto/ (ateletpb, ateworkerpb, etc). atelet<->worker is **gRPC over a unix socket, no TLS** (worker: cmd/ateworker-microvm/main.go:225 `net.Listen("unix", sockPath)`; atelet: cmd/atelet/main.go:2477-2495 `unix://` + insecure creds). Worker->atelet callbacks (`WorkerSupport`) authenticate with the pod's K8s PodCertificate mTLS identity. atelet<->ateapi is mTLS gRPC (SPIFFE).

```
client/harness                     K8s API (WorkerPool CRD, SandboxConfig CRD, PodCert/CTB)
  |  gRPC Control                         ^                    |
  v                                       |                    v
+-----------+  Postgres (actor/worker/  +--------------+  creates worker pods
| ateapi    |<-- template/tag state) -->|atecontroller |------------------+
| sched +   |                           +--------------+                  |
| workflows |                                                             |
+-----+-----+                                                             |
      | gRPC (mTLS): Run/Checkpoint/Restore/Terminate     +-------------+  |
      v                                                   | atenet      |  |
+------------------- node ------------------------+       | router+Envoy|  |
| atelet  --unix gRPC-->  ateworker-{gvisor|microvm}  <====mTLS CONNECT====+
|   |  ^                    (worker pod)          |  (:8443 atunnel, in-worker)
|   |  +--WorkerSupport (register, epoch, suspend-req, crash report)
|   | unix gRPC objectstore.v1                    |
|   v                                             |   router -> ateapi.ResumeActor (gRPC)
| objectstore-plugin sidecar --> GCS / S3 (rustfs on kind)
+-------------------------------------------------+
  actor = runsc sandbox  OR  Cloud Hypervisor microVM (kata guest + kata-agent)
```

## 2. Lifecycle and "auto management"

State machine (docs/concepts/architecture.md:466-476): SUSPENDED -> RESUMING -> RUNNING -> SUSPENDING -> SUSPENDED; also CRASHED (revert required, `RevertActor`), DELETE.

- **Create**: record in Postgres as SUSPENDED, pointing at the template's golden snapshot (v0) (docs/concepts/architecture.md:494-504). Golden snapshot is built by the template controller: boot, wait for wakeup probe + 20s warmup (skipped if all containers have probes), suspend, tag it (docs/reference/api-guide.md:~703-712).
- **Schedule**: `Schedule()` at cmd/ateapi/internal/scheduling/scheduling.go:~163: filter workers (selectors, sandbox class, runtime compat, fidelity, room) -> **power-of-two-choices** on lower load. Prefer the node holding the actor's local snapshot (`PreferredNode`, scheduling.go:~58-61, filter at ~191). Worker capacity comes from the pod downward API (internal/workercapacity: just file names), sized by internal/sizing (declared limits -> vCPUs/guest RAM). Workers host many actors: `--max-actors` defaults to 1000 (cmd/ateworker-microvm/main.go:87) and the gVisor worker refuses past it with ResourceExhausted (cmd/ateworker-gvisor/hosted.go:80). The proto comment on GetActiveWorkloadStats that says "one actor at a time today" (ateworker.proto:707) is stale.
- **Resume** workflow, step functions with ensure/idempotent pattern (cmd/ateapi/internal/controlapi/workflow_resume.go): LoadActor -> CreateVolumes -> AssignWorker (retry loop ~0.5-1s, :361-363) -> AttachVolumes -> CallAteletRestore -> FinalizeRunning. State in Postgres with version/uid preconditions; per-actor locks via internal/actorlock (worker side: serializes lifecycle RPCs, cmd/ateworker-microvm/checkpoint.go:~85) and in-flight tracking for graceful shutdown.
- **Request parking**: router retries ResumeActor on RESOURCE_EXHAUSTED/UNAVAILABLE up to `--parked-request-budget` (5s) instead of 503 (docs/concepts/request-parking.md). This is how oversubscription is made tolerable.
- **Wakeup probe**: internal/wakeupprobe polls the container HTTP endpoint at 1ms interval, 250ms per-request timeout, from inside the worker; ResumeActor blocks until 200 or `timeoutSeconds` (default 30s) then actor goes CRASHED (docs/reference/api-guide.md:440-443; internal/wakeupprobe/wakeupprobe.go:~36-40).
- **Suspend**: MarkSuspending -> CallAteletSuspend -> detach volumes -> FinalizeSuspended (workflow_suspend.go:78-340). Sync vs async durability: async (default) returns once the checkpoint is on node disk; atelet uploads in background after `--snapshot-upload-delay` (5 min), deletes local copy after `--snapshot-detach-delay` (30 min). Until detach, actor is pinned to that node and resumes from local files with no download (architecture.md:497-520; api-guide.md:735-740; cmd/atelet/main.go:1775-1790 `directLocal`).
- **WHAT TRIGGERS SUSPEND: nothing in this tree does it automatically.** There is no idle timer, LRU, or capacity-eviction policy in ateapi/atelet/atenet. Evidence: grep for idle/ttl/inactivity in cmd internal pkg finds nothing relevant; docs/reference/api-guide.md:~790 says "Substrate does not suspend the actor for you. Whatever drives the actor, usually its harness, has to call SuspendActor"; architecture.md "Phase 3: Hibernation: Triggered by an explicit SuspendActor call"; the demos suspend manually or from a harness (demos/claude-code-multiplex/ui/server.go:281-329 `reconcileAgents` does the idle suspend itself). The quickstart sentence "When the actor becomes idle, Substrate checkpoints..." (docs/get-started/quickstart.md:98) is not backed by code here. A worker->atelet->ateapi `RequestActorSuspend` path exists (ateletpb WorkerSupport:59, cmd/ateapi/internal/workerservice/suspend.go:35, cmd/atelet/workersupport.go:285, and a client in internal/ateworker/suspend/suspend.go) but **nothing imports internal/ateworker/suspend** (grep: zero importers), so it is plumbing for a future idleness detector inside the worker.
- **Resume trigger**: inbound request at atenet router (ext_proc -> ateapi.ResumeActor), or explicit API call.
- **Eviction**: only worker-pod eviction (rollout, drain, spot reclaim). SIGTERM to actors; 30 min budget; harness must suspend them synchronously or they go CRASHED (api-guide.md:~775-795).
- **Crash handling**: worker reports `ReportActorCrashed`; control plane marks CRASHED; `RevertActor` goes back to last durable snapshot.
- **Fencing**: worker epochs (AcquireWorkerEpoch / RegisterWorker) and API-assigned `activation_uid` bound into every Run/Restore so stale workers can't serve.

## 3. Snapshot mechanics

Fidelity ladder in the contract (ateworker.proto:455-468): VOLUMES < ROOTFS < MEMORY (default). Non-MEMORY fidelities discard the guest/sandbox and cold-boot on restore.

### (a) gVisor

- Checkpoint: `runsc checkpoint -image-path <dir> [-fs-checkpoint-paths ...]` (cmd/ateworker-gvisor/runsc.go:183-191). Rootfs overlay and durable dirs are saved as separate fs bundles: `runsc fscheckpoint` and the `fs/` and `rootfs/` subdirs (fscheckpoint.go:30-60; main.go:901-975). Output files: checkpoint.img + page files (main.go:1028 comment).
- Restore: `runsc restore -bundle -image-path -pid-file`, with `-background -detach` set in cmd/ateworker-gvisor/kodata/internal_flags.json. `-background` means page loading continues after the sandbox starts, and the worker later waits for it (`cmdWaitRestore`, runsc.go:347; ckptcgroup.go:40-45,250). So this is background (post-start) page loading from local files, **not** userfaultfd.
- Global flags: `--allow-suid --host-settings=ignore`, create/restore `--cpu-num-from-quota`, start `-allow-connected-on-save` (needed for network resume bug; architecture.md:394). No compression or direct-IO flag is set by the worker, so runsc defaults apply (not verified which).
- Needs a recent runsc (20261026.0 pinned, fetched from gs://gvisor, manifests/ate-install/sandboxconfig-gvisor.yaml:36-54).
- Memory-pressure engineering: checkpoint runs in a sibling cgroup with memory.max=max so page cache from writing pages.img doesn't evict the sentry (ckptcgroup.go:30-45).

### (b) microVM (Cloud Hypervisor via its REST API on a unix socket; cmd/ateworker-microvm/internal/ch/*)

- Checkpoint (checkpoint.go:CheckpointWorkload, ~line 55-250): WaitReady -> tunnel.Deactivate -> `vm.pause` -> `vm.snapshot file://<dir>` producing config.json + state.json + sparse `memory-ranges`, plus a `base-id` file; concurrently tars durable-dir volumes and the rootfs upper (errgroup, :190-236); then tears down VMM+virtiofsd. Rootfs is host-backed (overlay of RO OCI lower + disk upper over virtio-fs), so rootfs state is NOT in guest RAM and ships as tars. The RO lower is never shipped; it is rebuilt from the OCI image on restore.
- Restore (restore.go:226-440): rewrite config.json socket paths, untar uppers in background overlapped with bundle prep, remount overlays, start virtiofsd, rebuild tap (fresh net FDs passed via SCM_RIGHTS on the API socket, ch/restorefds.go:~100-150), relaunch CH, `vm.restore` with `memory_restore_mode`, `vm.resume`, reseed guest CRNG (reseed.go), guest clock fix (ch/guestclock.go), then wakeup probe.
- Memory restore modes (restore.go:53-71; ch/prefault.go): `OnDemand` = userfaultfd demand paging done **inside Cloud Hypervisor** (Rust); `Copy` = eager read of populated extents. **The shipped CH is v53.1** (manifests/ate-install/sandboxconfig-microvm.yaml.tmpl:46-49) and CH >= 53.0.0 background-prefaults every page under OnDemand and starves the guest (prefault.go:30-60: `prefaultingSince = {53,0,0}`, `prefaultingUntil = {0,0,0}` i.e. no fix known). So `restoreMemMode` returns **Eager (Copy)** on the default runtime. OnDemand (16 MiB vs 158 MiB idle footprint on the counter demo, restore.go:53-57) is only used on CH < 53.
- OnDemand snapshots are sparse deltas; checkpoint overlays them onto the restore source to make a complete image (`MergeDeltaIntoBase`, ch/merge.go:108-160; Eager is self-contained, no merge, checkpoint.go:~300). Merge cost reported: ~1140ms->~115ms after unlink-then-rename trick, and the in-place variant avoids ~0.8s copy for ~150 MiB of a 2 GiB guest (merge.go:84-110).
- Sandbox assets: CH, virtiofsd, kata guest kernel (vmlinux), guest rootfs.img; fetched by atelet into a content-addressed node cache and hard-linked per actor (docs/concepts/sandbox-asset-cache.md; docs/dev/microvm-local.md:20-35).

### Storage and transfer (shared by both)

- Stored in object storage (GCS or S3; rustfs on kind) via objectstore-plugin. Layout is `<snapshot_location>/atespaces/...`; a manifest is uploaded last for commit ordering (objectstore.proto:19-34). Not incremental across suspends: each snapshot is a full set of files (for a MEMORY microVM, a full `memory-ranges` of populated extents). Dedup only by tag/golden sharing (immutable tag snapshots are cached on node, hard-linked into per-actor restore dirs: cmd/atelet/snapshotcache.go:15-30, 123-168).
- **Sparse + compressed**: pkg/objectstorage/sparsezstd.go: custom format `ATESPRSE` v2; SEEK_DATA/SEEK_HOLE to find populated extents; only extents go through zstd (holes never read). Upload is parallel: up to 12 range-parallel parts composed server-side (GCS compose), ~64 MiB target per part, per-part compression (gcssparse.go, sparseparts.go:~15-40; parzstd.go: 8 MiB independent zstd frames across cores). Measured (comments, GKE node): 1 stream 87 MB/s, 8 streams 518 MB/s, 12 streams 622 MB/s; a 541 MB actor took 1.78s with a single-compressor pipeline.
- Download: parallel ranged GETs (gcsranged.go, rangedget.go, s3ranged.go), then **single-threaded zstd decode** into a sparse file (`zstd.WithDecoderConcurrency(1)`, sparsezstd.go:~150). The download completes **before** worker.RestoreWorkload is called; there is no remote lazy paging or streamed restore. Page-level laziness exists only locally (CH OnDemand on old CH, runsc -background).
- Local fast path: if the node still has the latest local snapshot, no download at all (`readLocalSnapshot`/`directLocal`, atelet main.go:1775-1790).
- Page-cache management is a first-class concern: snapshotcache.StartWriteback / eviction by cachestat+fadvise (internal/snapshotcache/snapshotcache.go), memory "borrow" accounting so a checkpoint's page cache can't OOM the pod (internal/ateworker/memborrow, microvm checkpoint.go:~262-330).

## 4. The worker contract (the seam for a Rust visor backend)

### Service `substrate.ateworker.Worker` (internal/proto/ateworkerpb/ateworker.proto:34-106), gRPC on a unix socket `nodepath.WorkerSocketPath(podUID)`

1. `RunWorkload(RunWorkloadRequest)`: cold-boot a new workload (one or more containers). Request carries atespace/actor name/uid, `WorkloadSpec` (containers, mounts, wakeup probe), `runtime_asset_paths` map (names "cloud-hypervisor","virtiofsd","kata-kernel","kata-image" for microvm; runsc_path for gVisor), egress gateway, resources, `ActorDirs`, `activation_uid`. Returns worker_epoch. (:195-258, :448)
2. `CheckpointWorkload(req)`: snapshot at requested fidelity into `actor_dirs.checkpoint_dir`, then reset the worker to blank. Returns `snapshot_files` (relative names atelet ships verbatim), `data_snapshot_files` (the subset that alone restores at VOLUMES fidelity), and opaque `SnapshotCapabilities.required` tokens (:470-525). The format is private to each runtime; the control plane/atelet treat it as an opaque file list.
3. `RestoreWorkload(req)`: restore from `actor_dirs.restore_dir` at a given fidelity; `preserve_restore_dir` (don't mutate, it's a node-cached shared snapshot); optional egress; resources used only for non-MEMORY restores (:527-600).
4. `GetWorkloadStats(actor_uid)`: verified read, NOT_FOUND vs FAILED_PRECONDITION semantics, lock-free.
5. `GetActiveWorkloadStats()`: discovery read, latest sample per actor.
6. `TerminateWorkload(req)`: stop and clean up (processes, net, overlays).
   Stats sample fields: memory current/peak/working_set, cpu_usec, source = CGROUP or GUEST_AGENT, epoch (:604-700).

### Callback service `WorkerSupport` served by atelet (ateletpb/atelet.proto:27-70): MintActorCertificate (atunnel cert), AcquireWorkerEpoch -> RegisterWorker (pod IPs + capacity + sandbox_classes) -> SetWorkerSandboxRuntimes, RequestActorSuspend, GetActorEgressPolicy, ReportActorCrashed. Implemented in Go by internal/ateworker/register (register.go, crash.go, watch.go).

### What a non-Go worker must also reimplement (not just the 6 RPCs)

The Go worker binaries lean on shared Go libs that are NOT part of the proto contract:

- internal/ateworker/actornet (netns + veth + tap per actor, DNS/etc files), internal/atunnel (the in-worker mTLS ingress listener on :8443 and egress tunnel to atenet-egress; `atunnel.Start` at ateworker-microvm main.go:252), internal/ateworker/cgroup (leaf cgroups, memory.high, memory watch/guard), internal/ateworker/memborrow, phaselog, pid1, register, internal/wakeupprobe, internal/sizing, internal/ocispec, internal/imagecache (OCI unpack; atelet pre-builds bundles under `oci_bundle_dir`).
- Worker-side config contract: asset paths only under `sandbox_assets_dir` (rejected otherwise), `/run/worker-capacity/{cpu_millicores,memory_bytes}` capacity files, `--pod-uid`, `--pod-ips`, readiness :8080, OTLP relay socket, worker-epoch fencing, actor lifecycle locking, "checkpoint allowed during pod shutdown".
- Request validation lives in internal/ateworkervalidation (generated declarative validators). It is NOT a conformance suite. There is no published worker conformance test kit; behavior is defined by the two Go implementations plus cmd/*/fidelity_test.go, restore_linux_test.go, lifecycle tests and e2e (internal/e2e).
- Sandbox class registration is via a `SandboxConfig` CRD + class names `gvisor`/`microvm` (pkg/sandboxclass, internal/sandboxruntimes). A new runtime needs a new class value (a visor class would need an API/CRD enum change and a validation/capabilities change in cmd/ateapi/internal/capabilities + scheduling), not just a new binary. Check pkg/sandboxclass/sandboxclass.go before committing to the plan.
- Doc comments still say "gVisor (or, in the future microVM)" (ateworker.proto:20), so the interface was drawn around gVisor first; microVM was retrofitted via `runtime_asset_paths` and `SnapshotCapabilities`.

## 5. Performance

### Claims (docs, unverified in-tree)

- README.md:29, docs/concepts/architecture.md:11: resume < 500 ms, > 500 activations/s, "10x higher density than standard containers", "10x-30x oversubscription" (README:51-55). North-star targets (architecture.md:97-110): activation 100 ms p95, 1000 wakeups/s per cluster, 1B actors.
- No latency numbers, histograms or result files are committed: benchmarking/ has harnesses (locust/glutton/boomer, phase_report.py, docs/guides/benchmarking.md, docs/dev/suspend-resume-phase-breakdown.md) but no results. The SLO sample rules cover availability only (docs/guides/slos-and-alerts.md:187). Treat the 500 ms / 100 ms figures as unproven for MEMORY microVM restores of GiB-sized guests.

### Measured figures that appear in code comments (GKE unless noted)

- Restore download of a memory snapshot "~0.5 s warm" with the OCI unpack on a cold node "~2.5 s"; the two are run concurrently to hide the shorter (cmd/atelet/main.go:1810-1818).
- microVM cold boot, host launch -> kata-agent accepts ttrpc: 1.24 s -> 0.39 s on GKE amd64 after moving the guest console from emulated UART to virtio-console; 21.6 s -> 1.9 s on nested-virt arm64 kind (run.go:780-790). Agent dial wait after boot ~1.37 s measured, poll tuned to 20 ms interval (run.go:944-955).
- Upload throughput (see section 3) and parallelism limits: 12 streams max, 0.25 s fixed cost per part (sparseparts.go).
- Merge-on-suspend: 0.8 s / 1.14 s costs that were engineered down to ~115 ms (merge.go).
- Idle guest footprint after restore: 16 MiB (OnDemand) vs 158 MiB (eager) on counter demo (restore.go:53-57).

### Where the time goes (from the phase taxonomy, which is the authoritative list)

- Restore phases (atelet): volume_mount, manifest_fetch, sandbox_assets, download, oci_unpack, worker_restore, total (cmd/atelet/main.go:1690-1700). Inside worker_restore (microVM): prep, bundles, upper_join, lowers, tap, vmm_launch, vm_restore, resume, wakeup_probe (cmd/ateworker-microvm/phaselog.go:30-42). Suspend: prep, pause, snapshot, durable_dir, rootfs_upper, teardown (concurrent middle three).
- Structurally: network I/O (object store), disk writeback/page cache, and the VMM/guest dominate. Go does only orchestration around those: file renames/hard links, REST calls to CH over a unix socket, tar of host-backed dirs, and zstd (via klauspost, Go).
- Possible Go-side CPU hot spots (code-level inference, not measured): single-threaded zstd decode on restore (`WithDecoderConcurrency(1)`); per-actor tar of rootfs upper and durable dirs; parallel zstd on upload takes multiple cores (parzstd.go says one core was a bottleneck at ~190 MB/s). These are library-bound (zstd/tar), and a Rust port would gain at best what a faster zstd or parallel frame decode gives. Parallel decode is possible in Go too if frames are independent (they are on upload, parzstd.go) - the reader just doesn't use it.
- Control plane: all state in Postgres; docs/dev/cloud-sql-scaling-guide.md says the store "becomes I/O-bound" at large actor counts and sizes by connections ≈ QPS x latency (10k req/s x 6 ms ≈ 60 conns). Scheduler is O(workers) scan with sync.Pool buffers and p2c (scheduling.go:~163-250), already allocation-conscious. The authors put the only hot-path Rust in the Envoy ingress cache (skips ext_proc for repeat requests, 5 s TTL, preview gate `IngressCache`, default OFF), which is the per-request path where Go ext_proc cost would matter.
- Verdict (moderate confidence): the Go control plane is not the plausible bottleneck for resume latency. It is a thin RPC/Postgres orchestrator around I/O and VMM time. The dominant costs are snapshot transfer + page-cache writeback + guest boot/restore (Cloud Hypervisor, already Rust). A Rust rewrite of ateapi/atelet buys little. The only places where Rust could matter: (1) the hot ingress path (already Rust in Envoy), (2) per-node snapshot encode/decode and tar (CPU-bound, but libs dominate), (3) a VMM that does true lazy restore (uffd with remote page source) - which Substrate currently cannot use because CH v53 prefaults.

## 6. Hard dependencies and minimum footprint

- **Kubernetes: yes, hard.** K8s >= 1.36 with PodCertificateRequest + ClusterTrustBundle APIs (beta/off by default on 1.36; hack/create-kind-cluster.sh enables them), node Linux >= 6.7 (overlayfs `lowerdir+`) (docs/guides/operator-install.md:16-42). WorkerPool and SandboxConfig are CRDs; workers are K8s pods; atelet reads pod informers; node identity via projected pod certs.
- **Postgres: yes, hard.** cmd/ateapi/internal/store is a single Postgres impl (atepg) behind `store.Interface`; dockerenv is test scaffolding. Cert-auth to Postgres via the pod-cert signer (docs/guides/postgres.md). Also embedded OpenFGA uses the same pool. No SQLite/in-memory production store.
- **Object store: yes for durability**; GCS or S3-compatible via plugin. Kind uses `rustfs` (manifests/ate-install/kind/rustfs.yaml). Without it, snapshots can't leave a node (async mode keeps local copy only until detach). Sandbox assets (microvm kernel/VMM) also come from the object store.
- Other: Envoy for ingress/egress, OTel collector (kind overlay), cert pipeline (podcertcontroller), `/dev/kvm` for microvm (nested ok), Docker + kind + a local registry for the dev path, `ko` for image builds.
- **Minimum single-host footprint**: Linux host with Docker running a kind cluster (K8s 1.36 with feature gates), in-cluster postgres + rustfs + otel + ate-system pods; `hack/create-kind-cluster.sh` then `go run ./cmd/ate-setup deploy ate-system ...` (README.md:Quickstart). Roughly 9 control/data components before the first actor. There is no non-Kubernetes single-binary mode, and no way to run the worker without atelet + ateapi + Postgres. gVisor path needs no KVM; microVM path needs /dev/kvm (docs/dev/microvm-local.md:36-60). Also: a host running >1000 sandboxes needs larger ARP/neigh gc_thresh (README.md:quickstart note).

## Implications for visor (my assessment, with confidence)

1. **Replace vs extend**: extend, as a third sandbox class, is the only path that does not mean forking Substrate. The worker seam is clean at the RPC level (6 RPCs + WorkerSupport callbacks) and snapshot files are opaque to the control plane. Moderate-high confidence.
2. **Cost of a visor worker is NOT just the 6 RPCs**: atunnel (in-worker mTLS ingress/egress with SPIFFE certs from atelet), actornet (netns/veth/tap), cgroup memory accounting + page-cache borrowing, wakeup probe, epoch fencing and crash reporting are Go libraries currently shared via internal/ (not importable outside the module, and not a defined protocol). A Rust worker must reimplement or sidecar them. Expect the plumbing to be a larger piece of work than the VMM glue. High confidence on the observation, low on effort sizing.
3. **Class plumbing**: sandbox classes are a closed set (`gvisor`, `microvm`) in the CRD, validators and scheduler; adding `visor` needs upstream changes or a fork. (Check pkg/sandboxclass and api/infra/k8s/ate/v1 before committing.)
4. **Where visor could really win**: (a) CH v53 prefault regression forces eager `Copy` restore on the shipped default; a VMM with working uffd lazy restore from a node-local file would recover the OnDemand benefit (16 vs 158 MiB footprint, faster time-to-first-byte on large guests); (b) true remote-lazy restore (page-fault to object store/ranged reads) would remove the download-before-restore barrier, which Substrate does not have at all today; (c) incremental/dirty-page-only snapshots (Substrate ships full populated extents every suspend, and merges OnDemand deltas into a full image); (d) snapshot-format ownership (zstd frames parallel-decodable, extent index) so restore isn't bound by `WithDecoderConcurrency(1)`.
5. **Where a Rust rewrite would not pay**: ateapi, atelet orchestration, scheduler, Postgres workflows. They are I/O-bound; the authors already moved the only per-request hot path to Rust in Envoy. Rewriting them is a cost with no latency return. Moderate confidence (no profile in-tree).
6. **Do not rely on its numbers**: the 500 ms / 100 ms claims have no committed measurements; running benchmarking/analysis/phase_report.py on a kind+KVM box is the way to get real phase percentiles before betting a design on them.
7. **Auto-management gap = opportunity, not a feature to inherit**: there's no idle-detect/evict policy. If visor wants "auto" suspend it must come from a harness or from the unused `RequestActorSuspend` path.
