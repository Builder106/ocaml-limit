# JOURNAL: OCaml LOB

> random notes on decisions, pivots, bugs, and whatever else is worth remembering later.
> newest stuff at the top.

## 2026-11-06: added QCheck to the Dockerfile and switched to quick_stat #ci #fix

both the amd64 and arm64 CI builds blew up with `Error: Library "qcheck" not found`, completely forgot to put `qcheck` and `qcheck-alcotest` into the `Dockerfile` `opam install` step :/

added both packages and while i was in there switched `bench/bench_suite.ml` over to `Gc.quick_stat ()` since OCaml 5.6 deprecated `Stdlib.Gc.stat`.

## 2026-11-06: built a latency benchmark suite across synthetic order flows #feature #decision

put together a benchmark suite in `bench/` and `bin/bench.ml` to get latency percentiles (`p50` up to `p99.99` plus min/max/mean/stddev) across 9 synthetic flows, like quoting, a 200-level book, multi-level sweeps, IOC/FOK, cancel churn, icebergs, ITCH/OUCH parsing, and wire-to-engine ingestion.

also moved `cancel_find_and_remove` to top level in `lib/engine.ml` so queue cancels stop allocating closures. split throughput/alloc checks from per-op latency sampling too so they don't mess with each other, core engine paths are at zero minor-heap allocs and binary decoders stayed under 512 B/payload :)

## 2026-11-06: wrote standalone ITCH 5.0 and OUCH 5.0 payload decoders #feature #decision

wrote decoders for all 23 Nasdaq ITCH message layouts plus OUCH 5.0 (8 requests, 17 responses). they give back typed records, keep integer price scales and unsigned wire bits as-is, and use immutable zero-copy slices for text.

OUCH appendages get validated structurally once then decoded lazily on demand, keeping unknown tags and duplicates around. feed framing, session I/O, and engine submission still sit outside the matching core. decoding isn't zero-alloc tho, so there's a 512-byte guard on the main add/enter paths.

## 2026-11-06: added QCheck invariant tests and caught two book bugs #test #decision

hooked up QCheck property tests for insertion, cancellation, and execution across limit, post-only, IOC, FOK, and iceberg orders, and they caught two actual bugs right away.

reloaded icebergs were keeping `Filled` from the exhausted passive record instead of flipping back to `Active`. and when an exhausted side pushed `best_level` to `sentinel_level`, newly linked levels could detach from the rest of the doubly linked list, so i added `root_level` to `book_side` to keep the sorted list anchored.

## 2026-10-25: brought the server back and turned the dashboard into a queue ladder #decision #pivot

with the micro VM retired the live demo lost its backend, and `app.js` had just been making up prices, latency, position, and P&L on its own lol. dug `bin/server.ml` back out of git history, wired it up to `lib/`, and threw it in a container behind Tailscale Funnel. snapshots send each level's FIFO queue now, and throughput comes from timing `perf_test` on startup instead of fake random "risk alerts".

the bot quotes on a 50-tick grid so orders stack cleanly, visitor orders gotta use that grid within 1,000 ticks of mid. once a side passes 120 orders the bot cancels the oldest order at the farthest level so we don't blow past the fixed node pool or price index (since it never drops a level).

rebuilt the UI while i was at it cause the light grey tiles and all-monospace look had drifted way too close to EconOS. went with a black Bloomberg-style screen with amber labels, numbered functions, and a GO key. middle is a fixed price ladder showing each level's queue where fills eat blocks from the front and visitor orders get outlined with their place in line, keeps rows from jumping around every time a new best price shows up.

still gotta re-record the old light/dark demos and README gifs to match :/

## 2026-10-20: disabled the retired VM deploy job #ci #decision

the Oracle Cloud Always-Free E2.1.Micro VM in `us-phoenix-1` got retired, so `deploy-vm` in `deploy.yml` started failing SSH auth on every run. turned it off with `if: false` and left the GHCR multi-arch builds and tests running.

## 2026-09-16: made the throughput regression floor less flaky #test #decision

shared-core micro VMs lose CPU slices to noisy neighbors and hypervisor jitter, so single throughput trials kept flaking for no reason. changed `perf_test` to take the best of three 100k-order runs against a 0.40 Mops/s default floor (can override with `OCAML_LOB_THROUGHPUT_FLOOR`).

## 2026-08-29: restricted Vercel deploys to main and staging #decision

locked Vercel deploys down to `main` and `staging` using `git.deploymentEnabled` instead of `ignoreCommand`, the old command kept leaving annoying canceled deployment entries for every other branch.

## 2026-08-23: fixed Bisect coverage reporting and a broken CAS fixture #decision

reworked Bisect coverage to run the test binaries directly with explicit `BISECT_FILE` paths and merge outputs, checking each `lib/` file individually instead of one aggregate node so 100% actually means every line.

also ripped out the old synthetic CAS fixture cause it corrupted the queue tail and could spin forever, an invalid tail fails loudly now. uninstrumented perf tests passed on the Linux ARM64 VM, keeping coverage out of the throughput gate since instrumentation tanks hot-path speed.

## 2026-07-24: added IOC and FOK order types #feature #milestone

