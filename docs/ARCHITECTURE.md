# Architecture (for contributors)

This document is for someone who wants to **change the codebase**:
add an NLL keyword, fix a deploy-step bug, hook in a new
diagnostic, or sanity-check a design before opening a PR. If you
just want to use nlink-lab, the [user guide](USER_GUIDE.md) is the
right place.

## Crate layout

```
nlink-lab/                        ← workspace root
├── crates/
│   ├── nlink-lab/                ← the core library
│   │   ├── src/
│   │   │   ├── lib.rs            re-exports + module docs
│   │   │   ├── types.rs          Topology, Node, Link, Network, ...
│   │   │   ├── error.rs          Error / Result, miette diagnostics
│   │   │   ├── builder.rs        Programmatic Topology builder DSL
│   │   │   ├── parser/
│   │   │   │   └── nll/
│   │   │   │       ├── lexer.rs   logos-based, typed tokens
│   │   │   │       ├── ast.rs     untyped AST (pre-lowering)
│   │   │   │       ├── parser.rs  recursive-descent parser → AST
│   │   │   │       ├── value.rs   Val<T>: typed + spanned literals
│   │   │   │       └── lower.rs   AST → Topology, imports, loops
│   │   │   ├── validator.rs      validator (stable rule ids, RULE_IDS)
│   │   │   ├── lint.rs           style hints (`lint`)
│   │   │   ├── fmt.rs            NLL formatter (`fmt`)
│   │   │   ├── render.rs         Topology → flat NLL serializer
│   │   │   ├── deploy/           plan + execute (see below)
│   │   │   ├── running.rs        RunningLab — interact with deployed lab
│   │   │   ├── state.rs          Persistence (/var/lib/nlink-lab, flock)
│   │   │   ├── events.rs         Lifecycle event log (events.ndjson)
│   │   │   ├── diff.rs           TopologyDiff — drives `apply`
│   │   │   ├── watch.rs          nftables + RTNETLINK drift watch
│   │   │   ├── scenario.rs       Timed fault-injection engine
│   │   │   ├── benchmark.rs      ping/iperf3 + assertions
│   │   │   ├── capture.rs        Packet capture (netring backend)
│   │   │   ├── dns.rs            /etc/hosts injection / removal
│   │   │   ├── frr.rs            FRR daemons (zebra, ospfd, bgpd)
│   │   │   ├── wifi.rs           hostapd/wpa_supplicant + hwsim radios
│   │   │   ├── container.rs      Docker / Podman wrapper
│   │   │   ├── cgroup.rs         cpu/memory limits for namespace nodes
│   │   │   ├── ns_exec.rs        setns + spawn (detached, reaped)
│   │   │   ├── netns_tag.rs      Ownership tag; the orphan reaper's gate
│   │   │   ├── proc_stat.rs      /proc reads that need root
│   │   │   ├── test_runner.rs    `nlink-lab test` (CI mode)
│   │   │   ├── helpers.rs        parse_cidr, parse_duration, ...
│   │   │   ├── ipfunc.rs         subnet() / host() NLL functions
│   │   │   ├── ipmap.rs          address bookkeeping
│   │   │   ├── subnet_pool.rs    named pools, loopback pools
│   │   │   └── templates/        Built-in `nlink-lab init` templates
│   │   ├── fuzz/                 NLL parser fuzz targets (not in workspace)
│   │   └── tests/                Integration tests (root-gated)
│   ├── nlink-lab-macros/         #[lab_test] proc macro
│   ├── nlink-lab-shared/         The daemon API (docs/API.md), Zenoh topics, metrics types
│   ├── nlink-lab-client/         Client of the daemon API (unix socket, ssh dial-stdio)
│   └── nlink-lab-view/           What the desktop app draws, renderer-free: graph, layouts, scene, SVG, diagrams
├── bins/
│   ├── lab/                      `nlink-lab` CLI (clap; cmd/<name>.rs each)
│   ├── nlink-labd/               The host daemon: every lab behind one authenticated API, its telemetry (Zenoh, HTTP)
│   └── gui/                      `nlink-lab-gui`, the experimental desktop app (iced)
├── dist/                         systemd units, sysusers, tmpfiles for nlink-labd
├── examples/                     .nll topologies (+ cookbook/, imports/), all parse-tested
├── flatpak/                      Desktop app packaging (manifest, metainfo, icon)
├── docs/                         User-facing docs (this dir)
└── editors/                      VS Code / Neovim / Helix / Zed
```

Rough size, the way `just stats` counts it: **~73k lines** across
`crates/` and `bins/`, inline `#[cfg(test)]` modules included.

## The Topology pipeline

Every command that takes an NLL file walks this pipeline:

```
.nll file
   │
   │  parser/nll/lexer.rs  ──→  Token stream (typed: Duration, RateLit, Percent, Cidr, ...)
   ↓
parser/nll/parser.rs       ──→  ast::Document  (Statements, NodeDefs, NetworkDefs, …)
   │
   │  parser/nll/lower.rs  ──→  Imports resolved, for-loops expanded, vars interpolated, addresses computed
   ↓
types::Topology            ──→  The fully-resolved, flat, immutable form
   │
   │  validator.rs         ──→  rules with stable ids: CIDRs valid, endpoints exist, no cycles, ...
   ↓
ValidationResult            ──→  Errors block deploy; warnings reported but allowed
   │
   ↓                       (deploy commands only)
deploy::plan(topology)     ──→  Plan: an ordered list of Ops, no kernel calls
   │
   ↓
deploy::execute(plan)      ──→  Kernel ops via nlink (netlink), journalled
   │
   ↓
running::RunningLab        ──→  Handle to a live lab; `exec`, `spawn`, `apply`, `destroy`
```

