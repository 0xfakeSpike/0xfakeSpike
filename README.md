# Hi, I'm Spike

Backend engineer, mostly Go. Five years in production, four of them in Web3 infrastructure: zk-rollup sequencing at [zkBNB](https://github.com/bnb-chain/zkbnb), a Solana trading backend at a centralized exchange, a Bitcoin indexer, and now agent runtimes.

[X](https://x.com/0xfakeSpike) · [Email](mailto:isyiming.zhang@icloud.com)

## Ollupi

[**Ollupi**](https://github.com/0xfakeSpike/ollupi) is a Go runtime for **agent cloud services**: many users' agents on shared infrastructure, with every step written to the database before it runs. An idle session costs only rows, a crash resumes where it stopped, and an interrupted tool call never runs twice. Shards, per-user slots and quotas keep one heavy user off the others; commands and files go through `sandbox.Box` — Seatbelt on the host, a [Mac runner](https://github.com/0xfakeSpike/ollupi-sandbox-macos) over HTTP, or a cloud sandbox.

On an 8-core M1, v0.35.19: 50,000 parked sessions in 68 MiB, 4,096 active at 94 turns a second with no failed turns, and 30 random `kill -9`s with no tool call run twice. It ships as a Linux Docker image (`ghcr.io/0xfakespike/ollupi`) and as the [macOS app](https://github.com/0xfakeSpike/ollupi-desktop).

[Benchmarks](https://github.com/0xfakeSpike/ollupi/tree/main/bench) · [Docs](https://0xfakespike.github.io/ollupi-docs/) · [coding-standards](https://github.com/0xfakeSpike/coding-standards)

## Writing

Long-form on [X](https://x.com/0xfakeSpike), mostly Chinese, some English:

- [是不是伪命题？高并发的 Agent 不在你的电脑上](https://x.com/0xfakeSpike/status/2128907370441089319) · 2026-12-05
- [Agent 架构设计与事件驱动模式](https://x.com/0xfakeSpike/status/2124526855823004004) · 2026-11-22
- [China Is Putting Open Weights Under Export Control](https://x.com/0xfakeSpike/status/2121810002226876553) · 2026-11-15
- [Stop Running Agent Benchmarks Yourself](https://x.com/0xfakeSpike/status/2121540163352580601) · 2026-11-14
- [AI 时代到来，你的用户画像的价值会被谁赚走？](https://x.com/0xfakeSpike/status/2120517429550006559) · 2026-11-11 · [中文](https://0xfakespike.github.io/ollupi-docs/zh/articles/user-profile) / [English](https://0xfakespike.github.io/ollupi-docs/articles/user-profile)
- [水在青天云在瓶：agent 的身首错位现象](https://x.com/0xfakeSpike/status/2119341398269083908) · 2026-11-08 · [中文](https://0xfakespike.github.io/ollupi-docs/zh/articles/head-in-the-cloud) / [English](https://0xfakespike.github.io/ollupi-docs/articles/head-in-the-cloud)
- [Agent 的 C10K 时刻](https://x.com/0xfakeSpike/status/2117838116614725755) · 2026-11-04

## Production experience

- **zkBNB** — maintained the backend: sequencing, deterministic state execution, proof orchestration, BNB Chain settlement. Second-largest contributor by commits.
- **Solana trading** — owned backend architecture, implementation, APIs, and initial production operation for a trading product at a centralized exchange.
- **Wallets** — multi-chain wallet execution, key-custody migration, and cross-chain fund flows.

## Open to work

Backend roles in agent infrastructure and developer tooling, Web3 infrastructure, and privacy-preserving trading.