added Immediate-Or-Cancel (IOC) and Fill-Or-Kill (FOK) orders to the matching engine. FOK walks opposing levels without allocating to check if the whole order can fill before touching the book, rejects if there isn't enough size. IOC fills whatever resting liquidity is there and cancels the rest.

hot-path GC allocs stayed at zero (18M-38M ops/sec, <1μs p99 latency) :)

## 2026-05-11: split the frontend onto Vercel and kept the engine on the VM #decision

moved the dashboard over to Vercel (`ocaml-lob.vercel.app`) while the OCaml engine stayed on the Oracle VM (`ocaml-lob.duckdns.org`) serving SSE and `POST /order`, with permissive CORS on Dream for cross-origin requests. keeps the engine on a box i control while putting the static site on a CDN.

## 2026-05-11: switched multi-arch builds to two native runners after QEMU choked #decision #pivot

brought back `linux/amd64` and `linux/arm64` publishing with two parallel native runners (`ubuntu-24.04` and `ubuntu-24.04-arm`), pushing by digest then merging into one manifest list.

first try ran both on an x86 runner with QEMU emulating arm64, and the single-threaded alloc-heavy OCaml compiler took 30+ min there vs ~3 min on amd64 :( native runners got total wall time back down to ~3 min without weird per-arch tags.

## 2026-05-11: found the WebSocket hang inside gluten_lwt and switched to SSE #incident #pivot #milestone

all those "container Up, URL hangs" failures turned out to be inside `gluten_lwt`'s `write_loop_step` below our code. when a WebSocket disconnected gluten kept trying to flush queued frames to the dead socket, catching each write exception and retrying right away without yielding until a core pegged at 100%.

before catching that i'd tried switching `Lwt.choose` to `Lwt.pick`, wrapping sends in `try%lwt ... with _`, and moving producers to a pull ring, and it STILL wedged even after a clean disconnect with zero queued frames. a `SIGUSR1` stack dump finally caught it. swapped WebSockets for SSE over HTTP chunked encoding so closing skips `close_websocket`, demos recorded in 2.3 min straight with zero restarts :D

## 2026-05-11: wired up a SIGUSR1 stack dumper to catch the live hang #decision #incident

even after the `Lwt.pick` and `try%lwt` fixes the live VM kept wedging, up 5 hours at load 1.0, zero requests served for over 2 hours, 307 unanswered sockets piled up upstream.

reading the code wasn't showing anything else, so i added a `SIGUSR1` handler to dump the callstack and GC stats into `docker logs` via `kill -USR1 $(docker inspect --format '{{.State.Pid}}' ocaml_lob)`. grabbing that dump before restarting the container caught `gluten_lwt` spinning and finally ended a multi-day hunt.

## 2026-05-10: tests existed, nobody ran them, and an OCaml scoping bug shipped #incident #decision

a nasty scoping bug in `engine.ml` sat in prod for days. in OCaml `let ... in` keeps going past semicolons until the outer expression closes, so in `submit`'s rest path and `fill_loop`'s iceberg reload, the `pl_total_qty` and `pl_order_count` increments plus the `was_empty` resurrection check got swallowed into the `else` branch's `let-in` body.

whenever `tail_idx = -1` (new levels and resurrections) they just never ran, letting `pl_total_qty` go negative and letting aggressive orders blow right past resurrected levels. benchmark never noticed since it doesn't read `pl_total_qty`.

wrapped both branches in `begin/end`, added regression tests (`Sweep across levels` and `Level resurrection`), and wired `dune build` + `dune runtest` into CI before image builds so broken stuff gets caught before shipping.

## 2026-05-10: an 8192-slot price table froze the VM after three hours #incident #decision

container still said "Up" while completely frozen after the demo bot filled up all 8,192 slots in the price index. as the bot's mid-price drifted it kept adding new levels, and `Price_index` used an unbounded linear probe in `add_aux`, so once full the next submit spun forever, pegging a 1/8 OCPU at 100% and freezing Lwt.

bounded the probe (`add_aux` raises `Failure` on overflow, `find_aux` raises `Not_found`) and bumped default capacity to 65,536 (~16k distinct prices at 25% load, ~512 KB per side).

## 2026-05-10: got hot-path allocation down to zero #decision #milestone

shaved matching hot-path allocation down from ~16 bytes/order to zero one piece at a time: pre-allocated `Ok ()` wrappers, swapped `find_opt` for `find` + `exception Not_found` to dodge `Some` boxing, moved `fill_loop` to top level, replaced `max_binding_opt` tuple boxing with an intrusive DLL of price levels, kept exhausted levels around for resurrection instead of rebuilding tree spines with `Map.remove`, and replaced `Map.Make(Int)` with an open-addressing hash table.

at 1M orders the benchmark hit 0 bytes/order, 17.6 Mops/s in bench, 38 Mops/s in clean `perf_test`, and 0.95 μs p99 :D btw `bin/diag.ml` tracks allocs with `Gc.minor_words` instead of `Gc.minor_collections` because `Gc.stat` allocates a 17-field record and triggers minor flushes.

## 2026-04-07: first scaffold: engine, server, and Bloomberg-style dashboard #milestone

first four commits put together the price-time-priority matching engine, an analytics server with realtime messaging, benchmarks/tests, and a Bloomberg-style dashboard. that dark look with green bids and red asks stuck around for the favicon, social card, and banner.
