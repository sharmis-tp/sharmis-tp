<div align="center">

### Senior Rust Engineer · AI/ML Infrastructure

**The systems layer under machine learning: training libraries, checkpoints, agent orchestration, LLM observability and developer tooling.**

<p>
  <img src="https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white" alt="Rust" />
  <img src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/OpenTelemetry-425CC7?style=flat-square&logo=opentelemetry&logoColor=white" alt="OpenTelemetry" />
</p>

<a href="https://github.com/sharmis-tp?tab=followers"><img src="https://img.shields.io/github/followers/sharmis-tp?style=flat-square&label=followers&color=CE422B" alt="followers" /></a>
<a href="mailto:sharmis.tp@gmail.com"><img src="https://img.shields.io/badge/email-sharmis.tp%40gmail.com-24292F?style=flat-square&logo=gmail&logoColor=white" alt="email" /></a>
<img src="https://img.shields.io/badge/open_to-remote_work_(US_timezones)-2ea44f?style=flat-square" alt="open to remote work" />

</div>

---

## `whoami`

I've been building software since 2018, most of it in **Rust**: async services, FFI, memory allocators and protocol code that has to stay correct under load.

Today I work where that background matters most in AI: **the infrastructure that models and agents run on.** That means numerical correctness in training code, checkpoints that survive a crash, evaluation scores you can trust, and traces that tell you why an agent did what it did.

> Models are only as reliable as the systems that train, evaluate and serve them.

## What I work on

| Area | What I focus on |
| :--- | :--- |
| **Training library internals** | Optimizer math, weight initialization (Kaiming/Xavier), RNN input validation, numerically stable edge cases |
| **Checkpointing & data integrity** | Atomic checkpoint writes, streamed tensor serialization, verified dataset downloads |
| **Agent tooling & safety** | Web-fetch tools for LLM agents (SSRF guards, content extraction, context budgets), lock lifecycle in orchestrators, eval scoring, scope enforcement |
| **LLM observability** | OpenTelemetry spans for agent and tool events, W3C baggage propagation, error capture in LangChain tracing, token-usage parsing |
| **Monitoring & data systems** | Pyroscope datasource fixes, SQLite pool tuning, query planning edge cases, GPU process attribution |
| **Forecasting & anomaly detection** | Exogenous-feature support in time-series foundation-model pipelines |
| **Systems foundations** | Tokio, cancellation safety, backpressure, zero-copy I/O, parser complexity, FFI and `unsafe` audits |

## Open-source contributions

All links go to my own pull requests. **65+ merged across 40+ repositories.**

### AI/ML & agent infrastructure

