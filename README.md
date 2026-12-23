# Staff Software Engineer | Rust & Systems Infrastructurer

I build software mostly in **Rust**: async services, FFI, memory allocators and protocol code that has to stay correct under load.

Today I work where that background matters most in AI: **the infrastructure that models and agents run on.** That means numerical correctness in training code, checkpoints that survive a crash, evaluation scores you can trust, and traces that tell you why an agent did what it did.

> Models are only as reliable as the systems that train, evaluate and serve them.

## Projects

| Project | What it is | How it is tested |
| --- | --- | --- |
| [agent-runtime](https://github.com/sharmis-tp/agent-runtime) | Runtime for LLM agents with crash recovery, exact replay, cost budgets and evaluation. | A run is crashed after every recorded event, then resumed, and its side effects are counted. |
| [rust-kv](https://github.com/sharmis-tp/rust-kv) | Persistent key-value store: LSM tree, write-ahead log, compaction and range queries. | Power is cut after every I/O operation on a simulated disk, then recovery is checked. |
| [smalloc](https://github.com/sharmis-tp/smalloc) | Small `no_std` memory allocator, designed for Solana programs. | Random operations on five heap layouts, plus Miri for undefined behaviour. |

Each repository has decision records covering the alternatives I considered and why I turned them down.

## Selected merged PRs in Rust projects

| Project | Contribution |
| --- | --- |
| Screenpipe | [Raised the read pool’s connection timeout above SQLite’s busy timeout](https://github.com/screenpipe/screenpipe/pull/7931). |
| ParadeDB | [Handled a NULL `LIMIT` parameter as unbounded in generic TopK plans](https://github.com/paradedb/paradedb/pull/8043). |
| uutils findutils | [Preserved unread input when `xargs -E` stops early](https://github.com/uutils/findutils/pull/1018). |
| Trail of Bits · Dylint | [Restricted macro expansion checks in `unnecessary_conversion_for_trait` to allowlisted macros](https://github.com/trailofbits/dylint/pull/2239). |

## How I work

**01. Measure, then optimize.** Throughput, tail latency and allocations, not guesses.

**02. Make failure boring.** Writes are atomic, inputs are validated at the boundary, and errors say what to do next.

**03. Trust numbers only when they're tested.** An eval score or a loss curve is only as good as the code that computes it.

**04. Small, reviewable changes.** Every PR above is scoped to one problem and easy to review.

