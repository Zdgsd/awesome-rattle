# Awesome Rattle [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of awesome things built with [Rattle](https://github.com/anthropics/rattle) —
Anthropic's dependently-typed, proof-first Rust dialect that proves your code down to
the x86 bytes. Launched Dec 17, 2026; the wave is still running.

*Rattle is two days old and already carries an ecosystem. This list is where it lives.*

## Contents

- [The language](#the-language)
- [Tooling](#tooling)
- [Packages](#packages)
- [Agents](#agents)
- [Proofs & verification](#proofs--verification)
- [Community](#community)
- [Writing about Rattle](#writing-about-rattle)

## The language

- [anthropics/rattle](https://github.com/anthropics/rattle) — the repo. Rust-like,
  dependently-typed; every declaration is checked down to the x86 bytes.
- [Rattle language page on agentlanguages.dev](https://agentlanguages.dev/languages/rattle/) —
  threat model, production caveat, the honest writeup.
- [HN: Anthropic's Rattle Language](https://news.ycombinator.com/item?id=50953345) — 740 points,
  the launch thread.
- [HN: Three bugs in Anthropic's verified Rattle parser](https://news.ycombinator.com/item?id=50958822) —
  526 points; the community found the parser bugs first.

## Tooling

- [rattle-doctor](https://github.com/Zdgsd/rattle-doctor) — "can your machine run Rattle?"
  One bash script, zero deps, inspects only. CI on ubuntu, windows and macos on every push.
- [Prebuilt AnTT](https://github.com/Zdgsd/rattle-doctor/releases/tag/antt-v0.0.0) — the proof
  assistant as a single static musl binary. First proof-check is a download, not a 12-minute
  build. 49 MB, x86-64 Linux.
- [rattle-pm](https://github.com/Zdgsd/rattle-pm) — lockfile-first package manager. A package
  *is* a git repo with tags: no registry server, nothing to host. The lock pins rev + content
  hash; the manifest carries `proved = true|false`, the one field no other language's package
  manager has. And `rattle-pm check` runs the prebuilt antt over every AnTT twin, records the
  receipts, and gates CI: exit 1 on any rejection.
- [rattle-bell](https://github.com/anthropics/rattle/pull/160) — the notification primitive
  discussed in #160; git-first + the `proved` field as the next step.

## Packages

- [rattle-json](https://github.com/Zdgsd/rattle-json) — the first real package: parse/to_json,
  13 tests, honest `proved = false` (rung 1). Every provider-API call passes through JSON, so
  it's the first dependency an agentic framework needs.

## Agents

- [rattle-agent](https://github.com/Zdgsd/rattle-agent) — opencode (234k stars, the open-source
  coding agent) ported to Rattle, module by module, and verified. The README's claim is *fully
  verified*: every module carries a verdict. Two modules are already rung 1 — their twins
  (`specs/message.antt`, `specs/tool-loop.antt`) admitted by the prebuilt antt:
  `1 admitted, 0 rejected` and `3 admitted, 0 rejected`, 259/259 modules whole each, in 0.18 s.
  `rattle-pm check` is the verifier; the receipts are recorded in the manifest.
- [harness.sh](https://github.com/Zdgsd/rattle-doctor/tree/main/harness) — the agent proof-loop
  harness: check → ledger → next action, compaction-proof. Answers #31.

## Proofs & verification

- [qedrattlers](https://qedrattlers.xyz) — the reproduction layer: kulijarno ran antt-v0.0.0
  and admitted 2,646 declarations in ~98 s, zero rejections.
- [percolator-antt](https://github.com/qedrattlers/percolator-antt) — the reproduction's
  working tree.

## Community

- [#165: Open Rattles](https://github.com/anthropics/rattle/issues/165) — the division of
  labour thread: who maintains what while the README says "not maintained".
- [openrattles/rattle](https://github.com/openrattles/rattle) — the community fork that took
  the LSP fix (#164: UTF-16 positions, quadratic → 39 ms on 8,192 diagnostics).
- [rattle.wiki](https://github.com/anthropics/rattle/issues/44) — the wiki proposal (#44).

## Writing about Rattle

- ["Rattle is two days old. The README says 'not maintained.' I took that as an invitation."](https://dev.to/zdgsd) —
  the build-in-public post (dev.to, Dec 19).
- [agentlanguages.dev: Rattle](https://agentlanguages.dev/languages/rattle/) — the agent-audience
  writeup.

## Contributing

See something missing? Open a PR or an issue in the list's repo. Keep entries: one line,
what it is, why it's awesome, and the honest caveat where there is one.

---

*Part of the [Rattle ecosystem](https://github.com/Zdgsd): the language proves your code;
the ecosystem makes it usable today.*