| Project | Contribution | Status |
| :--- | :--- | :---: |
| [**runvil-plugin-web**](https://github.com/cppalliance/runvil-plugin-web): web fetch tool for LLM agents (Rust) | [Refuse IPv6 outside 2000::/3 and overlong URLs](https://github.com/cppalliance/runvil-plugin-web/pull/3) · [Fall back to the whole page when the article is a small part of it](https://github.com/cppalliance/runvil-plugin-web/pull/8) · [Pin fetch output with golden tests](https://github.com/cppalliance/runvil-plugin-web/pull/6) · [Patch RUSTSEC-2026-0592](https://github.com/cppalliance/runvil-plugin-web/pull/4) | merged |
| | [Default max_chars to a tenth of the model's context window](https://github.com/cppalliance/runvil-plugin-web/pull/18) · [Refuse pages that nest too deeply instead of overflowing the stack](https://github.com/cppalliance/runvil-plugin-web/pull/19) | in review |
| [**readabilityrs**](https://github.com/theiskaa/readabilityrs): article extraction in Rust | [Match unclosed void elements to avoid quadratic time](https://github.com/theiskaa/readabilityrs/pull/27) | merged |
| [**FastNN**](https://github.com/CanReader/FastNN): neural-network library in Rust + CUDA | [Stream safetensors save through BufWriter](https://github.com/CanReader/FastNN/pull/82) · [Reject zero-length sequences in LSTM/GRU](https://github.com/CanReader/FastNN/pull/78) · [Assert fan_in > 0 in Kaiming/Xavier init](https://github.com/CanReader/FastNN/pull/77) · [Atomic checkpoint writes](https://github.com/CanReader/FastNN/pull/74) · [Verify MNIST download integrity](https://github.com/CanReader/FastNN/pull/72) | merged |
| [**ClickHouse/loom**](https://github.com/ClickHouse/loom): AI agent memory & observability on ClickHouse | [Rewrite doc page openings for search and LLM discovery](https://github.com/ClickHouse/loom/pull/726) | merged |
| [**jamjet**](https://github.com/jamjet-labs/jamjet): safety layer for AI agents | [Fix DimensionScores.composite() weight normalization](https://github.com/jamjet-labs/jamjet/pull/176) · [Add OTel span attributes](https://github.com/jamjet-labs/jamjet/pull/197) | merged |
| [**PrismorSec/prismor**](https://github.com/PrismorSec/prismor): security agent platform | [Detect --mount bind in host policy](https://github.com/PrismorSec/prismor/pull/902) · [Declare per-agent event_types](https://github.com/PrismorSec/prismor/pull/797) · [Synthesized scope asks instead of blocking](https://github.com/PrismorSec/prismor/pull/784) | merged |
| [**forge-orchestrator**](https://github.com/nxtg-ai/forge-orchestrator): agent task orchestration | [Release orphaned locks for completed tasks](https://github.com/nxtg-ai/forge-orchestrator/pull/100) · [Report existing state on re-run](https://github.com/nxtg-ai/forge-orchestrator/pull/101) · [Update companion plugin on re-run](https://github.com/nxtg-ai/forge-orchestrator/pull/106) | merged |
| [**kaibo**](https://github.com/tobert/kaibo): agent CLI | [Treat --attach files outside the allowed set as operator input](https://github.com/tobert/kaibo/pull/277) | merged |
| [**omarchy-mlx**](https://github.com/joshuaswarren/omarchy-mlx): local LLM assistant on MLX | [Fix CRLF event framing in the SSE reader](https://github.com/joshuaswarren/omarchy-mlx/pull/283) | merged |
| [**durare**](https://github.com/SamuelXing/durare): durable execution framework | [Add StepOutcome::from_columns](https://github.com/SamuelXing/durare/pull/263) · [Export types named by StateProvider methods](https://github.com/SamuelXing/durare/pull/255) | merged |
| [**Sentient**](https://github.com/existence-master/Sentient) · [**overtchat**](https://github.com/yoloyash/overtchat) · [**Reminal**](https://github.com/harshalgajjar/Reminal) · [**automic-vault**](https://github.com/automic-vault/automic-vault) | [Keep names like Claude Code in setting labels](https://github.com/existence-master/Sentient/pull/530) · [One task card per agent turn](https://github.com/yoloyash/overtchat/pull/497) · [Keep relay rooms alive while an agent is connected](https://github.com/harshalgajjar/Reminal/pull/444) · [Agent skills for Blessed Scripts](https://github.com/automic-vault/automic-vault/pull/411) | merged |
| [**agor**](https://github.com/preset-io/agor): agent session manager | [Strip upload attachment blocks from session titles](https://github.com/preset-io/agor/pull/3333) | in review |

### Observability & data systems

| Project | Contribution | Status |
| :--- | :--- | :---: |
| [**screenpipe/screenpipe**](https://github.com/screenpipe/screenpipe): AI screen recording | [Raise read-pool acquire_timeout above busy_timeout](https://github.com/screenpipe/screenpipe/pull/7931) | merged |
| [**berth**](https://github.com/T-Crypt/berth): process monitor | [Name GPU processes in Proxmox LXC containers](https://github.com/T-Crypt/berth/pull/233) | merged |
| [**dapr/rust-sdk**](https://github.com/dapr/rust-sdk): Dapr SDK for Rust | [Add W3C baggage support to client and server](https://github.com/dapr/rust-sdk/pull/358) | in review |
| [**paradedb/paradedb**](https://github.com/paradedb/paradedb): Postgres for search & analytics | [Treat a NULL LIMIT parameter as no limit in TopK plans](https://github.com/paradedb/paradedb/pull/8043) | in review |
| [**getsentry/sentry-go**](https://github.com/getsentry/sentry-go): Sentry SDK for Go | [Add WithMechanism capture option](https://github.com/getsentry/sentry-go/pull/1472) · [Add mechanism types to integration middlewares](https://github.com/getsentry/sentry-go/pull/1526) | in review |
| [**grafana-pyroscope-datasource**](https://github.com/grafana/grafana-pyroscope-datasource) | [Fix multi-value template variable regex](https://github.com/grafana/grafana-pyroscope-datasource/pull/113) | in review |
| [**lemma**](https://github.com/uselemma/lemma): LLM tracing | [Record handled LangChain tool errors as span errors](https://github.com/uselemma/lemma/pull/137) | in review |
| [**oxtrace**](https://github.com/aashrith/oxtrace): LLM usage tracing | [Parse usage from gzip-encoded responses](https://github.com/aashrith/oxtrace/pull/23) | in review |
| [**foundationforecast**](https://github.com/TimeCopilot/foundationforecast): time-series foundation models | [Forward futr_exog_list in detect_anomalies](https://github.com/TimeCopilot/foundationforecast/pull/82) | in review |

### Systems, networking & blockchain

| Project | Contribution | Status |
| :--- | :--- | :---: |
| [**libp2p/py-libp2p**](https://github.com/libp2p/py-libp2p): P2P networking in Python | [Use /sni/ name as TLS server name when dialing](https://github.com/libp2p/py-libp2p/pull/1564) | merged |
| [**polkadot-api/papi-console**](https://github.com/polkadot-api/papi-console): Polkadot console | [Re-run runtime calls from workspace](https://github.com/polkadot-api/papi-console/pull/189) · [Keep fork lanes stable](https://github.com/polkadot-api/papi-console/pull/188) | merged |
| [**UOR-Foundation/uor-addr**](https://github.com/UOR-Foundation/uor-addr): content addressing in Rust | [Reject JSON objects with duplicate member names](https://github.com/UOR-Foundation/uor-addr/pull/17) | merged |
| [**project-llzk/circom**](https://github.com/project-llzk/circom): ZK circuit compiler | [Add location and expression to assertion messages](https://github.com/project-llzk/circom/pull/471) | merged |
| [**stellar-scaffold/cli**](https://github.com/stellar-scaffold/cli): Stellar dev CLI | [Use the stellar-scaffold name in help and version output](https://github.com/stellar-scaffold/cli/pull/636) | merged |
| [**perun-ckb-backend**](https://github.com/perun-network/perun-ckb-backend): payment channels | [Make subscription polling interval configurable](https://github.com/perun-network/perun-ckb-backend/pull/33) | merged |
| [**ScopeLift/umbra-protocol**](https://github.com/ScopeLift/umbra-protocol): privacy protocol | [Remove unimplemented relayWithdrawOnBehalf() stub](https://github.com/ScopeLift/umbra-protocol/pull/747) | merged |
| [**nimbus**](https://github.com/smalex-z/nimbus): cloud platform | [Integration tests for admin API quota enforcement](https://github.com/smalex-z/nimbus/pull/308) | merged |
| [**libp2p/js-libp2p**](https://github.com/libp2p/js-libp2p): P2P networking in JS | [Wrap ErrorEvent in ConnectionFailedError on failed dial](https://github.com/libp2p/js-libp2p/pull/3701) · [Validate config options at startup](https://github.com/libp2p/js-libp2p/pull/3659) | in review |
| [**aptos-labs/aptos-core**](https://github.com/aptos-labs/aptos-core): Aptos blockchain | [Use saturating_add in wait_for_signed_transaction](https://github.com/aptos-labs/aptos-core/pull/20973) · [Add --to-hex flag for bytecode output](https://github.com/aptos-labs/aptos-core/pull/20976) | in review |
| [**UOR-Foundation/kappa-registry**](https://github.com/UOR-Foundation/kappa-registry): OCI registry in Rust | [Carry page size in tags/list Link header](https://github.com/UOR-Foundation/kappa-registry/pull/23) | in review |
| [**UOR-Foundation/uor-addr**](https://github.com/UOR-Foundation/uor-addr) | [Sort object members by UTF-16 code units](https://github.com/UOR-Foundation/uor-addr/pull/19) | in review |
| [**MorpheusAIs/Morpheus-Lumerin-Node**](https://github.com/MorpheusAIs/Morpheus-Lumerin-Node): decentralized AI | [Re-check sessions on chain before refusing](https://github.com/MorpheusAIs/Morpheus-Lumerin-Node/pull/1033) | in review |

### Developer tools & language servers

| Project | Contribution | Status |
| :--- | :--- | :---: |
| [**metal2vk**](https://github.com/joshuaswarren/metal2vk): Metal-to-Vulkan translation | [Key pipeline variants by library/name/constants](https://github.com/joshuaswarren/metal2vk/pull/107) · [Reject inconsistent push/descriptor metadata](https://github.com/joshuaswarren/metal2vk/pull/106) | merged |
| [**omarchy-apple-dev**](https://github.com/joshuaswarren/omarchy-apple-dev): Apple dev tools on Linux | [Read Mach-O cputype unsigned](https://github.com/joshuaswarren/omarchy-apple-dev/pull/91) · [Run ibtool self-test in CI](https://github.com/joshuaswarren/omarchy-apple-dev/pull/92) · [Split ibtool into phase helpers](https://github.com/joshuaswarren/omarchy-apple-dev/pull/93) | merged |
| [**neet**](https://github.com/ado11231/neet): shell environment manager | [Plan and write reviewed PATH edits with backups](https://github.com/ado11231/neet/pull/155) · [Plan without reading the disk](https://github.com/ado11231/neet/pull/156) · [Refuse moves from .zlogin](https://github.com/ado11231/neet/pull/157) | merged |
| [**beancount-language-server**](https://github.com/polarmutex/beancount-language-server): LSP for Beancount | [Advertise positionEncoding capability (LSP 3.17)](https://github.com/polarmutex/beancount-language-server/pull/971) · [Fix exit code on unclean shutdown](https://github.com/polarmutex/beancount-language-server/pull/970) | merged |
| [**lacs-project/sysknife**](https://github.com/lacs-project/sysknife): Linux agent control standard | [Doctor continues past missing provider key](https://github.com/lacs-project/sysknife/pull/762) | merged |
| [**mimas**](https://github.com/imlazyeye/mimas): GML parser in Rust | [Accept loop, while, for, if and match as binary operands](https://github.com/imlazyeye/mimas/pull/103) | merged |
| [**ceiling**](https://github.com/btsouth/ceiling) · [**toolport**](https://github.com/btsouth/toolport) | [Follow the Windows theme](https://github.com/btsouth/ceiling/pull/523) · [Explain missing sign-in for Claude cards](https://github.com/btsouth/ceiling/pull/530) · [Trace rooted mock launches](https://github.com/btsouth/toolport/pull/1284) | merged |
| [**knit**](https://github.com/getknit/knit) · [**bloom**](https://github.com/rrajath/bloom) · [**omastorm**](https://github.com/wesleygrimes/omastorm) | [Pin chat messages](https://github.com/getknit/knit/pull/52) · [Follow denote: links across the vault](https://github.com/rrajath/bloom/pull/81) · [Require explicit textFormat on QML Text](https://github.com/wesleygrimes/omastorm/pull/191) | merged |
| [**openfabriq**](https://github.com/openfabriq/openfabriq) · [**powersync-cli**](https://github.com/powersync-ja/powersync-cli) | [Singular cronWords for */1 intervals](https://github.com/openfabriq/openfabriq/pull/59) · [Bump bundled fast-uri to 3.1.9](https://github.com/powersync-ja/powersync-cli/pull/90) | merged |
| [**uutils/findutils**](https://github.com/uutils/findutils): find/xargs in Rust | [Seek stdin back past buffered bytes when -E stops early](https://github.com/uutils/findutils/pull/1018) | in review |
| [**eza-community/eza**](https://github.com/eza-community/eza): modern ls replacement | [Handle all flag combinations in filter_child_files](https://github.com/eza-community/eza/pull/1988) · [Add EZA_SIZE_STYLE env var](https://github.com/eza-community/eza/pull/1981) | in review |
| [**charmbracelet/vhs**](https://github.com/charmbracelet/vhs): terminal recorder | [Apply styling to Output frames](https://github.com/charmbracelet/vhs/pull/806) | in review |
| [**smolvm**](https://github.com/smol-machines/smolvm): lightweight VM manager | [Let a disk volume set its directory's owner and mode](https://github.com/smol-machines/smolvm/pull/2010) | in review |
| [**datumctl**](https://github.com/datum-cloud/datumctl): Datum Cloud CLI | [Stop the plugin help scan at "--"](https://github.com/datum-cloud/datumctl/pull/398) | in review |
| [**tree-sitter-beancount**](https://github.com/polarmutex/tree-sitter-beancount): grammar | [Add injections.scm for BQL query highlighting](https://github.com/polarmutex/tree-sitter-beancount/pull/164) | in review |

Own repositories: [smalloc](https://github.com/sharmis-tp/smalloc) (memory allocator for Solana programs), [Dbgeng-sys](https://github.com/sharmis-tp/Dbgeng-sys) (Rust FFI bindings for the Windows debugger engine), [Solana-Credit-Score](https://github.com/sharmis-tp/Solana-Credit-Score), [AsyncCSVX](https://github.com/sharmis-tp/AsyncCSVX).

## How I work

**01. Measure, then optimize.** Throughput, tail latency and allocations, not guesses.

**02. Make failure boring.** Writes are atomic, inputs are validated at the boundary, and errors say what to do next.

**03. Trust numbers only when they're tested.** An eval score or a loss curve is only as good as the code that computes it.

**04. Small, reviewable changes.** Every PR above is scoped to one problem and easy to review.

---

<div align="center">

**Open to remote roles and contracts with AI/ML startups: ML infrastructure, inference, evaluation and Rust performance work.**

</div>
