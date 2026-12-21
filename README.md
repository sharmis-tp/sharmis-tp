# Staff Rust Developer

I build software mostly in **Rust**: async services, FFI, memory allocators and protocol code that has to stay correct under load.

Today I work where that background matters most in AI: **the infrastructure that models and agents run on.** That means numerical correctness in training code, checkpoints that survive a crash, evaluation scores you can trust, and traces that tell you why an agent did what it did.

> Models are only as reliable as the systems that train, evaluate and serve them.

## Selected merged PRs in Rust projects

| Project | Contribution |
| --- | --- |
| FastNN | [Made checkpoint writes atomic](https://github.com/CanReader/FastNN/pull/74) and [streamed safetensors through a buffered writer](https://github.com/CanReader/FastNN/pull/82). |
| Jamjet | [Fixed weight normalization in composite scores](https://github.com/jamjet-labs/jamjet/pull/176) and [added OpenTelemetry attributes to coordinator and agent-tool events](https://github.com/jamjet-labs/jamjet/pull/197). |
| ParadeDB | [Handled a NULL `LIMIT` parameter as unbounded in generic TopK plans](https://github.com/paradedb/paradedb/pull/8043). |
| DBOS Transact | [Included children started during workflow tree deletion](https://github.com/dbos-inc/dbos-transact-rust/pull/233). |
| uutils findutils | [Preserved unread input when `xargs -E` stops early](https://github.com/uutils/findutils/pull/1018). |
| Dylint | [Restricted macro expansion checks in `unnecessary_conversion_for_trait` to allowlisted macros](https://github.com/trailofbits/dylint/pull/2239). |

[View all my merged PRs in Rust projects](https://github.com/search?q=is%3Apr+is%3Amerged+author%3Asharmis-tp+language%3ARust&type=pullrequests)

## How I work

**01. Measure, then optimize.** Throughput, tail latency and allocations, not guesses.

**02. Make failure boring.** Writes are atomic, inputs are validated at the boundary, and errors say what to do next.

**03. Trust numbers only when they're tested.** An eval score or a loss curve is only as good as the code that computes it.

**04. Small, reviewable changes.** Every PR above is scoped to one problem and easy to review.

