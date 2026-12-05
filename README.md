# Hi, I'm Spike

I'm a backend engineer, mostly in Go. I build systems that have to keep their state correct when things fail: zk-rollup sequencers at zkBNB, a Solana trading backend at a centralized exchange, a Bitcoin indexer, and now agent runtimes.

I have 5 years of production experience, 4+ of them in Web3 infrastructure. These days most of my work is [Ollupi](#what-im-building-now-ollupi), a Go runtime for running many people's agents as a cloud service, and I write about agent architecture and deployment on [X](https://x.com/0xfakeSpike).

[X / Twitter](https://x.com/0xfakeSpike) · [Email](mailto:isyiming.zhang@icloud.com)

## What I'm building now: Ollupi

[**Ollupi**](https://github.com/0xfakeSpike/ollupi) is a Go framework for **agent cloud services** — running many users' personal agents on shared infrastructure. Instead of a VM or container per agent, it pools the runtime and persists each agent's state: every step is written to the database before it runs, and no scheduling state lives in memory.

### What it buys

- **Inactive sessions cost nothing.** A session waiting on a user, an approval or a subagent leaves the execution pool and remains only as database rows.
- **Recoverable at any moment.** After a restart, a release or a crash, sessions continue where they stopped. Tool calls distinguish `pending` from `inProgress`, so a payment or a message is never executed twice.
- **Controlled concurrency.** Slots in one pool, model calls limited per connection to match the provider's account quota; bursts queue instead of failing.
- **Multi-user and sharded.** One database is one shard; a lease keeps a single writer, a standby takes over when it exits, and each user gets their own slots, quota and sandbox. Commands, files and MCP servers go through `sandbox.Box`: macOS Seatbelt locally, a standalone [Mac runner](https://github.com/0xfakeSpike/ollupi-sandbox-macos) over HTTP when the work needs a real machine, or a cloud sandbox that takes implementing the same interface.
- **Runs as a service, not a library.** Clients reach it over a session protocol; the Linux Docker image (`amd64` and `arm64`, `ghcr.io/0xfakespike/ollupi`) runs on a NAS or any host, and Ollupi Desktop runs the same engine on a Mac.
- **Measurable, not just benchmarked.** Besides the scheduling and persistence benchmarks below, the repo runs Ollupi on Terminal-Bench 2.0 tasks through Harbor, to compare each version of the runtime with the last.

### Measured on v0.35.19

On Ollupi v0.35.19 (2026-12-05), 27 workloads run one at a time on an 8-core M1 with 16 GB of RAM, one SQLite database and simulated models and tools, one run each:

| Test | Result |
| --- | --- |
| 50,000 parked sessions | 68.3 MiB of resident memory and about 8 KB of disk each, against 17.7 MB per session for one process per agent |
| 512 → 4,096 active sessions | Turn p50 17.2 s → 40.7 s and 94 turns a second at the top; 36,864 turns across six concurrency levels, none failed |
| 3,000 turns submitted at once, quota 256 | All complete in 182.3 s with no 429s |
| One user filling every slot | With a 64-slot per-user limit, other users wait 8 ms instead of 254.3 s |
| 30 random `kill -9`s | All 600 turns completed, none of the interrupted tool calls ran again |
| The same 4,096 sessions on 1, 2 and 4 shards | 93.5, 108.6 and 120.1 turns a second |

The [method and raw results](https://github.com/0xfakeSpike/ollupi/tree/main/bench) are in the repo, including the [comparison against pi, pi-durable and DeepSeek Harness](https://github.com/0xfakeSpike/ollupi/tree/main/bench/compare) measured on v0.18.0; the [docs site](https://0xfakespike.github.io/ollupi-docs/) covers the protocol and client development in Chinese and English.

### Related projects

- [**Ollupi Desktop**](https://github.com/0xfakeSpike/ollupi-desktop) is the macOS app built on Ollupi: approvals and permission policies, scheduled tasks, memory, a browser the agent and the user share, file / git / terminal panels, a context-usage panel, GitHub workspace clones, and a Feishu bot for working from your phone.
- [**ollupi-sandbox-macos**](https://github.com/0xfakeSpike/ollupi-sandbox-macos) is the Go runner that lends Ollupi a Mac: managed workspaces with GitHub checkouts, fixed-command jobs, files and Seatbelt-sandboxed commands over HTTP. Loopback for Desktop, TLS for a server on another host.
- [**coding-standards**](https://github.com/0xfakeSpike/coding-standards) is a Claude Code skill that holds agents to an opinionated set of engineering rules — 1,676 of them, in Chinese and English. *Now it's the AI's turn to suffer.*

## Writing

New long-form pieces go on [X](https://x.com/0xfakeSpike), mostly in Chinese, some in English. Both languages of the essays with a docs version are on the [docs site](https://0xfakespike.github.io/ollupi-docs/articles/).

| Date | Piece | Links |
| --- | --- | --- |
| 2026-12-05 | 是不是伪命题？高并发的 Agent 不在你的电脑上 | [X Article](https://x.com/0xfakeSpike/status/2128907370441089319) |
| 2026-11-22 | Agent 架构设计与事件驱动模式：从「循环推着走」到「事件扛起状态」 | [X Article](https://x.com/0xfakeSpike/status/2124526855823004004) |
| 2026-11-15 | China Is Putting Open Weights Under Export Control. Will Chinese Labs Keep Open-Sourcing? | [X Article](https://x.com/0xfakeSpike/status/2121810002226876553) |
| 2026-11-14 | Stop Running Agent Benchmarks Yourself: $116,000 a Round, and the Number Still Won't Hold | [X Article](https://x.com/0xfakeSpike/status/2121540163352580601) |
| 2026-11-11 | AI 时代到来，你的用户画像的价值会被谁赚走？ | [X Article](https://x.com/0xfakeSpike/status/2120517429550006559) · [中文](https://0xfakespike.github.io/ollupi-docs/zh/articles/user-profile) · [English](https://0xfakespike.github.io/ollupi-docs/articles/user-profile) |
| 2026-11-08 | 水在青天云在瓶：agent 的身首错位现象 | [X Article](https://x.com/0xfakeSpike/status/2119341398269083908) · [中文](https://0xfakespike.github.io/ollupi-docs/zh/articles/head-in-the-cloud) · [English](https://0xfakespike.github.io/ollupi-docs/articles/head-in-the-cloud) |
| 2026-11-04 | Agent 的 C10K 时刻 | [X Article](https://x.com/0xfakeSpike/status/2117838116614725755) |

Older posts on my archived blog, `0xfakespike.github.io`:

- [AMM math, from CPMM to DLMM](https://0xfakespike.github.io/#/ammcpmmdlmm)
- [Iceberg: a privacy swap built on ZK mixing](https://0xfakespike.github.io/#/iceberg-zkswap)
- [Parsing of the AVM](https://0xfakespike.github.io/#/parsing-of-the-avm)

## Production experience

- **zk-rollup:** Maintained the backend of [zkBNB](https://github.com/bnb-chain/zkbnb), including sequencing, deterministic state execution, proof orchestration, and BNB Chain settlement. I'm the project's second-largest contributor by commits.
- **Solana trading:** Owned the backend architecture, implementation, APIs, and initial production operation of a Solana trading product at a centralized exchange.
- **Wallets and funds:** Worked on multi-chain wallet execution, key-custody migration, and cross-chain fund workflows.

## Open source

| Project | What it is |
| --- | --- |
| [**atomicals-go**](https://github.com/atomicals-community/atomicals-go) | Crash-safe, fork-aware Atomicals indexer for Bitcoin that runs on a pruned node with PostgreSQL. Includes an FT-splitting proposal adopted into the protocol's official implementation. 88 stars. |
| [**SolRoute**](https://github.com/Solana-ZH/solroute) | Go SDK for working with Solana AMMs directly: pool discovery, quoting, routing, and instruction building across Raydium, Meteora, and PumpSwap. 50+ stars and a 2026 Solana Foundation ecosystem grant. |
| [**polymarket-go**](https://github.com/0xfakeSpike/polymarket-go) | Go SDK for the Polymarket CLOB, with the `pmctl` CLI and an MCP server. Installs through Homebrew. |
| [**Global Liquidity Monitor**](https://0xfakespike.github.io/global_liquidity/) | Live dashboard of USD and JPY liquidity, Treasury markets, and cost of capital, built from public Fed, BOJ, and Treasury data. |

**Hackathons:** [Overheat](https://github.com/OverheatSG) is an on-chain AI oracle for Solana and EVM that won 2nd place at a Solana hackathon with a four-person team. [Iceberg](https://github.com/Iceberg-trade/iceberg-core) is a privacy-swap prototype on Arbitrum One using Groth16 proofs and 1inch execution.

## Toolbox

- **Backend:** Go, PostgreSQL, SQLite, Redis, Kafka, gRPC, WebSockets
- **Web3:** Solana, Bitcoin, EVM, zk-rollups, AMMs, wallet infrastructure
- **Agents:** MCP, durable execution, sandboxing (Seatbelt, cloud sandboxes), context management, human approval flows

## Open to work

I'm interested in backend roles in:

- AI agent infrastructure and developer tooling
- Web3 infrastructure, wallets, indexers, and transaction systems
- Privacy-preserving trading and execution infrastructure
