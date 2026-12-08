# Qualification and checkpoint contract

Current product claims and prerequisites are in the [capability matrix](capability-matrix.md).
The [stability plan](stability-plan.md) orders remaining work. Source checks,
qualified packages, native acceptance and installed behavior are separate facts.

## Checkpoint procedure

Run `scripts/checkpoint.sh <gate>` on the appropriate build device after the
wave's code and regression tests are ready. Only registered gates are accepted.
Each invocation creates its own ignored directory under `target/checkpoints/`
with the automated results, JSON/Markdown measurements and a review checklist.
The benchmark tool appends a hash-chained receipt under `target/checkpoints/`.
Retain the exact outputs with the relevant issue or qualification artifact
(including failures and skips); Git history retains previously committed evidence.
A gate is not accepted until its manual checks have been reviewed. Mark unavailable
checks NOT RUN rather than substituting a source test for physical acceptance.

## Check layers


Each checkpoint uses the layers applicable to the owning product contract.

| Layer | What it proves | Tooling |
| --- | --- | --- |
| **green bars** | compile/lint/test on both OSes | CI matrix (`fmt`, `clippy -D warnings`, `test`) — always required |
| **functional** | the wave's behavior | new unit/integration tests + all prior ones |
| **simulation** | correctness under partition/loss, deterministically | `turmoil` hosts in-process (seeded RNG, hold/release/partition); committed seeds |
| **impairment** | behavior on real bad networks | `tc netem` matrix on loopback: loss {0,1,5}%, jitter {0,30}ms, bw cap {10,100}M; `toxiproxy` for the TCP control plane; `quic-network-simulator` (ns3+docker) as the heavy option |
| **interop** | old↔new compatibility | cross-backend matrix (iroh↔noq endpoints once WS1 lands), prior↔current ALPN handshake |
| **fuzz** | parsers don't panic/misbehave on garbage | `proptest` round-trips + `bolero`/`cargo-fuzz` corpus runs on every wire decoder touched |
| **soak** | no leaks/degradation over time | 30-min session: steady memory, stable latency percentiles, zero reconnects unless injected |
| **security** | authz holds, DoS surface bounded | checklist: signature coverage, expiry paths, rate limits, bounded queues, `unsafe` audit |

## Performance and stability acceptance


Targets below define measurements and qualification work, not achieved
performance. Retain original ambitions as targets; do not loosen a failing
gate until it passes without an explicit requirement decision and rationale.

| Metric | Required measurement / initial target |
|---|---|
| Setup | Separate cold/warm resolve→dial→handshake→grant→first useful service. Preserve the original clean controlled-profile p50 ≤300 ms objective; publish p95/p99 and failures, not just successful median. |
| Desktop | Preserve ≤20 ms LAN / ≤80 ms WAN at 1080p60 as aspirational glass-to-glass targets for declared hardware/network profiles. WAN target is meaningful only where propagation/RTT permits it. Measure actual presentation and input-to-visible pixels. |
| Impairment | Original p95 ≤150 ms media objective under the declared 5% loss/30 ms jitter profile remains unproven. Include base delay and direction; report recovery, quality and dropped/decoded frames. Existing ≤2/3 s header tails do not close it. |
| Contention | Run interactive SSH/input/media while sync fills the link in both directions. Report service-specific tails and bulk goodput, not aggregate throughput alone. |
| Migration | Proposed initial acceptance: warm-path migration has no session recreation and ≤1 s service interruption; dial/reconnect ≤5 s when a healthy reachable fallback already exists. Treat these as targets to validate by profile, not global network guarantees. |
| Sync | Every completed file has verified digest and declared durability; actual process crash recovery and safe conflict outcomes. No data-loss allowance. |
| Resources | Establish idle/active budgets per declared device. 30-minute required media gate, 24-hour combined-service qualification, repeated session/network churn; no unbounded upward RSS/FD/task/disk trend. |
| Authorization | Revocation/expiry and lease freshness checked under idle/blocked I/O, startup, outage and restart. Set a documented maximum revocation propagation budget after the policy transport is selected; polling interval alone is not an outage guarantee. |

