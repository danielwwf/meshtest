# meshtest

Methodology, tooling design, and measured results from load-testing a
distributed XRPL WebSocket mesh ("the mesh") — a public-infrastructure RPC
relay layer in front of live mainnet nodes.

Everything here is infrastructure-owned: the load generators, the mesh, and
the dashboard are ours. All tests are announced and run against our own
whitelisted sources. This repo intentionally contains **no endpoints, IPs,
hostnames, or credentials** — components are referenced by generic names.

## Components

| Name | Role |
|---|---|
| `mesh` | the public WS endpoint under test, fronted by a CDN edge |
| `origin relay` | direct connection to one relay, bypassing the CDN edge |
| `cluster` | an established public XRPL WS service, used as reference implementation |
| `dashboard host` | runs the limit-finder engine, the fleet orchestrator, and serves the live dashboard |
| `generator-1`, `generator-2` | two VPS boxes that generate load from the public internet |

## Tooling design

**Limit-finder engine** (`load-check.mjs` + `load-worker.mjs`)
A sawtooth probe: ramp load ×1.5 until the target degrades, back off until it
recovers, ramp again with a finer step, then confirm the highest level with a
sustained hold. Health is judged per window on *settled* requests only
(in-flight ≠ failure), with an 80% responsiveness floor, a p95 latency ceiling,
and a "generator honesty" brake that stops the run when the local probe —
not the target — is the bottleneck. Load is produced by a pool of worker
threads, each owning its own WebSocket connections, so a single Node event
loop never masks the target's limits.

**Fleet orchestrator** (`fleet-run.mjs`)
Starts standalone generators on remote boxes over SSH, streams their 5 s JSON
ticks back, and forwards them into the engine's token-guarded ingest endpoint.
The dashboard shows every source live plus the fleet aggregate.

**Replay pool harvester** (`harvest-pool.mjs`)
Samples recent validated ledgers and extracts the most active accounts, plus
verifies which major XRP/<issued> books and AMM pools are actually live. The
result (`pool.json`) parameterizes the `replay` mix so load tests hit real
data shapes instead of a handful of synthetic accounts.

## Traffic mixes

| Mix | Contents | Measures |
|---|---|---|
| `cheap` | ping / fee / ledger_current | raw pipeline throughput |
| `heavy` | account_info, account_lines, book_offers, server_info | typical dapp state reads |
| `superheavy` | account_tx, account_objects, ledger_data, full ledgers | worst-case legal reads |
| `replay` | realistic weighted profile over a harvested pool of ~4,000 real accounts + live books | closest to real public traffic |

All requests are read-only. Responses are validated per command (a wrong or
malformed payload counts as a failure, not as throughput).

## Headline results (2026-12-11)

- **Cheap, distributed:** 200k RPC/s aggregate sustained, 100% clean through
  the CDN edge (11.9M requests, p95 ≤ 100 ms). Shed onset between 200–250k/s,
  signalled server-side via `slowDown` → timeouts → connection kills.
  Self-recovery in seconds.
- **Heavy:** ~3.4k/s sustained, 100% over 10 min (12.3M/h), CDN and origin
  identical — the edge is not the bottleneck.
- **Superheavy:** ~40/s sustained; breaking point ~58–62/s.
- **Replay (real traffic shapes):** the first profile where the mesh
  underperforms the reference cluster clearly — see FINDINGS.md.

Full numbers, tables, and open questions: [FINDINGS.md](FINDINGS.md)
