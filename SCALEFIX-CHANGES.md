# kubevirt-redfish at scale: every change in this fork, and how to upstream it

This repository is a fork of [kubevirt/redfish-controller](https://github.com/kubevirt/redfish-controller).
`main` is upstream `main` (`b69d355`, after upstream merged #30 on 2026-11-27 and #25, #38 and #39 on 2026-12-08)
with the two still-open upstream PRs (#41, #42) merged in, each as a merge commit of its PR branch, plus the
fork-only files marked **no** in the table below. Nothing else differs.

| On `main` | Upstream PR? | Change |
|-----------|--------------|--------|
| Merge of `fix-worker-stop` | [#29](https://github.com/kubevirt/redfish-controller/pull/29), merged upstream 2026-11-12 | `Worker.Stop` no longer blocks forever, so shutdown no longer waits for SIGKILL |
| Merge of `client-go-rate-limits` | [#30](https://github.com/kubevirt/redfish-controller/pull/30), merged upstream 2026-11-27 | Change 1: configurable client-go rate limit, default unchanged at 5/10 |
| Merge of `task-worker-pool` | [#31](https://github.com/kubevirt/redfish-controller/pull/31), merged upstream 2026-11-12 | Changes 2 + 4: round-robin worker selection, `server.workers` |
| Merge of `vm-informer-cache` | [#32](https://github.com/kubevirt/redfish-controller/pull/32), merged upstream 2026-11-12 | Change 3: informer cache for VM/VMI reads |
| Merge of `fix-vm-write-race` | [#33](https://github.com/kubevirt/redfish-controller/pull/33), merged upstream 2026-11-12 | Change 5: serialized, version-checked VM updates, so a concurrent insert and boot override cannot drop the `cdrom0` disk |
| Merge of `fix-insert-power-race` | [#36](https://github.com/kubevirt/redfish-controller/pull/36), merged upstream 2026-11-12 | Change 6: `InsertMedia` marks the VM before answering, so a Power On that arrives before the import job has run is deferred instead of starting the VM on an empty CD-ROM |
| Merge of `fix-power-off-while-importing` | [#37](https://github.com/kubevirt/redfish-controller/pull/37), merged upstream 2026-11-12 | Change 7: `ForceOff`/`GracefulShutdown` are never deferred by a pending import and withdraw a deferred power-on |
| Merge of `fix-log-iso-url` | [#38](https://github.com/kubevirt/redfish-controller/pull/38), merged upstream 2026-12-08 | Change 8: the image URL (which carries the image service token) is redacted in every log line |
| Merge of `fix-failed-import-power-on` | [#39](https://github.com/kubevirt/redfish-controller/pull/39), merged upstream 2026-12-08 | Change 9: a failed import drops the deferred power-on, reads as not inserted and lets the next insert import again |
| Merge of `feature/system-memory-processors-storage-nics` | [#25](https://github.com/kubevirt/redfish-controller/pull/25), merged upstream 2026-12-08 | Serves Memory, Processors, Storage (with drives) and EthernetInterfaces for each System, read from the running VMI first and the VM spec when stopped; `ComputerSystem.Memory` becomes a link and the total moves to `MemorySummary` |
| Merge of `system-identity-fields` | [#41](https://github.com/kubevirt/redfish-controller/pull/41) | Change 10: `ComputerSystem` reports `SerialNumber`, `UUID`, `Manufacturer` and `Model` from the VM's firmware and machine type |
| Merge of `system-node-name` | [#42](https://github.com/kubevirt/redfish-controller/pull/42) | Change 11: `ComputerSystem.Oem.KubeVirt.NodeName` is the node a running VM is scheduled on, for a chassis that sets `expose_node_name: true` |
| Fork-only | **no** | `.github/workflows/scalefix-image.yml` and the `Dockerfile`'s `VERSION`/`GIT_COMMIT`/`BUILD_DATE` build args: every push to `main` is a versioned release (see "Versioning") |
| Fork-only | **no** | This file |

Because the PR branches are merged as they are, `main` keeps up with upstream by merging
`upstream/main`; once a PR is merged upstream, its commit is already here. If a PR branch
changes during review, merge that branch into `main` again. #41 and #42 are each one commit
directly on upstream `b69d355`. They conflict with each other in `server.go`, `README.md` and
`system_devices_test.go`, resolved by keeping both (see the merge commit of #42 on `main`): the
boot `PATCH` response is #41's `buildComputerSystem`, which carries #42's `withNodeName`, and the
test file keeps both `TestSystemIdentity` and `TestSystemNodeName` (plus #42's `slices` import).
Never build a PR from `git diff upstream/main..main`: that diff also carries the fork-only files
and the other PR.

On 2026-12-13 `main` was rebuilt this way from upstream `b69d355`, because the previous `main`
(`77ac5f1`) carried the pre-merge heads of #30, #38, #39 and #25 and older copies of #41 and #42.
The rebuild is a commit whose tree is the fresh build and whose parents are the old `main` and
the fresh build, so the push is a fast-forward and the earlier release tags stay reachable.

Until 2026-10-22 `main` was upstream `b40c637` plus the fork's own commits (`484d07d`,
`f878015`, `fe33538`, `c7c59a7`, ...), which predated upstream #26 and #27. That history was
replaced by the layout above; it is kept on the branch `main-pre-rebuild`.

`main` is the only working branch of this fork, and each push to it is a release (below).

## Versioning

Since 2026-11-09 every push to `main` gets a version (`.github/workflows/scalefix-image.yml`):

- **The version** is `v1.0.0` for the first release (the repo had no tags; it is `main` at
  `139404d` plus the commit that added this versioning). After that it is the next semver from the Conventional Commit
  subjects since the previous `v*` tag: a `!` before the colon (`feat!:`) is a major bump,
  `feat:` a minor one, anything else a patch, including `docs:`, `ci:` and a
  `Merge upstream PR #N ...` subject. Write the subject so the bump is right.
- **The tag** `vX.Y.Z` is annotated, and a GitHub release lists the first-parent subjects since
  the previous tag, so a merged upstream PR appears as one line.
- **The image** `ghcr.io/team-redbull/kubevirt-redfish` is tagged `X.Y.Z`, `X.Y`, `X`,
  `sha-<full commit>`, plus two floating tags that move with every release and must never be
  deployed: `latest` (docker/metadata-action adds it to every semver release) and
  `main-scalefix` (kept so old consumers do not break). The binary reports the version, commit and build date with
  `kubevirt-redfish -version` (also `oc exec deploy/kubevirt-redfish -- ./kubevirt-redfish -version`
  in a running pod); `-help` names it too. The startup log does not.
- **Deploy** by pinning `X.Y.Z`: redbull-platform `gitops/charts/kubevirt-redfish`
  (`image.tag`, `appVersion`). This is a manual commit on purpose: the facade drives VM power
  and VirtualMedia for the provisioning workflows, so a release does not roll out by itself.
- **A re-run** (`workflow_dispatch`, or a retried job) of an already released commit keeps its
  version and rebuilds the same tags. A computed version that is not newer than the last tag,
  or that already exists on another commit, fails the run.

Versions are the fork's own: upstream `kubevirt/redfish-controller` has no tags. Never push
upstream's tags into this repo (`git push --tags` after `git fetch upstream --tags`); a future
upstream `vX.Y.Z` could collide.

History: the changes were first written against upstream's `kubevirt-1.8-tp` branch
(commit `44a671e`, the source of the Red Hat `kubevirt-redfish-rhel9:v4.22` image) on a
branch `kubevirt-1.8-tp-scalefix`, which has since been deleted. Its images remain in
GHCR as `:v4.22-scalefix` and `:sha-f1183ac418e090d255011e634ff82a0419546519`.

## The problem being solved

With about 15 BareMetalHosts provisioning at the same time, Redfish requests took
10-35 seconds. Ironic's set-boot-device `PATCH` ran past the OpenShift route's 30-second
timeout, got a 504, and inspection looped forever.

Two causes:

1. **Every Redfish request fans out into several Kubernetes API calls, and they all
   queue behind one small rate limiter.** The controller used client-go's default of
   5 requests/second, burst 10, a default sized for `kubectl`, not a server. A
   `GET /Systems/{id}` is 6 API calls (one to resolve the system name, then VM ×4 and
   VMI ×1), a boot-device `PATCH` is 12, and Ironic polls every host. With N hosts in
   flight the slowest request waits about `12 × N / 5` seconds: at 15 hosts, ~36s.
2. **The background task dispatcher always picked the first worker**, so jobs that
   should run in parallel ran one after another on worker 1.

## Change 1: configurable client-go rate limit

The fork does **not** raise the limit by default; it makes it configurable so an
operator can raise it for a large deployment. (An earlier version of the fork hardcoded
100/200; review moved the default back to client-go's own.)

- `pkg/config/config.go`: `KubeVirtConfig` gains `QPS float32` and `Burst int`
  (`kubevirt.qps`, `kubevirt.burst`). Unset keys default to client-go's `rest.DefaultQPS` (5)
  and `rest.DefaultBurst` (10), so leaving them unset changes nothing. Zero is left as zero
  and the client falls back to client-go's defaults; negatives are rejected by validation.
  The client is built once at startup, so unlike the hot-reloaded parts of the config a
  change here needs a pod restart.
- Environment variables need no extra code: viper already maps `KUBEVIRT_REDFISH_*`,
  so `KUBEVIRT_REDFISH_KUBEVIRT_QPS` / `KUBEVIRT_REDFISH_KUBEVIRT_BURST` override the
  file. This is the same mechanism every other setting uses, which is why it is
  preferred over a separate flag or a new env-only variable.
- `pkg/kubevirt/client.go`: `NewClient` calls the pure helper `kubeClientRateLimits`,
  which reads the values through a small interface, `GetKubeClientRateLimits()`, the
  same way the client already reads `GetDataVolumeConfig()`. Without a config, or for
  a field left at zero, client-go's defaults apply. The value in use is logged at
  startup: `Kubernetes client rate limits: qps=... burst=...`.
- Helm: `kubevirt.qps` / `kubevirt.burst` in `values.yaml` default to `0`, which leaves
  them out of the rendered `config.yaml`; set them in values, or set the env vars via
  `deployment.container.env`. `values-example.yaml` shows 100/200 for a large
  deployment.

**Values for many concurrent BMHs.** With N hosts in flight the slowest request waits
about `12 × N / qps` seconds, so 5/10 saturates at ~15 BMHs. 100/200 was what fixed
the original problem, and it is safe for the API server: 100 requests/second at ~20 ms
each is about two concurrent requests, against an OpenShift API server that allows
thousands in flight. `client-side throttling` in the log means
the limit is too low for the load. For example:

```yaml
kubevirt:
  qps: 100
  burst: 200
```

or `KUBEVIRT_REDFISH_KUBEVIRT_QPS=100` / `KUBEVIRT_REDFISH_KUBEVIRT_BURST=200`.

## Change 2: round-robin worker selection

`pkg/server/task_manager.go`, `getAvailableWorker`: an atomic counter picks a different
starting worker for each job, then scans forward for one with capacity. Before, the scan
always started at worker 1, which has 10 queue slots, so every job landed there.

## Change 3: an in-memory cache for VM and VMI reads

The largest change: `pkg/kubevirt/cache.go` (new, plain client-go informers) and small edits in
`client.go` and `server.go`.

**What it does.** For every namespace in the chassis config the client keeps a
Kubernetes informer (a watch plus a local copy) of VirtualMachines and one of
VirtualMachineInstances, with `managedFields` stripped. Read-only lookups read the local
copy instead of calling the API server: power state, boot options, CPU, memory, storage,
network, virtual media state, the Systems/Chassis/Managers collections, and the lookup in
`resolveSystemVMandCheckAccess` that runs on every request. The informers start and stop
with the existing watchers (`RestartWatchers` / `Close`) and are rebuilt on config reload.

**Effect, cache warm:**

| Redfish request                     | API calls before | after |
|-------------------------------------|------------------|-------|
| `GET /Systems/{id}`                 | 6                | 0     |
| Boot-device `PATCH /Systems/{id}`   | 12               | 6     |
| Ironic's power poll of a stopped VM | 6                | 0     |

**The three rules that keep cached reads correct** (all in `cache.go`):

- *Anything that reads a VM in order to change it does not use the cache.*
  `SetBootOrder`, `SetBootOnce`, virtual media insert/eject, power actions and the import
  labels still read live, exactly as before. A patch computed from a stale copy could
  overwrite a field written a moment earlier, for example the `cdrom0` disk an insert
  just added. `GetVM` / `GetVMI` are unchanged; the cached variants are `getVMForRead` /
  `getVMIForRead` (exported as `GetVMForRead` for the server package).
- *The cache is either fully trusted or not used.* Until an informer finishes its first
  list, reads for that namespace go to the API server. After that its answer is final,
  including "not found". The alternative, a GET on every miss, would cost a GET on every
  power poll of a stopped VM (which has no VMI), the normal state of a host during
  inspection.
- *A read that builds the response to our own write goes live.* The boot-device `PATCH`
  handler writes the VM and then reads it back for its response body; that read uses
  `GetVMBootOptionsLive`, so it never returns the pre-write boot options. No other write
  path reads through a cached getter.

  (The first revision of #32 instead wrapped the dynamic client in a write tracker that
  bypassed the cache after each of this process's writes until the informer caught up.
  Review asked for less machinery, and the revision `bd12d08` removed it; the fork's
  `main` merged that revision on 2026-10-25.)

**What the cache does not guarantee: writes by anyone else.** A change made outside this
service (`oc edit vm`, KubeVirt's own controllers updating a VMI) reaches the cache when
its watch event arrives, usually within milliseconds and longer when the API server is
overloaded. Until then a cached read returns the previous version, for example the old
CPU count. A direct GET would already see the change. This is the cost of the cache; it
is acceptable because no write path reads from it, so a stale read can make a response
out of date but cannot be written back over someone's change.

**No off switch:** since `bd12d08` the cache is always on; `kubevirt.cache_enabled` and
`KUBEVIRT_REDFISH_KUBEVIRT_CACHE_ENABLED` no longer exist (an old key in a config file is
ignored). The only direct reads are the ones above and those made before an informer has
synced.
**Observability:** `GetMetrics` counts `GetVM.cache` / `GetVM.direct` (and the VMI and
List equivalents). Startup logs `VM cache started for namespaces [...]`.
**RBAC:** the informers need `list` and `watch` on `virtualmachines` and
`virtualmachineinstances`; the Helm chart's ClusterRole already grants both.

Side effect: `ListVMsWithSelector` now returns names sorted (the API server already did,
so callers see no difference), via the new `filterVMNames` helper.

## Change 4: configurable worker pool

`pkg/server/server.go`: the pool was hardcoded to 4 workers; now `server.workers`
(`KUBEVIRT_REDFISH_SERVER_WORKERS`), default `DefaultWorkers` (8), allowed 1-64, zero
means default. Each job is a short burst of API calls (creating the PVC and copy pod for
a virtual media insert; the ISO copy runs in that pod), so this bounds how many inserts
*start* at once. Read once at startup; a config reload does not resize the pool.

## Change 5: VM writes that cannot overwrite each other

Every VM write used to read the VM, edit a copy and send a merge patch of the difference
with no `resourceVersion`, so two concurrent writers silently overwrote each other, and a
merge patch replaces arrays wholesale. When Ironic's `InsertMedia` (run on a task worker)
and its boot-once `PATCH` (run on the HTTP goroutine ~35 ms later) overlapped, the
boot-once patch could write back a `disks` array from before the insert: the VM kept the
`cdrom0` volume without its disk, KubeVirt attached it read-write, and the launcher
crash-looped on the read-only ISO. #33 routes every read-modify-write through `updateVM`,
which holds a per-VM lock in this process and sends the `resourceVersion`, retrying on a
conflict. Writes from other processes are caught by the version check; the lock avoids
needless conflicts between this process's own writers. These writes read live, never from
the cache (change 3).

## Change 10: SerialNumber, UUID, Manufacturer and Model on the ComputerSystem (#41)

**Why.** A collector that inventories VMs through this facade has to recognise the same VM
across runs, the way a bare-metal BMC is recognised by its serial number. Upstream's
`ComputerSystem` had no `SerialNumber`, `UUID`, `Manufacturer` or `Model`.

**What.** `GET /Systems/{id}` and the response to a boot-device `PATCH` (both now built by
`buildComputerSystem` in `pkg/server/server.go`) carry:

| Property | Source, first non-empty wins |
|----------|------------------------------|
| `Manufacturer` | always `"KubeVirt"` (not read from the cluster) |
| `SerialNumber` | running VMI `spec.domain.firmware.serial`, then the VM template's |
| `UUID` | running VMI `spec.domain.firmware.uuid`, then the VM template's, then the VM's `metadata.uid` |
| `Model` | running VMI `spec.domain.machine.type` (the QEMU machine type), then the VM template's |

The read is `GetVMIdentity` in `pkg/kubevirt/devices.go`, shaped like `GetVMCPUTopology`:
`getVMForRead`, `getRunningVMI`, `effectiveSpec`. If the VM or the VMI cannot be read,
`identityFields` (`pkg/server/system_devices.go`) logs it and the three read properties are
left out (`omitempty`); the System still answers 200. A VMI read error does not fall back to
the template, for the same reason as change #25: the staged spec may not be what is running.

**On OpenShift Virtualization 4.22.12 every VM has all four.** KubeVirt writes a random
`firmware.serial` and `firmware.uuid` and the cluster's default machine type
(`pc-q35-rhel9.8.0`) into the VM template within seconds of creation, on a `Halted` VM too,
so they persist across restarts and the `metadata.uid` fallback does not fire for VMs created
through the API. It remains for a VM whose template lacks them (older KubeVirt, or a template
edited afterwards). A VM deleted and recreated from the same manifest gets a new serial and
UUID.

**Cost.** Two more reads per System (VM and VMI), both from the change 3 cache, so a warm
`GET /Systems/{id}` still makes no API calls. On upstream without #32 they are two GETs.

**Tests.** `TestSystemIdentity` in `pkg/server/system_devices_test.go`: declared values are
reported; a running VMI wins over the template; a field the VMI leaves unset falls back to the
template; no firmware gives `UUID == metadata.uid` and no `SerialNumber` key; an unreadable VMI
leaves the keys out with a 200; the boot `PATCH` response carries them too.

**Upstreaming.** Opened as [#41](https://github.com/kubevirt/redfish-controller/pull/41) from `system-identity-fields`. It uses #25's
`getRunningVMI`, `effectiveSpec`, `processorFields` and `system_devices_test.go`, and since #25 merged it
is one commit on upstream `main` that reads through `getVMForRead`. The `buildComputerSystem` extraction conflicts with any PR that edits either
`ComputerSystem` literal in `server.go`; resolve by moving that PR's field into the builder.

## Change 11: the node a running VM is scheduled on (#42)

**Why.** An inventory that holds both the VMs and the bare-metal nodes they run on can link
the two only if the VM says where it runs. Redfish has no standard property for the hypervisor
host of a ComputerSystem (`Links` covers chassis, managers and composition, not hosting), so it
is an Oem property.

**What.** For a chassis configured with `expose_node_name: true`, `GET /Systems/{id}` (and the
boot `PATCH` response, same builder) carries `Oem.KubeVirt.NodeName`: the running VMI's
`status.nodeName`. It is off by default, because a node name tells the chassis's users something
about the cluster outside their namespace; the chassis the user is authorised through decides, so
the same namespace can be exposed through one chassis and not another. It is omitted when there is
no running VMI (stopped, or a VMI in a final phase) and when the VMI cannot be read (logged; the
System still answers 200).

```yaml
chassis:
  - name: "chassis-0"
    namespace: "namespace-0"
    service_account: "kubevirt-redfish"
    expose_node_name: true
```

**Behaviour change for consumers of the fork image.** Releases up to v1.1.0 carried an earlier
copy of #42 that reported `NodeName` for every chassis. From the 2026-12-13 rebuild on, a chassis
must opt in with `expose_node_name: true` (Helm: `chassis[].expose_node_name`), or the key is absent.
`Oem.KubeVirt.Processors` became a pointer (`OemProcessors`) so an Oem holding only the node
name does not report a 0x0x0 vCPU layout; its JSON is unchanged when the topology is read.

The read is `GetVMNodeName` in `pkg/kubevirt/devices.go` (`getRunningVMI`, so a cached VMI read),
added to the Oem by `withNodeName` in `pkg/server/system_devices.go`. It is independent of change 10.
A live migration changes the value; a reader polling it sees the node at the time of the request.

**Tests.** `TestSystemNodeName`: a chassis that does not opt in reports no node; a running VMI
reports its node next to the vCPU layout; the chassis the user is authorised through decides; a
stopped VM and a `Succeeded` VMI report none; an unreadable VMI leaves it out with a 200.
`TestChassisExposeNodeName` (`pkg/config`): off by default, read from the chassis.

**Upstreaming.** Opened as [#42](https://github.com/kubevirt/redfish-controller/pull/42) from `system-node-name`, one commit on upstream `main`
since #25 merged.

## Config and chart plumbing

- `pkg/config/config.go`: the new fields, defaults, validation, getters, and the
  constants (see change 1 for the rate limit). `validateKubeVirtConfig` / `validateServerConfig` turn zero into the default
  so a `Config` built in code without viper still validates (an existing test does that).
- `config/config.yaml`, `helm/values.yaml`, `helm/values-example.yaml`: the new keys with
  comments.
- `helm/templates/secret.yaml`: renders `workers`, `qps`, `burst` and a chassis's
  `expose_node_name` (change 11) into the mounted `config.yaml`.

## Tests

- `pkg/kubevirt/cache_test.go` (new), against `k8s.io/client-go/dynamic/fake`: a read is
  served from the cache even when the API server's GET is made to fail; a synced cache's
  "not found" is final; reads before the initial sync go direct; the boot-options
  read-back after a write is live; the cache can be restarted with a different
  namespace set, and stopped without deadlocking; `filterVMNames` sorts and filters.
- `pkg/config/config_test.go`: defaults (rate limits 5/10), file and environment
  overrides, rejection of negative values, and zero-means-default for the new keys.
- `pkg/kubevirt/ratelimit_test.go` (new): `kubeClientRateLimits` keeps client-go's
  defaults with no config or zero values, and uses configured values otherwise.

`go.mod` gains one indirect test dependency and `go.sum` two lines (part of #32);
no runtime dependency changes. `gofmt`, `go build ./...`, `go vet ./...`, `go test ./...`
and upstream's `go mod tidy` check all pass.

## Verified on a cluster

Run on OpenShift 4.22 (Kubernetes 1.35) with OpenShift Virtualization 4.22.12, deployed
with this chart under its own ServiceAccount and ClusterRole, with two chassis in two
namespaces and a user restricted to each. API calls were counted from the kube-apiserver
audit log, filtered to the ServiceAccount.

| Check | Result |
|-------|--------|
| Initial sync under the chart's RBAC | one list + watch per namespace for VMs and VMIs; no reflector or `forbidden` errors |
| 100 × `GET /Systems/{id}`, 20 in parallel, rate limit 5/10, cache on | **0** API calls; 5.3s total, 0.75s avg per request (mostly the network round trip to the cluster) |
| Same, `KUBEVIRT_REDFISH_KUBEVIRT_CACHE_ENABLED=false` | **500** VM GETs; 100s total, **19.3s avg**, 21.5s max: the original problem, reproduced |
| Power on, polled every 0.3s | `Off` → `PoweringOn` → `On`, no flapping; matches `oc` |
| Pause / Resume | `Paused` / `On` within ~1s, from the cached VMI |
| ForceOff | `ForceOffInProgress` → `Off` |
| 8 rounds of On / ForceOff on two VMs, 20 reads after each | before the race fix: most reads went direct and a "has not reflected" warning per action; after: **100% cached, 0 warnings** |
| Boot-device `PATCH` (stopped and running VM) | response body and the next reads show the new value; matches the VM's annotations |
| `oc patch` of CPU cores (an external write) | visible through Redfish within ~1s |
| Virtual media insert, then eject | `Inserted` true ~3s after the insert; false on the first read after the eject |
| Pod restart with one VM paused | first reads after readiness report `Paused` / `Off` correctly, from the cache |
| User of chassis A reading or patching a system in chassis B, or an unlabeled VM | 404 |
| Startup log | `Kubernetes client rate limits`, `Task manager started with 8 workers`, `VM cache started for namespaces [...]` |

A second run covered the rate limits, the worker pool and the round-robin dispatch
(one chassis, eight stopped cirros VMs; "env" means the variable set through
`deployment.container.env`, abbreviated after the first row: `KUBEVIRT_QPS` is
`KUBEVIRT_REDFISH_KUBEVIRT_QPS`; every config change was followed by a rollout restart):

| Check | Result |
|-------|--------|
| Defaults | `qps=5 burst=10`, `Task manager started with 8 workers`; `helm template` renders no `qps`/`burst` keys |
| `kubevirt.qps: 100`, `kubevirt.burst: 200`, `server.workers: 3` in values | rendered into the Secret; log `qps=100 burst=200`, 3 workers |
| Env `KUBEVIRT_REDFISH_KUBEVIRT_QPS=50` and `KUBEVIRT_REDFISH_SERVER_WORKERS=5` on top of those file values | env wins: `qps=50 burst=200`, 5 workers |
| Env `KUBEVIRT_QPS=100`, `KUBEVIRT_BURST=200`, file without the keys | `qps=100 burst=200`, 8 workers |
| Env `KUBEVIRT_BURST=200` alone | `qps=5 burst=200` |
| `helm template -f helm/values-example.yaml` | renders `qps: 100`, `burst: 200`, `workers: 8`, `cache_enabled: true` |
| Env `KUBEVIRT_QPS=2.5`, `SERVER_WORKERS=1` | `qps=2.5 burst=10`, 1 worker (fractional QPS works) |
| Env `KUBEVIRT_QPS=0`, `KUBEVIRT_BURST=0`, `server.workers: 64` | `qps=5 burst=10` (zero means default), 64 workers |
| `kubevirt.qps: -1`; `server.workers: 65`; env `KUBEVIRT_BURST=-5` (one at a time) | each rejected: `Configuration validation failed (... must be ...)`, the new pod crash-loops and the previous pod keeps serving |
| Env `KUBEVIRT_QPS=abc` | rejected before validation: `Failed to unmarshal config (... cannot parse 'kubevirt.qps' as float)` |
| 100 × `GET /Systems/{id}`, 20 in parallel, cache off, 5/10 | 505 VM GETs in the audit log; 99.4s total, **19.4s avg**, 21.9s max; 10 `client-side throttling` lines |
| Same at 100/200 | 505 VM GETs; 4.8s total, **0.89s avg**, 1.35s max; 0 throttling lines; peak 155 GETs/s (the burst) |
| 8 × `InsertMedia` POSTed at once, this fork (8 workers, 100/200) | jobs on workers 2, 3, 4, 5, 6, 7, 8, 1 (one each), up to four running at the same time, 127-184ms per job, the whole batch dispatched and done in 0.76s; `Inserted` true after 16-18s (the ISO copy) |
| Same against upstream `b40c637` built the same way (4 workers, hardcoded 5/10) | all 8 jobs on worker 1, strictly one after another, 1.2-1.9s each, 10.3s for the batch; the POSTs themselves took up to 2.1s; `Inserted` after 21-24s |
| 8 × `EjectMedia` at once (both builds) | 200 each (the eject is synchronous: ~1.0s on the fork, 1.3-6.1s upstream); `Inserted` false, PVCs, copy pods and the `cdrom0` disk and volume gone |

Two bugs were found this way and fixed (the cache race above, and the rate-limit log
line, which never appeared because `cmd/main.go` created the client before initializing
the logger).

## Known limits

- Found on the cluster and fixed by #29: `Worker.work` in `pkg/server/task_manager.go`
  never called `wg.Done()`, so `Worker.Stop` blocked forever on shutdown. The pod ignored
  SIGTERM until the kubelet killed it at the end of the 30s grace period, and
  `kubevirtClient.Close()` (which stops the watchers and the cache) never ran.
- Upstream and not fixed here: config hot reload never fires in a pod. The watcher in
  `cmd/main.go` reacts only to Write/Create events named exactly `config.yaml`, but the
  kubelet updates a mounted Secret by swapping the `..data` symlink, which produces no such
  event. After a `helm upgrade` the file in the pod has the new content and the process
  keeps the old config until it restarts. (Watching the directory and reacting to the
  `..data` swap would fix it.)
- Also upstream and not fixed here: `GET /redfish/v1/TaskService/Tasks/{id}` always answers
  404. `handleTask` in `pkg/server/server.go` takes the task ID from `pathParts[4]`, which for
  that route is the literal `Tasks`. The 202 response of `InsertMedia` carries the task in its
  body, and the result can be read from the VM's `VirtualMedia/Cd` (`Inserted`), which is what
  Ironic does; only polling the task itself is impossible. Seen on this fork and on upstream.
- A non-numeric value in `KUBEVIRT_REDFISH_KUBEVIRT_QPS` (or any numeric key) fails at
  unmarshal time with viper's message, not with the validation message; the pod still refuses
  to start, which is the behaviour that matters.
- Because hot reload never fires, `restartVMCache` on a config reload never runs in a
  deployed pod; that path is covered by unit tests only. (`Close` on shutdown runs since #29.)
  A restart with a changed chassis list was verified: the new pod caches all namespaces.
- Default behaviour changes in two places: workers 4 → 8, and reads served from the
  cache. The rate limit stays at client-go's 5/10 unless configured; a deployment with
  many concurrent BMHs has to raise it (change 1). Everything else is opt-in.
- The watchers and the cache are keyed on labels, not on which instance owns a VM; running
  several instances against the same namespace was already unsupported and still is.

## Upstream PRs

Opened on 2026-10-21 against upstream `main` (`590daee`) as five independent PRs, so the
maintainers can review and merge them separately and in any order. Each branch is based
directly on upstream (all merged upstream: #30 on 2026-11-27, the rest on 2026-11-12):

| PR | Branch (on this fork) | Content |
|----|-----------------------|---------|
| [#29](https://github.com/kubevirt/redfish-controller/pull/29), merged upstream 2026-11-12 | `fix-worker-stop` | `defer w.wg.Done()` in `Worker.work` (the shutdown hang under "Known limits") + `pkg/server/worker_test.go` |
| [#30](https://github.com/kubevirt/redfish-controller/pull/30), merged upstream 2026-11-27 | `client-go-rate-limits` | Change 1: `kubevirt.qps` / `kubevirt.burst`, `ratelimit_test.go`, logger initialized before the client |
| [#31](https://github.com/kubevirt/redfish-controller/pull/31), merged upstream 2026-11-12 | `task-worker-pool` | Changes 2 + 4: round-robin worker selection and `server.workers`, with a new `pkg/server/task_manager_test.go` |
| [#32](https://github.com/kubevirt/redfish-controller/pull/32), merged upstream 2026-11-12 | `vm-informer-cache` | Change 3: `cache.go` / `cache_test.go`, the `go mod tidy` lines (the `kubevirt.cache_enabled` switch and the write tracker were dropped in review, `bd12d08`) |
| [#33](https://github.com/kubevirt/redfish-controller/pull/33), merged upstream 2026-11-12 | `fix-vm-write-race` | Change 5: every VM read-modify-write goes through `updateVM` (`vm_update.go`), serialized per VM (`vmlock.go`) and sent with `resourceVersion` so a stale write is retried instead of overwriting; fixes the `cdrom0` disk lost when `InsertMedia` and the boot-once `PATCH` race |

Opened on 2026-10-25, the same way, for the virtual media insert vs. power-on race seen
when many hosts are enrolled at once (the VM started with an empty CD-ROM and then held the
RWO ISO volume, leaving the import pod on Multi-Attach and the host stuck in inspection):

| PR | Branch (on this fork) | Content |
|----|-----------------------|---------|
| [#36](https://github.com/kubevirt/redfish-controller/pull/36), merged upstream 2026-11-12 | `fix-insert-power-race` | Change 6: `MarkImportPending` writes a dated `pending-<unix>` placeholder into `importing.redfish/<device>` (and the URL annotation) before `InsertMedia` is answered; a repeat while pending is "in progress"; a failed job and a 5-minute reconcile sweep clear orphaned placeholders (`pkg/kubevirt/import_pending.go`) |
| [#37](https://github.com/kubevirt/redfish-controller/pull/37), merged upstream 2026-11-12 | `fix-power-off-while-importing` | Change 7: only `On`/`ForceRestart`/`GracefulRestart` wait for a pending import; a power-off runs at once and removes `power-after-import.redfish` (`ClearPowerAfterImportLabel`) |
| [#38](https://github.com/kubevirt/redfish-controller/pull/38), merged upstream 2026-12-08 | `fix-log-iso-url` | Change 8: `logger.RedactURL` (scheme, host and path, with `<redacted>` in place of each removed piece) on every log line that carried the image URL; the parse error no longer repeats the input |
| [#39](https://github.com/kubevirt/redfish-controller/pull/39), merged upstream 2026-12-08 | `fix-failed-import-power-on` | Change 9: a failed import pod removes the importing label, the deferred power command and sets `import-failed.redfish/<device>` in one patch; `Inserted` is false while importing or after a failure; `CheckInsertedMedia` lets the next insert import again; insert and eject clear the marker |

Rebase note for these four: #39 adds one `delete(annotations, ...)` line to the eject that
#33 rewrote around `updateVM`; the merge conflicts on that hunk and resolves to the same
line inside the closure (see the merge commit of #39 on `main`). #36 names its GVR
`virtualMachinesGVR` because #32 already has `vmGVR` in `cache.go`. #36 and #39 both touch
`CheckInsertedMedia` in separate hunks and merge cleanly.

Also merged upstream on 2026-12-08: [#25](https://github.com/kubevirt/redfish-controller/pull/25)
(`feature/system-memory-processors-storage-nics`, on the `TomerKarniol/redfish-controller` fork), which reads through
the #32 cache (`getVMForRead`/`getVMIForRead`). (Until 2026-11-17 `main` carried an older #25 whose merge commit did
that adaptation by hand.)

Each PR body states the problem, the cause, the fix, the behaviour change and the
evidence: the new unit test failing on upstream `main`, and before/after numbers measured
on this cluster with that branch alone (100 × `GET /Systems/{id}`, 20 in parallel: 19.2 s
average at the default limiter, 0.89 s at 100/200, 0.83 s with the cache at the default
limiter and zero API calls; pod termination 32.5 s on upstream, 3.2 s with #29). Every
branch passed `gofmt`, `go build`, `go vet`, `go test ./...`, `go mod tidy` and
`helm lint`.

Rebase note (historical; #31 and #32 are merged and the rebased #30 adds the helpers once): #30, #31 and #32 each added the same two test helpers (`minimalConfig`,
`writeConfig`) to `pkg/config/config_test.go`, and all three touch adjacent lines in
`config.go`, `config/config.yaml`, `helm/values.yaml` and `helm/templates/secret.yaml`.
#32 and #33 both add fields to `Client` and to its constructor in `pkg/kubevirt/client.go`.
Whichever lands later needs a short rebase: keep one copy of the helpers, keep both sides
of the adjacent hunks. Git merges the helpers without a conflict into duplicate
declarations, so build after every merge. The merge commits on this fork's `main` show
the resolution.

Race detector: `go test -race ./...` fails on upstream `main` too (`TestServerConcurrentAccess`
panics in the boot-once watcher, and the `Stop` methods of `AdvancedCache`, `JobScheduler`,
`MemoryManager` and the connection pool race with their own goroutines). Upstream CI runs
without `-race`. `pkg/kubevirt` and `pkg/config`, which hold most of the code in these PRs,
pass with `-race`.

**Status on 2026-12-13:** upstream merged #29, #31, #32, #33, #36 and #37 on 2026-11-12, #30 on
2026-11-27, and #25, #38 and #39 on 2026-12-08 (`b69d355`). Still open: #41 and #42 (each one commit on
`b69d355`; #42 now gates `NodeName` behind `expose_node_name`).

Not included in any PR: `.github/workflows/scalefix-image.yml`, the `Dockerfile` build args and this
file. The config
hot-reload bug under "Known limits" is mentioned in #29 but not fixed.