Timestamp model: use monotonic time within a process; estimate inter-device
offset/uncertainty for cross-device stage telemetry, and use optical or
instrumented pixel measurements for final glass-to-glass evidence. Capture
timestamps must include capture work. One-way latency cannot be obtained by
subtracting unsynchronized host clocks or reusing ping RTT.

Minimum network matrix crosses **both transport lanes**, **both OSes**, direct
and relay modes, loss/jitter/rate profiles, UDP-blocked fallback, directory
failure, expired policy, relay drain/death, address change and device suspend.
Run only meaningful supported combinations; mark the rest unavailable rather
than fabricate Cartesian coverage. Do not create or rent new hosts silently
to fill a matrix row.

## Workstream acceptance criteria

These requirements stay in force independently of the execution order and do not
assert that every gate has passed. The identifiers correspond to the workstreams
used throughout the technical contracts and stability plan.

| Requirement | Acceptance |
| --- | --- |
| W0.1 | Each test fails on the baseline for the intended reason and passes after its fix; no test asserts broken behavior as a success gate. |
| W0.2 | Truncated receiver or corrupted bytes fail; a large send window cannot fabricate throughput. Compare known-rate links. |
| W0.3 | No scenario silently switches to a clean address. Reports contain path IDs, actual counters, impairment seed and offered/delivered bytes. |
| W0.4 | Negative fixtures fail the gate; the C1 command builds the required backend. New gate names registered once. |
| W0.5 | README/CLI Info/report agree; X11 init failure is an explicit skip and fails a required-X11 gate. |
| W0.6 | A report can be reproduced without private host identifiers. Retain previous evidence without overwriting it. |
| W1.1 | Pre-first-session, concurrent admission/revoke, last-watcher-drop and multi-threaded race tests all deny/close correctly. |
| W1.2 | STOP/RESET before/during ACK, simultaneous grants, expired grant, connection-close race. Task and reservation counts return to zero. |
| W1.3 | Wrong name/key/issuer, expired snapshot, replay and redirect rejected. Pinned ticket/key remains usable according to offline policy. |
| W1.4 | Stale cache cannot authorize new privileged sessions. Older disk snapshot cannot undo newer revocation. Tests cover clock jumps and authority rotation. |
| W1.5 | Concurrent update/delete and crash/restart preserve revision. One untrusted publisher cannot starve enrolled-device renewals or exhaust disk. |
| W1.6 | Middle-byte edit, insertion/deletion/size change, repeated chunks, mutated destination and resume all produce exact BLAKE3 content. |
| W1.7 | Pre-existing sibling/symlink/hardlink/temp collision remain intact, including interrupted cleanup. |
| W1.8 | Pre-planted `parts`/metadata symlink and concurrent rename/symlink substitution cannot read/write outside the root. No unsafe fallback that silently follows paths. |
| W1.9 | Malicious safe-but-different path, duplicate indices, oversized bitmap, empty-batch loops, wrong Done digest and stalled peer fail without unrelated writes. |
| W1.10 | Concurrent peers cannot delete/overwrite each other's state. Process crash leaves either prior file or complete verified new file; temp/journal recovery is deterministic. |
| W2.1 | Unknown/misapplied flags fail; owned lane cannot silently ignore relay configuration. Config roundtrip and shipped example tests. |
| W2.2 | Current↔previous compatible peers work or fail before mutation with a clear version error; mixed desktop/sync sessions route by ID. |
| W2.3 | Cross-device grant replay fails; scope reductions take effect; renewal does not widen access. Expiry closes affected service despite stalled control I/O. |
| W2.4 | Parallel CLI/viewer calls do not replace each other's relay registration. Unauthorized local user cannot borrow identity or access sessions. |
| W2.5 | Slow-peer/stream-open storm tests show bounded RSS/FD/tasks; disconnect cancels and joins work; no residual connection-driver tick. |
| W2.6 | Startup works with directory/relay unavailable; shutdown never waits for an unbounded online/open/write future; no reconnect storms. |
| W2.7 | Layer checks and feature-isolated builds; service crates do not depend on backend-specific path/address representation. |
| W2.8 | One trace explains dial→grant→service→migration→close across components without secrets or private filenames by default. |
| W3.1 | First candidate blackholed, v6-only/v4-only, stale LAN address, different LANs and no direct candidates all reach a valid path. |
| W3.2 | Real binaries start/attach/connect using owned relay; production defaults deny unknown peers; malformed/oversized register and silent peer terminate within budget. |
| W3.3 | Receipt proves client observed Drain/PeerGone. Kill/drain primary during SSH, video and sync; surviving path carries traffic within defined interruption budget. |
| W3.4 | Disjoint-home-relay peers connect; removed relay cannot rejoin with stale authority; forwarding loops and unbounded fanout refused. |
| W3.5 | With all UDP blocked, terminal and sync work and video degrades explicitly. Test proxy idle timeout, frame caps, reconnect, slow consumer and TLS trust failure. |
| W3.6 | Flapping RTT does not churn paths; relay failure cannot poison direct I/O; task/candidate counts plateau across thousands of short sessions. |
| W3.7 | Deterministic simulated events plus real Linux/macOS transitions; connection/session state correctly recovers or reports interruption. |
| W3.8 | Same scenarios run on iroh and owned lanes; missing topology is NOT RUN, not inferred from a same-network cloud receipt. |
| W3.9 | Resumable transfer resumes verified chunks; desktop requests fresh IDR/state; generic TCP is reported interrupted; no duplicate exec/mutation on retry. |
| W3.10 | Cold and warm p50/p95/p99, CPU/battery/FD cost, real bulk+interactive contention and fairness recorded. Promote owned default only after parity gate. |
| W4.1 | New device obtains a scoped identity; unapproved or replayed enrollment fails; rotation preserves intended device relation without accepting old credentials. |
| W4.2 | Enroll→resolve→authorize→renew→revoke executed from clean state; no hand-edited grant JSON or manual allowlist drift needed. |
| W4.3 | Out-of-order delivery/restart cannot roll policy back; live session narrows/closes on revocation; unreachable devices are visibly stale. |
| W4.4 | View-only cannot inject input; file-read cannot write; PTY grant cannot open unrelated TCP; another device/tenant grant is rejected. |
| W4.5 | Source pin, installed digest, running digest and applied policy are separately observable; version string alone is insufficient. |
| W5.1 | `rds ssh <device>` opens a terminal without invoking an external SSH executable; wrong/rotated host key requires the defined verified rotation path. |
| W5.2 | No dependency on sshd for the native mode; no inherited privileged shell or unchecked target user. Linux/macOS account isolation tests. |
| W5.3 | Interactive shell, full-screen TUI, command streaming and Ctrl-C/window resize work locally and through each network path. Terminal restored on error/disconnect. |
| W5.4 | Disconnect/reconnect attaches to the authorized live PTY where supported; revoked user cannot reattach; retries never run an exec twice. |
| W5.5 | Default denies out-of-scope forwarding; explicit tests for destination/DNS rebinding constraints; no implicit SSH-agent forwarding. |
| W5.6 | No unexplained five-minute cutoff, stuck terminal, orphan PTY or uncontrolled reconnect; completion receipt includes failure and recovery counts. |
| W6.1 | Large payload byte-exact tests and real H.264 sequences under loss, reordering, reset and producer shutdown; no duplicated prefix or persistent black screen. |
| W6.2 | Slow decoder, huge header, u64 boundary, many incomplete streams and repeated sessions stay within budget and stop promptly. |
| W6.3 | User can see and control the target without diagnostic-only CLI output; first presented frame and display refresh timestamps are measured. |
| W6.4 | Automated target app observes intended events; left/right buttons and modifiers work; wrong display denied; held keys released after disconnect/focus loss. |
| W6.5 | Two monitors with unequal scale, negative origins, resize and layout changes preserve correct visible target and pointer position. |
| W6.6 | Damage wake latency measured without shifting capture timestamps; static screen reduces CPU without adding an unreported interaction delay. |
| W6.7 | No byte-rate policy bypass below encoder floor; transitions avoid repeated IDR storms; QoS protects input/SSH while sync saturates the link. |
| W6.8 | Required tests fail if capture/injection/rendering never happened; p95/p99 and displayed/dropped/invalid frames reported with CPU/RSS/FD. |
| W7.1 | Real macOS arm64 capture, monitor/window selection, resize, lock/unlock, permission denial/regrant and suspend/resume; no false capability on a stub. |
| W7.2 | H.264 interop with Linux viewer, format/color validation, bounded memory and no dead callbacks after disconnect. |
| W7.3 | Actual application receives input only after permission; revoked permission stops injection with visible status. |
| W7.4 | Upgrade retains the intended permission identity; startup/login/logout and removal leave no orphan privileged helper. |
| W7.5 | Real supported compositors exercised; unavailable protocol falls back with reason; no shelling out to capture/input utilities. |
| W7.6 | Ordinary desktop mode does not require blanket root/device access. Profile capability/permission tests prevent cross-seat injection. |
| W7.7 | Backend failure proceeds only to an allowed fallback; logs/capabilities match the chosen path on both OSes. |
| W8.1 | Real sender/receiver process kills at 20 seeded progress points on a 1 GiB file; disk-full, permission error, torn metadata and restart preserve exact data. |
| W8.2 | Concurrent edits do not silently overwrite newer destination content; canceled transfer preserves unrelated state; stale state cannot exhaust configured disk quota. |
| W8.3 | Throughput uses receiver completion, memory stays bounded, desktop/SSH latency remains within the contention budget. |
| W8.4 | Missed filesystem events are repaired by scan; offline changes converge after reconnect; deletion is authorized and not inferred from an incomplete scan. |
| W8.5 | Linux↔macOS fixtures roundtrip or produce explicit supported-conflict outcomes; divergent writes retain both versions according to policy. |
| W8.6 | User can inspect planned deletes/conflicts before applying the selected policy; progress survives reconnect and errors identify the failed operation. |
| W9.1 | Linux/macOS roundtrip, drift, loss and device-change tests; microphone permission separate from desktop view. |
| W9.2 | View-only cannot read/write clipboard; clipboard cycles and oversize data bounded; file drops obey destination policy. |
| W9.3 | Quality/latency/CPU/power results per GPU/driver; failure recovers without leaking surfaces or lying about capabilities. |
| W9.4 | Controlled experiments show improvement in the stated profile; no blanket BBR/FEC/window setting claimed optimal for all networks. |
| W9.5 | Enumerate native objects/build tools in SBOM and measure any substitute's correctness/performance; unsupported profiles remain explicit. |
| W10.1 | Metrics match controlled known traffic and include closed/short paths; local reverse proxy cannot expose admin routes inadvertently. |
| W10.2 | A failed connect/black screen/stalled transfer can be localized without raw secrets, user file contents or unconstrained logs. |
| W10.3 | Clean-machine install uses correct `rds` binary name; verify artifacts from a real release workflow, not just its YAML. |
| W10.4 | Update failure/kill/old peer can roll back without lost keys or corrupt sync state; source pin and running digest reported independently. |
| W10.5 | Commands/unit files exercised on supported hosts; startup without optional network components remains controllable; clean stop leaves no tasks/sockets. |
| W10.6 | Stub/early-return tests cannot satisfy native capability gates. Dependency exceptions have owner/reason/review date; cross-platform feature regressions fail CI. |
| W10.7 | Exact-build receipts for every required row; unsupported topology explicitly pending. No readiness claim based on a source pin or one-hour ping/tunnel smoke alone. |
| W10.8 | Metadata points to existing workspace entrypoints; any designated blocking check protects an actual invariant; ordinary CI is not a blanket merge barrier; estate receives the defined workflow evidence. |

### Desktop workspace acceptance

Preserve legacy desktop negotiation, display/session ownership and independent
clipboard permissions. Test repeated same-owner copy, empty/Unicode/large text,
focus and copy handoff, cancellation, and no echo on isolated native clipboards.
Exercise two peer sessions and multiple monitors with known pixels and coordinates,
including topology changes; closing one route must leave the others working.
Native tests must include Linux X11 and macOS viewing. Wayland and macOS host
capabilities qualify separately under their owning contracts.