Three abstractions you'll touch most:

- **`ast::*`** — temporary, untyped. The lexer's job ends here.
- **`types::Topology`** — the canonical, fully-resolved form.
  Everything downstream operates on this (deploy, render, diff,
  reconcile).
- **`RunningLab`** — owns kernel state. Drops to `destroy`.

## Deploy: plan, then execute

Deploy used to be one long numbered function. Since Plan 161 it is
two halves, which is what makes `apply` and `--dry-run` possible:

```
 deploy(t)       = execute(plan(t))
 apply(cur, des) = execute(Plan::diff(plan(cur), plan(des)))   # with purge
```

Everything under `deploy/plan/` is **pure** — it reads a
`Topology` and returns a `Plan` (an ordered list of `Op`s) without
touching the kernel. `deploy/apply.rs` is the only module that
touches the kernel or the host, and it journals an inverse for
every op it runs.

```
crates/nlink-lab/src/deploy/
  mod.rs        deploy(), apply(), compute_layered_diff(), plan_for();
                the per-node Stack (network + nftables + WireGuard, one nlink Stack)
  op.rs         NsRef (Root | Named | Container), Stage, Op, Plan::diff
  plan/         PURE planners — nothing here touches the kernel:
    topology.rs   namespaces, containers, hwsim, mgmt bridge, bridge
                  networks + member veths + VLANs, p2p veths, host-side
                  macvlan/ipvlan, links-up, sysctls, DNS overlays
    network.rs    topology_to_network_config (links/addresses/routes,
                  incl. VRF-table routes via RouteBuilder::table)
    nftables.rs   topology_to_nftables_config (firewall + NAT, one table)
    wireguard.rs  key material + WireguardConfig per node
    qdisc.rs      build_netem
    process.rs    depends_on order, container create options
  apply.rs      the ONLY kernel/host-touching module
  rollback.rs   Undo + Journal (persisted as journal.json)
```

### Stages

`execute` runs ops in `Stage` order. In an `apply`, removals run
first, in *reverse* stage order.

