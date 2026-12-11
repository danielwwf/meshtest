# Findings — 2026-12-11

All targets are our own infrastructure; tests were announced. Names are
generic: `mesh` = public WS endpoint via CDN edge, `origin relay` = direct
relay connection (no CDN), `cluster` = established public XRPL WS reference.

## 1. Cheap mix — single probe

A single generator box saturates its own event loop at ~131k RPC/s offered
before the mesh shows any wear (0 errors, p95 ≤ 250 ms at 131k/s). NIC
utilization at that point: ~0.11 Gbit/s — not a factor. Single-box cheap
testing cannot find the mesh ceiling; that's why the fleet exists.

## 2. Cheap mix — distributed fleet (2 generators)

60 s steps, 8 workers per box, via CDN edge:

| Aggregate target | Result |
|---|---|
| 50k/s | 2.98M offered, 0 failed, p95 25–50 ms |
| 150k/s | 8.95M offered, 0 failed, p95 50 ms |
| **200k/s** | **11.94M offered, 0 failed, p95 50–100 ms, p99 100–250 ms** |
| ~250k/s | shed onset: 1.17M failed — `slowDown`, 5 s queues/timeouts, 120k connection kills, plus `noNetwork` bursts (backend node briefly lost sync; self-recovered) |

Recovery probe 20 s after the shed: 100% clean at 10k/s.

**Sustained cheap ceiling: ~200k RPC/s aggregate through the CDN.**
No edge layer (CDN, per-IP limits, connection caps) fired before the node's
own overload signals. Degradation is graceful (`slowDown` first).

## 3. Heavy mix — single probe, sawtooth

- Sustained **3,420/s over 10 minutes, 2.05M requests, 100% success,
  p95 250 ms** — identical on CDN edge and origin relay.
- Breaking point 5.8–7.7k/s; confirms at 4–5k/s fail on timeouts.
- Server-side (operator's telemetry): execution p95 ~5 ms, 0 errors, 12% CPU.
  The queue forms at the outbound socket, not in execution.

## 4. Superheavy mix

- Sustained ~40–46/s; breaking point ~58–62/s; identical via edge and origin.
- bimodal p50 (25 ms ↔ 2.5 s) = relay cache hit/miss.
- This class (history pulls, state-tree walks) is what forces every public
  provider into aggressive per-client limits. ~85x below heavy, ~3,000x below
  cheap.

## 5. Replay mix — the realistic one

Pool: 3,965 most-active accounts harvested from 200 recent ledgers, plus 4
verified live XRP books (USD/BTC/EUR/RLUSD issuers) and their AMMs.
Weights: account_info 25, account_tx 15, account_lines 12, book_offers 15,
ledger 10, ledger_current 8, fee 5, server_info 5, ping 3, account_objects 2.

Side-by-side at 500/s, 25 s, same generator box (sequential runs):

| | mesh | cluster |
|---|---|---|
| success | 84.2% | **97.6%** |
| p95 | 5000 ms | 1000 ms |
| `internal` errors | **669** (account_lines 599, book_offers 62, account_objects 8) | **0** |
| timeouts | 936 | 83 |

**The first profile where the mesh clearly underperforms the reference.**
Cold-state reads (random real accounts instead of a warm handful) trigger
`internal` errors on the mesh under concurrency — sequentially probed, the
same accounts answer fine. Points at the relay↔node state-fetch path under
parallel cold misses, not at account data itself.

Sawtooth limit run (replay mix, via CDN edge, 3 cycles + 60 s confirm):

- **Sustained: 25 RPC/s clean** (100% success, p95 250 ms, confirmed hold)
- First breaking point: 18–29 RPC/s (cold caches break earlier)
- For scale: the reference cluster held 97.6% success at 500/s of the exact
  same replay profile from the same generator — a ~20x headroom gap on
  realistic traffic.

For contrast, the `heavy` mix (same call classes, five warm high-activity
accounts) sustains 3,420/s on the mesh. The gap between 3,420/s warm and
25/s cold is the cost of uncached state fetches on the relay↔node path.

## 6. Protocol trivia worth knowing

The cluster's reporting-mode backends answer `ledger_current` with the
*last validated ledger* shape (`ledger_index`, `ledger_hash`, `validated`)
instead of `ledger_current_index`. Both are sane; validators should accept
either when comparing infrastructures.

## Open questions for the mesh side

- Where exactly do cold account_lines reads turn into `internal` under
  concurrency — relay queue timeout, node state cache miss handling, or
  per-connection job queue?
- Does the heavy/replay ceiling move with node-side tuning (queue sizes,
  worker count, ledger cache)?
- At ~250k/s cheap the backend briefly reports `noNetwork` — what loses
  sync first, and is that threshold tunable?
- Server-side latency histograms for the same windows would close the loop.
