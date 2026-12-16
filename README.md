<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.png">
  <img alt="OCaml LOB: a limit order book and matching engine in OCaml 5. Beside the name, each price level is drawn as its queue of resting orders, oldest first, with the two oldest asks at the best price filled by a market buy." src="assets/banner-dark.png">
</picture>

# OCaml LOB

[![CI](https://github.com/Builder106/ocaml-limit/actions/workflows/deploy.yml/badge.svg)](https://github.com/Builder106/ocaml-limit/actions/workflows/deploy.yml)

OCaml LOB matches buy and sell orders by price, then by arrival time at each price. In the [live dashboard](https://ocaml-lob.vercel.app/), each price row shows its queue of resting orders. Click a price and send an order to see where it joins the book.

![The OCaml LOB dashboard showing bid and ask queues, the order ticket and recent fills](assets/screenshot.png)

<details>
<summary>Watch an order join the bid queue</summary>

![A buy order joins the back of the best bid queue and the ticket shows its place in line](assets/demos/02-manual-entry.gif)

</details>

## How an order reaches the book

The dashboard sends orders over HTTP and receives book snapshots and fills over a separate Server-Sent Events connection. The placement response reports how much filled immediately. A resting order can fill later as other orders arrive.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/diagrams/order-flow-dark.png">
  <img src="assets/diagrams/order-flow.png" alt="The dashboard subscribes to events and posts an order. The Dream server submits it to the matching engine and returns the order ID and immediate fill quantity. Book updates and trades arrive over the event stream." width="707">
</picture>

[Diagram source](assets/diagrams/order-flow.html)

The [engine](lib/) supports limit, market and iceberg orders with pre-trade checks. Immediate-or-cancel (IOC) fills what it can and cancels the remainder. Fill-or-kill (FOK) requires the full quantity to be filled immediately. The demo has a separate set of limits on visitor orders.

## Run locally

Use opam with an OCaml 5 switch.

```bash
opam install --deps-only --with-test -y .
opam install -y dream yojson lwt_ppx
dune build
dune runtest
dune exec bin/server.exe
```

Open http://localhost:8080/. The demo bot starts automatically.

## Benchmarks

```bash
dune exec bin/bench.exe -- --quick
```

The suite reports throughput, allocations and latency percentiles for workloads such as queue churn, multi-level sweeps and feed decoding. Use `--help` to see how to select a workload or change the sample size.

## Deployment

Passing tests gate the native amd64 and arm64 builds. The [workflow](.github/workflows/deploy.yml) merges both images into one manifest before the deploy job runs.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/diagrams/deployment-flow-dark.png">
  <img src="assets/diagrams/deployment-flow.png" alt="A failed test stops the workflow. Passing tests start native amd64 and arm64 builds in parallel. Both feed a manifest merge, which gates deployment." width="880">
</picture>

[Diagram source](assets/diagrams/deployment-flow.html)

[Engine internals](ONBOARDING.md) · [Contributing](CONTRIBUTING.md) · [Recording demos](e2e/README.md) · [MIT license](LICENSE)