| # | Stage | What it creates |
|---|-------|-----------------|
| 1 | `Namespaces` | network namespaces and containers |
| 2 | `Hwsim` | one `mac80211_hwsim` radio per Wi-Fi interface, moved to its node, interface named as declared |
| 3 | `MgmtBridge` | host-reachable mgmt bridge + per-node veth peers |
| 4 | `Networks` | bridge networks, member veths, VLANs |
| 5 | `Links` | point-to-point veth pairs |
| 6 | `HostLinks` | host macvlan/ipvlan moved into namespaces |
| 7 | `LinksUp` | bring nlink-lab-created interfaces up |
| 8 | `Sysctls` | per-node sysctls |
| 9 | `Stack` | the declarative per-node stack: links, addresses, routes (VRF tables included), traffic control (netem, `qdisc` blocks, rate limits, per-pair matrices, partitions), nftables, WireGuard |
| 10 | `Dns` | `/etc/hosts` and per-namespace `/etc` overlays |
| 11 | `RoutingDaemons` | FRR (zebra + ospfd/bgpd) — after DNS, before user processes, so services see converged routes (#65) |
| 12 | `Processes` | background processes and healthchecks |
| 13 | `Wifi` | hostapd / wpa_supplicant / mesh join |

Every netlink resource commits through nlink's declarative
`NetworkConfig` / `NftablesConfig` / `WireguardConfig`, planned and
applied per node as one `nlink::facade::Stack` — zero kernel calls
when nothing changed. In apply mode the network layer purges and
plans against the running topology's config (`PlanOptions::previous`),
so a declared link the topology dropped is deleted.

After the stages, `deploy()` writes the state file, records a
`Deployed` lifecycle event, and *then* runs any `validate { … }`
assertions. Assertions never fail the deploy: the results ride on
the returned `RunningLab` via `assertion_results()`, and
`deploy --strict` is what turns them into a non-zero exit.

`deploy --dry-run` prints the plan and stops before `execute`.

### Rollback semantics

`apply.rs` appends an `Undo` to a `Journal` for every op it
performs, persisted next to the lab's state as `journal.json`. The
journal is unwound:

- when `execute` returns an error mid-plan,
- on the **next** deploy, if a previous run died before finishing
  (a crash leaves the journal on disk),
- by `destroy --orphans`, which reaps host resources with no state
  file behind them.

An `apply` journals only what it creates. A lab-wide inverse (the
lab's cgroup subtree, its `/etc/hosts` section, a node's `/etc/netns`
overlay, the Wi-Fi config directory) is recorded only by the run that
made the resource, so a failed apply never removes what the running lab
already had. Afterwards it writes the running topology's DNS entries
back. The declarative `Stack` layers are not journaled: a failed apply
leaves them as far as it got, and the next `apply` converges them (#204).

Namespaces nlink-lab created carry an ownership tag under
`/run/nlink-lab/netns/<ns>` (`netns_tag.rs`), and the orphan
reaper only ever touches tagged ones — a namespace you made by
hand is never someone else's to delete.

### Live reconcile

`apply_diff` shares the declarative builders with the
initial-deploy path, so `apply` and `deploy` cannot drift apart.
`compute_layered_diff(running, desired)` is the preview half: it
walks every node, plans the same `Stack` apply would
(`Stack::plan_in`), and emits one `LayeredDiff` bundle — network,
nftables and WireGuard — for `verify` / `apply --dry-run`. The JSON form is **schema
v3**; the v1 `diff` / `layered_summary` /
`layered_summary_deprecated` fields were removed in 0.7.0 after
their deprecation window.

`nlink-lab events -f --source drift -L <lab>` subscribes to every node's nftables and
RTNETLINK multicast and prints one line per drift — the way to
catch hand-edits that bypass `apply`.

### Concurrency

**The rule: one mutation per lab at a time, from any caller (#332).**
Two CLIs, a CLI and the daemon, a scenario and `top`: whoever changes a
lab holds its lock, a `flock` on `<state>/labs/.locks/<lab>.lock`.
Different labs use different lock files and change in parallel.

- **Lifecycle operations** (`deploy`, `apply`, `destroy`, the reattach
  after a restart) take it fail-fast (`state::lock_for`), with a 2 s
  grace for a holder that is only a forked child about to `exec`: a
  child shares the lock until then (#339). Another operation that holds
  it is reported as `Locked`.
- **Runtime mutations** (`impair`, `partition`, `heal`, a link's MTU,
  `spawn`, a conntrack flush, a scenario's link `down`/`up`) wait for it:
  `RunningLab::begin` takes the lock, re-reads the state (keeping what
  this handle changed and has not saved), and `commit` saves and lets
  go. The wait polls, so a holder on the same runtime can finish, and
  ends after `NLINK_LAB_LOCK_TIMEOUT` (30 s) with `Busy`, which names the
  holder: the lock file carries a record of its pid, uid, operation and
  start time. Each change plans the node's whole traffic control from
  the state it read, so without the lock one could reinstall what
  another had just changed.
- **flock is per open file description:** a function that already holds
  a lab's lock must not take it again (it would wait for itself until
  the timeout). Inner functions take the held lock as a token instead
  (`save_merged(&LabLock, …)`, the `_locked` variants).
- The three-way merge in `save_merged` stays as a safety net for
  callers that save without a mutation.

**Host-global state** has locks of its own. `/etc/hosts` edits take
`state::hosts_lock()`, one flock for every lab. What a lab claims in the
host's own namespace (a host-reachable mgmt subnet, its bridge) is in the
host registry, `<state>/host/allocations.toml`, under its own lock
(`host_registry`): a deploy claims before its first op and fails with
`mgmt-subnet-overlap`, naming the other lab, on a conflict. The order is
always a lab's lock, then the registry's. The "Process & namespace model"
section below has the full inventory.

## Process & namespace model

Quick reference for harness writers and anyone reasoning about
spawned-process visibility. Targets bare namespace nodes —
container nodes follow docker/podman's conventions instead.

### Namespaces

A process spawned by `nlink-lab spawn` (or `nlink-lab exec`) into a
bare namespace node enters exactly **one** Linux namespace via
`setns(2)`:

| Flag             | Active? | Notes |
|------------------|---------|-------|
| `CLONE_NEWNET`   | always  | Network ns — the reason nlink-lab exists. Source: `crates/nlink/src/netlink/namespace.rs:405`. |
| `CLONE_NEWNS`    | sometimes | Only when `/etc/netns/<ns>/` holds overlay files (`dns hosts`). The mount ns is private to the spawned process; needed for the `/etc/hosts` bind-mount to be visible to the child without polluting the host. Best effort: where the runtime denies `unshare`/`mount`/the sysfs remount (container job profiles), the process still runs in the network namespace with the host `/etc` (`crates/nlink-lab/src/ns_exec.rs`). |
| `CLONE_NEWPID`   | **no**  | PIDs are shared with the host. **`host_pid == ns_pid` for every spawned process.** |
| `CLONE_NEWUTS`   | no      | Hostname/domainname inherited from host. |
| `CLONE_NEWIPC`   | no      | SysV IPC, POSIX message queues shared with host. |
| `CLONE_NEWUSER`  | no      | No UID mapping. Root in the namespace is root on the host. |

### Lifetime

Background processes (`run … background` in the topology, `nlink-lab
spawn`) are started **detached**: `ns_exec::spawn_detached` double-forks
— an intermediate child calls `setsid(2)`, forks the real process and
exits at once — so nlink-lab never has a child to reap (no zombies,
whatever the deploying process does next) and the process is reparented
to init, outliving the terminal session that deployed the lab. To get
an exit code, every background process (`spawn_detached_reaped`: `spawn`,
`RunningLab::spawn` and, since #320, `run … background` on namespace and
container nodes) adds one level: the intermediate forks a *reaper*
before exiting, and that reaper — init's child, holding no fd of the
caller's — is the real process's parent, waits for it and writes
`<log>.rc`, which `ps` and `ProcessExited` read. The pid
handed back is the real process; it is recorded together with its
`/proc/<pid>/stat` start time, and every later signal (`destroy`,
`kill`, an `apply` that edits or removes the `run` line) verifies that
start time first. Foreground `exec`s stay attached and are waited on.

### UID

The CLI checks privileges with `ctx::require_root` (built on
`privileges::has_privileges`, which looks for `CAP_NET_ADMIN` +
`CAP_SYS_ADMIN` in the effective set) before any deploy / exec / spawn
that touches netlink. Spawned processes inherit the
caller's UID — which is always root in practice. Without
`CLONE_NEWUSER`, this is *real* root: no UID mapping, full
capabilities.

### `/proc` visibility from the host

Without `CLONE_NEWPID`, the host's `/proc` shows every spawned
process. Permissions follow the standard kernel rules — they don't
change inside the namespace:

| Path                      | Readable from host non-root? | Why |
|---------------------------|------------------------------|-----|
| `/proc/<pid>/stat`        | yes (mode 0444)              | always world-readable. |
| `/proc/<pid>/status`      | yes (mode 0444)              | always world-readable. |
| `/proc/<pid>/cmdline`     | yes (mode 0444)              | always world-readable. |
| `/proc/<pid>/comm`        | yes (mode 0444)              | always world-readable. |
| `/proc/<pid>/fd/`         | **no** (mode 0700, root)     | listing requires UID match — the spawned process is root, you are not. |
| `/proc/<pid>/net/tcp`     | yes (mode 0444)              | reads the *netns*'s socket table, not the host's, when the reading process is in the same netns. From the host, this is the host's table. |

If you need to read `fd/` or other UID-restricted paths from a
non-root host shell, route the read through `nlink-lab` itself:

```bash
sudo nlink-lab stats -L <lab> <node> --pid <pid> --json
sudo nlink-lab exec -L <lab> <node> -- ls /proc/<pid>/fd
```

`stats --pid` (Plan 157 PR C) exists specifically to abstract over
the permission gymnastics; prefer it over hand-rolled `/proc`
parsing.

### Host PID vs namespace PID

Equal on a **namespace node**: nlink-lab never uses `CLONE_NEWPID`.

`nlink-lab spawn --json` returns `{ "pid": N, "host_pid": N, ... }`
where `pid` and `host_pid` are aliases for the same value.

A **container node** has its own PID namespace. `stats --pid` takes a PID
as the node sees it, the container's, and reports both in every record:
`host_pid`, and `ns_pid`, the last `NSpid:` field of the process's
status (#157). It translates by walking the node's processes on the
host, keeping those in the container init's PID namespace. A process
`spawn` starts in a container node is tracked by the host PID of the
runtime's `exec` client, which is what `ps` and `kill` see.

### Globally-shared state (the parallel-deploy caveats)

Despite per-lab `flock` (see "Concurrency" above), some subsystems
touch host-global state without coordinating across labs. Two
parallel deploys that both exercise one of these can race:

- **`/etc/hosts`** is *not* in this list any more: `dns.rs` takes
  `state::hosts_lock()` (a flock on `labs/.hosts.lock`) around every
  rewrite of its managed section, so parallel labs with `dns hosts`
  serialise there.
- **`mac80211_hwsim`** — the module is host-global, but its radios
  are not shared: each lab makes its own over netlink, in one of its
  namespaces, so they hear one another and no other lab's (#176). The
  module is loaded (`radios=0`) once and never unloaded.
- **Default network namespace** — `mgmt host-reachable` adds a
  bridge, an address and a connected route to the *host* network
  namespace. The bridge name is hash-derived per lab. The subnet is
  claimed in the host registry (`<state>/host/allocations.toml`, #332):
  a second lab whose host-reachable mgmt subnet overlaps another lab's
  is refused before its first op (`mgmt-subnet-overlap`). Destroy, a
  failed deploy's rollback and `destroy --orphans` release the claim;
  `doctor` lists claims of labs that are gone and `doctor --fix`
  rebuilds the registry. Overlap with a route of the host's own (not a
  lab's) is not checked.
- **The `nlink-lab` process pool** — `nlink-lab ls --scan`
  walks `/run/netns` and `ip link show` from the host's POV; it
  doesn't take a global lock, so two `--scan` invocations can
  observe inconsistent intermediate states. Reads only — no
  mutation race.

Per-lab interface name allocation (`nl{hash8}` mgmt bridge,
`nm{hash8}<idx>` mgmt veth peers, `np{hash8}<idx>` per-network
veth peers, `nb{hash8}` bridges) is **not** a parallel-deploy
hazard: the hashes are djb2 over names which `--unique` makes
distinct. Collision probability over 100 parallel labs is ~5e-7.

## Adding a new NLL feature end-to-end

This is the contributor on-ramp. Worked example: **per-pair
impairment on shared networks** (Plan 128). The full diff is
`git show f366c0c`; this section walks through it as a tutorial.

### 1. Lexer (`parser/nll/lexer.rs`)

Question: do we need new tokens?

For per-pair impair, the answer was no — `delay`, `loss`, `rate`,
etc. are all existing keywords; `--` is `Token::DashDash` (already
used by point-to-point links); node names are just identifiers.

Usually not. Most words lex as `Token::Ident` and the parser matches
them in context with `eat_kw` / `check_kw` / `expect_kw`, so a new
property needs no lexer change. Only a word that must never be an
identifier gets its own token:

```rust
#[token("yourkeyword")]
YourKeyword,
```

Then add it to the `Display` impl (`lexer.rs`). A token that is a
statement keyword also needs an entry in `analysis/symbols.rs`'s
`STATEMENT_KEYWORDS` (a test checks that every one is reserved).

### 2. AST (`parser/nll/ast.rs`)

Add the structures the parser will produce. Per-pair impair added:

```rust
pub struct NetworkImpairDef {
    pub src: String,
    pub dst: String,
    pub props: ImpairProps,
    pub rate_cap: Option<String>,
}

// And an `impairments: Vec<NetworkImpairDef>` field on NetworkDef.
```

Literals are `Val<T>` (`parser/nll/value.rs`): typed and spanned
when the parser could read them (`Val<Duration>`, `Val<Percent>`,
`Val<Rate>`, …), deferred when they hold `${…}` interpolation, which
lowering resolves. Diagnostics point at the span.

### 3. Parser (`parser/nll/parser.rs`)

Hook into the existing block parser. For per-pair impair, this
went into `parse_network`:

```rust
} else if eat(tokens, pos, &Token::Impair) {
    net.impairments.push(parse_network_impair(tokens, pos)?);
}
```

Plus a new `parse_network_impair()` function that handles the
inner block.

For features that should be expanded inside `for` loops at parse
time, mirror the pattern in `parse_network_for()` (added in Plan
151): parse the body once, then expand for every loop value with
`interpolate()` substitution.

### 4. Lower (`parser/nll/lower.rs`)

Convert AST → typed runtime. For per-pair impair:

```rust
for imp in &net.impairments {
    network.impairments.push(types::NetworkImpairment {
        src: imp.src.clone(),
        dst: imp.dst.clone(),
        impairment: lower_impair_props(&imp.props),
        rate_cap: imp.rate_cap.clone(),
    });
}
```

Also extend `interpolate_network()` so top-level `let` variables
substitute into the new fields.

### 5. Types (`types.rs`)

The runtime form. Per-pair impair added:

```rust
pub struct NetworkImpairment {
    pub src: String,
    pub dst: String,
    pub impairment: Impairment,
    pub rate_cap: Option<String>,
}

// And `impairments: Vec<NetworkImpairment>` on `Network`.
```

Derive `Debug, Clone, Serialize, Deserialize`. The serialization
form is what state files persist.

### 6. Validator (`validator.rs`)

Add the rules the new feature requires. Per-pair impair added:

```rust
// Inside validate_impairment_refs():
//   - "network-impair-self-pair" — src != dst
//   - "network-impair-member"   — both src and dst are members
//   - "network-impair-needs-subnet" — network must have a subnet
```

Each rule emits a `ValidationIssue` with severity, rule name,
location, and message. Tests for these go in `validator::tests`.

### 7. Renderer (`render.rs`)

So `nlink-lab render` round-trips. Per-pair impair added:

```rust
for imp in &net.impairments {
    write!(out, "  impair {} -- {} {{", imp.src, imp.dst)?;
    // ... write props ...
    out.push_str(" }\n");
}
```

The round-trip property is `parse(render(t)) == t` (as a Topology),
and it is a test invariant: `tests/render_roundtrip.rs` checks it, and
that rendering is idempotent, for every example (its
`KNOWN_FAILURES` list is empty). An example that uses the new feature
is therefore its round-trip test. `fmt.rs` is token-level and needs no
change for a new keyword.

### 8. Deploy (`deploy/plan/`, `deploy/apply.rs`)

Deploy is plan + execute. The kernel side of a feature is almost
always a **declaration** that a pure planner adds to the node's
`nlink::facade::Stack`; nothing there touches the kernel:

- links, addresses, routes: `deploy/plan/network.rs`;
- traffic control (netem, `qdisc` blocks, rate limits, per-pair
  matrices, partitions): `deploy/plan/tc.rs`. Per-pair impair is
  `per_pair_sources` → `PerPeerImpairer::declare`, which resolves each
  destination's IP from the network's ports;
- nftables: `deploy/plan/nftables.rs`; WireGuard:
  `deploy/plan/wireguard.rs`.

Only when the feature is a new *kind* of host work (a namespace, a
daemon, a file) does it add an `Op` (`deploy/op.rs`: its `Stage`,
`key`, `inverse` for rollback, `describe`), emitted by
`plan/topology.rs` or `plan/mod.rs` and executed by
`deploy/apply.rs`'s `execute_one`, the only module that touches the
kernel. Its inverse is journalled (`deploy/rollback.rs`).

Declared state is reconciled for free: `apply` diffs the running
lab's plan against the new one, and `verify` reports drift, with no
feature-specific code. Helpers worth reusing: `build_netem` and
`build_qdisc` (`deploy/plan/qdisc.rs`), `node_handle_for`
(`deploy/mod.rs`). New TC or netlink primitives belong upstream in
`nlink`: file an issue there before adding netlink plumbing here.

### 9. Tests

Three layers:

- **Unit tests** for parser, lower, validator, render and the
  planner, in the same file as the code (`#[cfg(test)] mod tests`).
  They do not need root. `plan/mod.rs`'s tests assert what a topology
  declares (`stack_of(&plan, "node")`) without a kernel.
- **Root tests** in `crates/nlink-lab/tests/root/<area>.rs`, one test
  binary per area (`root-links`, `root-firewall`, `root-apply`, …;
  shared helpers in `tests/root/common/`): a
  `#[lab_test("examples/x.nll")]` (deploys the file, hands the test a
  `RunningLab`, destroys it) or a `#[tokio::test]` that starts with
  `if !privileged("name") { return; }`. Without CAP_NET_ADMIN and
  CAP_SYS_ADMIN they fail loudly, unless `NLINK_LAB_SKIP_ROOT_TESTS=1`
  (set in ci.yml's rootless lanes) makes them skip. `just
  test-integration` (`scripts/root-tests.sh`) builds them as you and
  runs each binary as root; integration.yml runs it in CI, then
  `scripts/lab-debris.sh` fails the lane on anything a lab left behind.
  - **In parallel** (#339): every binary runs four tests at once
    (`ROOT_TEST_THREADS`), except `root-host`, `root-frr` and
    `root-wifi`, which touch host-global state (`/etc/hosts`,
    host-reachable mgmt bridges, the subnet pool, macvlan parents,
    hwsim radios, FRR's run dirs, process-wide zombie checks) and run
    one test at a time. A new test that touches the host outside its
    lab's namespaces belongs in `root-host`.
  - **Names of their own**: a test's labs must not share a name, or a
    namespace prefix, with any other test's. `#[lab_test]` suffixes
    them; a plain test interpolates `format!("<tag>-{}",
    std::process::id())` with a tag no other test uses, or passes an
    example through `common::unique`. A unit test in
    `test_helpers.rs` enforces this. Cleanup sweeps never touch a
    namespace tagged for another lab.
- **Examples**: every `examples/**/*.nll` must parse
  (`test_all_nll_examples_parse` in `lower.rs`), plan
  (`every_example_plans` in `plan/mod.rs`), round-trip
  (`tests/render_roundtrip.rs`), stay `fmt`-clean (CI's `fmt --check
  examples`) and parse with the tree-sitter grammar (CI's tree-sitter
  job). Every ```` ```nll ```` block in `docs/` must parse and validate,
  and every relative link there must resolve (`tests/docs_examples.rs`;
  `nll-ignore` / `nll-no-validate` opt a fragment out).

### 10. Editors and the LSP

A new keyword reaches four more places, and two tests hold them
together:

| File | What |
|------|------|
| `editors/tree-sitter-nll/grammar.js` | The rule (then `tree-sitter generate`: CI diffs `src/`), plus a case under `test/corpus/` |
| `editors/tree-sitter-nll/queries/highlights.scm`, `editors/zed-nll/languages/nll/highlights.scm` | Highlighting (Zed uses the tree-sitter grammar) |
| `editors/vscode-nll/syntaxes/nll.tmLanguage.json` | `repository.keywords.patterns` |
| `crates/nlink-lab/src/analysis/symbols.rs` | `STATEMENT_KEYWORDS` (hover, completion), `BLOCK_KEYWORDS` (completion inside a block) |
| `crates/nlink-lab/src/analysis/locate.rs` | Only if the `Topology` field and the keyword are spelled differently (`source_word`) |

`tests/editor_keywords.rs` scrapes every keyword from the lexer and
the parser's `eat_kw`/`check_kw`/`expect_kw` calls and fails if the
VS Code grammar or `grammar.js` lacks one (or `grammar.js` spells a
keyword the language does not have); it also checks that both
`highlights.scm` files highlight the same words. `diff.rs` (what
`apply` compares) picks a new field up through `changed_fields` over
the serialized node, link or lab; a field that must *not* count as a
change goes in its skip list.

### 11. Documentation

| File | What |
|------|------|
| `CLAUDE.md` | Type list + feature paragraph + deploy-sequence list |
| `docs/NLL_DSL_DESIGN.md` | Syntax (the Grammar section too) + constraints + examples |
| `docs/USER_GUIDE.md` | How to use it |
| `docs/cookbook/<recipe>.md` | If the feature deserves a worked recipe |
| `examples/cookbook/<recipe>.nll` | Paired runnable example |
| `docs/cli/<cmd>.md` | Prose above the generated block if a CLI flag changed; `just docs-cli` regenerates the block (CI diffs it) |
| `CHANGELOG.md` | An `[Unreleased]` entry; a breaking change gets a `### Migration` one |

### 12. Plan file

Per-pair impair lived as `docs/plans/128-...md` with:

- Problem statement
- Proposed approach
- Test list
- File changes table

Plan files are removed once the feature is implemented (the doc
lives on as cookbook + reference). The plan's purpose is design
review.

## Where things live

When trying to fix a bug, start here:

| Symptom | First file to read |
|---------|--------------------|
| Parse error or surprising parse | `parser/nll/parser.rs` (look for the keyword) |
| AST → Topology mismatch | `parser/nll/lower.rs` |
| Validator rejects a valid topology (or accepts an invalid one) | `validator.rs` |
| Deploy fails in stage N | `deploy/plan/` for what was planned, `deploy/apply.rs` for what ran |
| `apply` reconciles wrong | `diff.rs` (diff engine) + `deploy/mod.rs:apply_diff()` |
| A crashed deploy left resources behind | `deploy/rollback.rs` + `netns_tag.rs` |
| Render round-trip drops a field | `render.rs` |
| Container nodes misbehave | `container.rs` |
| Spawned-process bookkeeping is wrong | `running.rs` + `state.rs` |
| Scenario timing off | `scenario.rs` |
| Benchmark assertion misfires | `benchmark.rs` |
| Wi-Fi setup fails | `wifi.rs` |

## Dependencies

| Dep | Purpose | Notes |
|-----|---------|-------|
| `nlink` | netlink (link, addr, route, neigh, TC, nftables, namespace, WG, XFRM) | Single upstream maintained by the same author. Bus factor 1. |
| `netring` | Zero-copy AF_PACKET TPACKET_V3 | Powers `capture`. |
| `tokio` | Async runtime | Everything async is `#[tokio::main]` or `#[tokio::test]`. |
| `clap` | CLI parsing | `derive` form. |
| `logos` | Lexer derive macro | Produces typed tokens. |
| `miette` | Pretty error diagnostics | Source spans, color, the `--help` line in errors. |
| `serde` + `toml` + `serde_json` | State serialization | JSON for `state.json` and `--json` output; TOML for the rendered `topology.toml`. |
| `thiserror` | Error enum derive | |
| `x25519-dalek` + `getrandom` | WireGuard keypairs | Used by lower.rs when `key auto`. |

## How nlink fits in

The boundary between nlink-lab and nlink:

- **nlink** owns the netlink wire format, message types, builders
  for typed configs (`HtbQdiscConfig`, `NetemConfig`,
  `FlowerFilter`, etc.), the connection abstraction
  (`Connection<Route>`, `Connection<Netfilter>`, ...), namespace
  handling, and high-level helpers (`PerHostLimiter`,
  `PerPeerImpairer`).
- **nlink-lab** owns the topology DSL, deploy sequence, scenario
  engine, benchmark runner, container management, and CLI.

When a new TC primitive is needed (e.g. per-pair impair before
0.15.1), the right place is to file an issue / PR in nlink first.
nlink-lab's deploy logic stays declarative; the netlink plumbing
lives upstream where other consumers can also use it.

## The daemon and its clients

`nlink-labd` serves every lab on the host behind one API; the CLI does
its own work (local first) and the desktop app and `top` use the
daemon.

- **One `Request` enum** (`crates/nlink-lab-shared/src/api/`, described
  in [API.md](API.md)) is every call. `Request::meta()` says who may make
  it (viewer or operator), whether it changes anything, whether it runs
  long, and what a disconnect does to it. Answers are a `Response`, or a
  stream of `StreamItem`s (an operation's `OpEvent` progress, a
  session's bytes) ending in one; subscriptions bring `Notification`s.
  The handshake checks `API_VERSION`.
- **Two transports, the same frames.** The unix socket
  (`/run/nlink-lab/api/api.sock`) multiplexes calls on one connection
  and decides the role from `SO_PEERCRED`/`SO_PEERGROUPS`; `ssh HOST
  nlink-labd dial-stdio` carries it elsewhere. Zenoh queryables
  (`nlink-lab/@rpc/<host>/{viewer,operator}`) serve the same requests,
  local-only unless `[zenoh.tls]` turns on mutual TLS and a generated
  access-control list; sessions (exec, shell, logs, capture, subscribe,
  export) stay on the socket.
- **Reads** go to `nlink_lab::ops::read`; **changes** to
  `nlink_lab::ops::mutate` — the functions the CLI calls — run as jobs:
  one queue per lab, on a thread of its own (a change can block it: the
  lab's lock waited for, a scenario or a benchmark run to its end). A
  job outlives its caller: `list_ops`
  shows it, `attach_op` replays its progress so far, `cancel_op` stops
  it (a deploy or an apply rolls back). Interactive sessions end with
  their connection.
- **The hub** rescans the state root and tails each lab's
  `events.ndjson`, so a lab the CLI deployed shows up within a second;
  it collects each lab's metrics and publishes the telemetry (Zenoh
  topics, HTTP `/metrics`).
- **The client** (`crates/nlink-lab-client`): `Endpoint` (unix, ssh,
  a command, Zenoh), `Client::call`, and `Client::start`, a `Call` with
  its events, cancel, detach, stdin, resize and signals.

Tests: `bins/nlink-labd/tests/serve.rs` (rootless) and `e2e.rs` (root:
deploys, both transports, the roles), and the app's `daemon_tests.rs`.

## The desktop app

`bins/gui` (`nlink-lab-gui`, iced 0.14) keeps every behaviour testable
without a window:

- **State changes in one place**: `reduce(&mut App, Message) ->
  Vec<Effect>` is pure; `effect::run(Effect) -> Task<Message>` does the
  I/O — loads and layouts on the blocking pool, the desktop's file
  dialogs, the daemon's calls and streams. The `Gui` host in `main.rs`
  keeps what cannot be pure: the terminal widgets, each a pty running
  this binary as a hidden `pty-bridge` to the daemon's `shell`.
- **One backend interface**, `Backend::Daemon(Client)` or
  `Backend::Fake` (`--demo` and the tests): calls, subscriptions
  (`Feed`, polled over Zenoh, which streams nothing) and sessions
  (`SessionItem`: data, progress, the end).
- **What it draws** comes from `crates/nlink-lab-view` (graph, layouts,
  scene, SVG — pure and golden-tested); `canvas.rs` only paints the
  scene. The source editor's problems are `nlink_lab::analysis`'s, the
  LSP's.
- **Tests, in tiers**: `reduce` tests run the Fake and settle effects
  synchronously; `ui_tests.rs` draws the screens headless (`iced_test`;
  `NLINK_LAB_GUI_SNAPSHOTS=DIR` keeps them as PNGs, worth looking at
  after a visual change); `daemon_tests.rs` runs an in-process
  `nlink-labd` — rootless, and as root against real labs (sessions,
  deploy and apply); `tests/packaging.rs` keeps the desktop entry,
  metainfo and release in step.

## CI

Forgejo Actions, in `.forgejo/workflows/`. Three files:

- **`ci.yml`** — every PR, every release tag and a weekly schedule
  (nothing after a merge: a PR must be up to date to merge, so its run
  already tested what lands). Lanes: `fmt`, `clippy` (both
  feature edges, `-D warnings`), `test` across
  `{default, --all-features, --no-default-features}`, `stress`,
  `docs` (rustdoc with `-D warnings`, plus the docs gate below),
  `deny` (cargo-deny: advisories, licences, sources), `msrv`,
  `stable-latest`, `cli-smoke` (`scripts/cli-smoke.sh`, rootless),
  `tree-sitter` (grammar conformance against every example) and
  `fuzz`.
- **`integration.yml`** — every PR. The root-gated suite, on a self-hosted
  runner with `CAP_NET_ADMIN` + `CAP_SYS_ADMIN`, then the daemon's
  end-to-end test and the desktop app's against real labs. These tests
  really create namespaces.
- **`release.yml`** — on a bare-semver tag. Asserts
  `Cargo.toml`'s version matches the tag, **refuses to release
  unless CI is green for that commit**, builds the binary tarballs
  (the CLI with the daemon, and the desktop app, each with an
  `install.sh`) and the flatpak bundle, and attaches them plus
  `SHA256SUMS`. `just release-prep VERSION` prepares the commit it tags.

`just ci` mirrors the rootless half locally; `just test-integration`
runs the privileged half.

The doc gate lives in `crates/nlink-lab/tests/docs_examples.rs`
and does two things: every ```` ```nll ```` block under `docs/`
must parse and validate (opt out with ```` ```nll-ignore ````, or
```` ```nll-no-validate ```` for a fragment), and every relative
markdown link in `docs/` and `README.md` must resolve. If you add
a doc, that test is what catches the typo in its links.

## Fuzz harness

There's a fuzz target at `crates/nlink-lab/fuzz/` (excluded from
the workspace). It targets the NLL parser. To run:

```bash
cd crates/nlink-lab/fuzz
cargo +nightly fuzz run fuzz_parse
```

Findings should be added as unit tests (don't just commit a
corpus entry — the bug should be reproducible from `cargo test`).

## Style

Some non-obvious choices worth knowing:

- **No `.unwrap()` on user input.** Internal asserts are fine
  (`get_link()` of a name we just created). User-facing parsers
  must `Result`.
- **`map_err` to a domain Error variant** at every nlink call
  site. The user shouldn't see a `nlink::Error::InvalidMessage`
  with no context.
- **New deploy work goes in a planner, not in `apply.rs`.**
  `deploy/plan/` must stay pure — no kernel calls, no host reads —
  so `--dry-run` and `verify` keep telling the truth. If a
  stage is missing, add a `Stage` variant and update the table in
  this document and in `CLAUDE.md`.
- **`#[allow(dead_code)]` is rare.** One exists for a test
  helper; everything else gets removed if unused.
- **`unsafe` is only for libc syscalls** (`flock`, `kill`, fd
  conversion). 6 blocks total. New `unsafe` should justify itself
  in a comment.

## Where to ask questions

Before opening a PR for a non-trivial change:

- **Design questions**: open a discussion / draft a plan file in
  `docs/plans/`. The recent plans (128, 150–154) are good shape
  references.
- **nlink-side concerns**: file in [nlink](https://git.marcpardo.eu/marcpardo/nlink)
  directly. Plan 128 has a good example of nlink-lab proposing a
  helper to nlink.
- **Build/CI/tooling**: PR welcome; small fixes don't need a plan.

## Where to NOT touch (yet)

- The daemon (`bins/nlink-labd/`) is downstream of the library: if
  you're adding a new topology feature, it follows. A view both the CLI
  and the daemon show belongs in `nlink_lab::ops::view`, an operation
  both run in `nlink_lab::ops::mutate`.
- The desktop app (`bins/gui/`) is experimental, not on the
  supported-surface list — see [GUI.md](GUI.md). Its state changes
  only in `reduce` (plain tests), and its screens are drawn headless in
  `ui_tests.rs`; what it draws comes from `crates/nlink-lab-view`.

## See also

- [INSTALL.md](INSTALL.md) — getting a build onto a host
- [USER_GUIDE.md](USER_GUIDE.md) — for end users
- [NLL_DSL_DESIGN.md](NLL_DSL_DESIGN.md) — the language itself
- [GUI.md](GUI.md) — the daemon, `top`, and the desktop app
- [COMPARISON.md](COMPARISON.md) — vs containerlab
- [plans/](plans/) — design proposals (active and historical)
