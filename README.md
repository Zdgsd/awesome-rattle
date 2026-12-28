<div align="center">
  <img src="media/banner.webp" width="100%" alt="Awesome Rattle: projects, libraries, tools and guides for the language that proves its own code">
  <br>
  <br>
  <a href="https://awesome.re"><img src="https://awesome.re/badge-flat2.svg" alt="Awesome"></a>
  <a href="https://github.com/anthropics/rattle"><img src="https://img.shields.io/badge/Rattle-research_preview-c86a1e?style=flat-square&labelColor=1c120b" alt="Rattle is a research preview"></a>
  <a href="contributing.md"><img src="https://img.shields.io/badge/PRs-welcome-c86a1e?style=flat-square&labelColor=1c120b" alt="Pull requests welcome"></a>
  <br>
  <br>
  <a href="#getting-started"><b>Get started</b></a> ·
  <a href="#learning"><b>Learn</b></a> ·
  <a href="#tooling"><b>Tools</b></a> ·
  <a href="#libraries"><b>Libraries</b></a> ·
  <a href="#applications"><b>Apps</b></a> ·
  <a href="#antt-and-formal-proofs"><b>Proofs</b></a> ·
  <a href="https://github.com/govard108/awesome-rattle/issues/new?template=suggest-a-project.yml"><b>Suggest a project</b></a>
  <br>
  <br>
</div>

> Projects, libraries, tools and learning material for **Rattle**, the verified systems programming language from Anthropic.

Rattle is a Rust-like, dependently typed language whose compiler proves that programs are memory safe and match their `requires`/`ensures` contracts, all the way down to the bytes of the x86-64 executable. Proofs are checked by **AnTT**, a proof assistant based on cubical type theory that ships in the same repository. Anthropic released Rattle on December 17, 2026, as an unmaintained research preview.

<p align="center">
  <a href="https://cdn.jsdelivr.net/gh/govard108/awesome-rattle@main/media/awesome-rattle-wide.mp4"><img src="media/tour.webp" width="100%" alt="Video: what people build in Rattle. Six projects from this list with one figure each"></a>
  <br>
  <sub>▶ <a href="https://cdn.jsdelivr.net/gh/govard108/awesome-rattle@main/media/awesome-rattle-wide.mp4">Watch the 20-second video with sound</a></sub>
</p>

- **Platform:** x86-64 Linux with AVX2. Community ports below cover macOS, ARM64, Windows and WebAssembly.
- **Install:** build from source with `./bootstrap.sh`, which takes about 4–6 hours, 32 GiB of RAM and 10 GB of disk. Prebuilt toolchains below save the wait.
- **Build system:** Bazel. There is no official package manager yet.
- **License:** Apache-2.0.

> [!NOTE]
> Several unrelated languages are also called Rattle, such as [DRH001/Rattle](https://github.com/DRH001/Rattle), [deino475/Rattle](https://github.com/deino475/Rattle) and [HavenSelph/rattlescript](https://github.com/HavenSelph/rattlescript). This list covers only Anthropic's Rattle.

> [!WARNING]
> The ecosystem is days old. Claims such as "proved", "0 axioms" or "verified down to the bytes" come from each project's authors and were not checked by this list. Rattle itself warns against using it in production.

<h3>Built with Rattle</h3>

<table>
  <tr>
    <td width="33%" valign="top">
      <a href="https://github.com/Bndrwe/bob"><img src="media/showcase/bob.webp" alt="Screenshot of bob"></a>
      <br><a href="https://github.com/Bndrwe/bob"><b>bob</b></a>
      <br><sub>3D modeling and rendering for AI agents.</sub>
    </td>
    <td width="33%" valign="top">
      <a href="https://github.com/RitOnchain/opentick"><img src="media/showcase/opentick.webp" alt="Screenshot of OpenTick"></a>
      <br><a href="https://github.com/RitOnchain/opentick"><b>OpenTick</b></a>
      <br><sub>Trading charts in one native binary.</sub>
    </td>
    <td width="33%" valign="top">
      <a href="https://github.com/aldegad/silent-night-in-rattle"><img src="media/showcase/silent-night.webp" alt="Screenshot of Silent Night in Rattle"></a>
      <br><a href="https://github.com/aldegad/silent-night-in-rattle"><b>Silent Night in Rattle</b></a>
      <br><sub>Path-traced short film with its own orchestra.</sub>
    </td>
  </tr>
  <tr>
    <td width="33%" valign="top">
      <a href="https://github.com/palemdev/trailbrake"><img src="media/showcase/trailbrake.webp" alt="Screenshot of Trailbrake"></a>
      <br><a href="https://github.com/palemdev/trailbrake"><b>Trailbrake</b></a>
      <br><sub>Sim racing on its own engine and physics.</sub>
    </td>
    <td width="33%" valign="top">
      <a href="https://github.com/makarov-mm/chess3d-rattle"><img src="media/showcase/chess3d.webp" alt="Screenshot of 3D Chess"></a>
      <br><a href="https://github.com/makarov-mm/chess3d-rattle"><b>3D Chess</b></a>
      <br><sub>Ray traced on the CPU, with proved rules.</sub>
    </td>
    <td width="33%" valign="top">
      <a href="https://github.com/SuarezPM/RattlDOOM"><img src="media/showcase/rattldoom.webp" alt="Screenshot of RattlDOOM"></a>
      <br><a href="https://github.com/SuarezPM/RattlDOOM"><b>RattlDOOM</b></a>
      <br><sub>Doom, proved never to panic.</sub>
    </td>
  </tr>
  <tr>
    <td width="33%" valign="top">
      <a href="https://github.com/pookiman/FangEngine"><img src="media/showcase/fangengine.webp" alt="Screenshot of FangEngine"></a>
      <br><a href="https://github.com/pookiman/FangEngine"><b>FangEngine</b></a>
      <br><sub>3D engine with a procedural open world.</sub>
    </td>
    <td width="33%" valign="top">
      <a href="https://github.com/draukabez/aino"><img src="media/showcase/aino.webp" alt="Screenshot of aino"></a>
      <br><a href="https://github.com/draukabez/aino"><b>aino</b></a>
      <br><sub>Photo editor with layers and PSD export.</sub>
    </td>
    <td width="33%" valign="top">
      <a href="https://github.com/babang1da/rattle-plot"><img src="media/showcase/rattle-plot.webp" alt="Screenshot of plot"></a>
      <br><a href="https://github.com/babang1da/rattle-plot"><b>plot</b></a>
      <br><sub>Charts for AI agents from short text specs.</sub>
    </td>
  </tr>
</table>

<p align="right"><sub>Screenshots come from the projects and <a href="media/showcase/README.md">belong to their authors</a>.</sub></p>

<h3>What it looks like</h3>

The `ensures` line is the contract: the result equals the larger of `x` and `y`. If the compiler can't prove it, the build fails. `#[total]` adds that the function always returns and never panics. The sample comes from the [official guide](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md#contracts).

```rust
#[total]
pub fn max(x: u8, y: u8) -> u8
    ensures { result ≡ specs.larger x y }
{
    if x < y { y } else { x }
}
```

<h3>Where to go first</h3>

<table>
  <tr><th align="left">You want to</th><th align="left">Start with</th></tr>
  <tr><td>Try the language without installing it</td><td><a href="#playgrounds">Playgrounds</a></td></tr>
  <tr><td>Get a compiler without the 4–6 hour build</td><td><a href="#prebuilt-toolchains">Prebuilt toolchains</a> and <a href="#containers-and-cloud">Containers and cloud</a></td></tr>
  <tr><td>Learn to write contracts and proofs</td><td><a href="#books-and-courses">Books and courses</a>, then <a href="#antt-and-formal-proofs">AnTT and Formal Proofs</a></td></tr>
  <tr><td>Set up your editor</td><td><a href="#editor-support">Editor Support</a></td></tr>
  <tr><td>Let a coding agent write Rattle</td><td><a href="#ai-agents-and-skills">AI agents and skills</a></td></tr>
  <tr><td>Run it on a Mac, Windows or in the browser</td><td><a href="#ports-and-forks">Ports and Forks</a></td></tr>
  <tr><td>Check what a proof really covers</td><td><a href="#verification-and-auditing">Verification and auditing</a></td></tr>
  <tr><td>See what people build</td><td><a href="#applications">Applications</a></td></tr>
</table>

**Legend:** 🎖️ Official, from Anthropic. 🔥 More than 100 stars when added.

## Contents

<details>
<summary>Show all sections</summary>

- [Official](#official)
  - [Repository and documentation](#repository-and-documentation)
  - [Demos](#demos)
  - [Built-in tools](#built-in-tools)
- [Getting Started](#getting-started)
  - [Prebuilt toolchains](#prebuilt-toolchains)
  - [Containers and cloud](#containers-and-cloud)
  - [Continuous integration](#continuous-integration)
- [Learning](#learning)
  - [Books and courses](#books-and-courses)
  - [Tutorials and examples](#tutorials-and-examples)
  - [Playgrounds](#playgrounds)
  - [Articles](#articles)
  - [News coverage](#news-coverage)
  - [Discussions](#discussions)
- [Editor Support](#editor-support)
- [Tooling](#tooling)
  - [Package managers and build](#package-managers-and-build)
  - [Verification and auditing](#verification-and-auditing)
  - [Migration and interop](#migration-and-interop)
  - [AI agents and skills](#ai-agents-and-skills)
- [Ports and Forks](#ports-and-forks)
  - [macOS and ARM64](#macos-and-arm64)
  - [Other platforms](#other-platforms)
  - [Browser and WebAssembly](#browser-and-webassembly)
  - [Community forks](#community-forks)
- [Libraries](#libraries)
  - [Async runtimes](#async-runtimes)
  - [Web and networking](#web-and-networking)
  - [Serialization and formats](#serialization-and-formats)
  - [Text and Unicode](#text-and-unicode)
  - [Cryptography](#cryptography)
  - [Compression and images](#compression-and-images)
  - [Data structures](#data-structures)
  - [Math and machine learning](#math-and-machine-learning)
  - [Databases](#databases)
  - [Graphics, UI and physics](#graphics-ui-and-physics)
  - [Command line](#command-line)
  - [Finance and blockchain](#finance-and-blockchain)
  - [Library collections](#library-collections)
- [Applications](#applications)
  - [Graphics, media and games](#graphics-media-and-games)
  - [Developer tools](#developer-tools)
  - [Servers and storage](#servers-and-storage)
  - [Operating systems, emulators and compilers](#operating-systems-emulators-and-compilers)
  - [AI and agents](#ai-and-agents)
  - [Finance and blockchain apps](#finance-and-blockchain-apps)
  - [Science and engineering](#science-and-engineering)
- [AnTT and Formal Proofs](#antt-and-formal-proofs)
- [Benchmarks](#benchmarks)
- [Community](#community)

</details>

## Official

_Everything Anthropic published with the initial release. It all lives in one repository._

### Repository and documentation

- [anthropics/rattle](https://github.com/anthropics/rattle) 🎖️ - Compiler, standard library, AnTT proof assistant and x86 model in one Bazel monorepo.
- [Guide](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md) 🎖️ - Tour of the language for Rust programmers, from setting up a crate to contracts and proofs.
- [Reference](https://github.com/anthropics/rattle/blob/main/rattle/docs/REFERENCE.md) 🎖️ - Language reference.
- [Writing proofs by hand](https://github.com/anthropics/rattle/blob/main/rattle/docs/BY_HAND.md) 🎖️ - Step-by-step separation-logic proof for code that follows raw pointers.
- [Macros](https://github.com/anthropics/rattle/blob/main/rattle/docs/MACROS.md) 🎖️ - How macros write contracts, ghost members and marks such as `#[total]`.
- [Threat model](https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL.md) 🎖️ - What a successful verification does and doesn't guarantee.
- [Rust dialect](https://github.com/anthropics/rattle/blob/main/rattle/tests/dialect/README.md) 🎖️ - How `#![dialect(Rust)]` compiles ordinary Rust code as sugar for Rattle.
- [Bootstrap](https://github.com/anthropics/rattle/blob/main/rattle/bootstrap/README.md) 🎖️ - How the self-hosted compiler is built from scratch.
- [AnTT primer](https://github.com/anthropics/rattle/blob/main/antt/docs/primer.md) 🎖️ - Introduction to the proof assistant behind Rattle's contracts.
- [Related work](https://github.com/anthropics/rattle/blob/main/rattle/RELATED_WORK.md) 🎖️ - Ideas Rattle borrows from other compilers and verifiers, with attributions.
- [Agent Skills](https://github.com/anthropics/rattle/tree/main/skills) 🎖️ - Skills that teach AI coding agents to write Rattle and AnTT.

### Demos

- [exprc](https://github.com/anthropics/rattle/blob/main/rattle/examples/exprc/README.md) 🎖️ - Small compiler proved correct end to end.
- [zlib](https://github.com/anthropics/rattle/blob/main/rattle/examples/zlib/README.md) 🎖️ - Verified implementation of zlib compression.
- [Ray tracer](https://github.com/anthropics/rattle/blob/main/rattle/examples/ray_tracer/README.md) 🎖️ - Verified path tracer.
- [Mathlib in AnTT](https://github.com/anthropics/rattle/blob/main/antt/mathlib/README.md) 🎖️ - More than 230,000 theorems from Lean's Mathlib, translated and checked by AnTT.
- [x86 examples](https://github.com/anthropics/rattle/blob/main/x86-model/x86-examples/README.md) 🎖️ - Linux, GCC, Doom and more running on the formal x86 model.
- [x86 demo](https://github.com/anthropics/rattle/blob/main/x86-model/x86-demo/README.md) 🎖️ - Verified-compiler demo built in Lean on top of the x86 model.

### Built-in tools

- [Formatter](https://github.com/anthropics/rattle/tree/main/rattle/tools/format) 🎖️ - Source formatter, run with `bazel run //tools/format/cli:rattle_format`.
- [AnTT editor grammars](https://github.com/anthropics/rattle/tree/main/antt/editors) 🎖️ - TextMate and tree-sitter grammars for `.antt` files.
- [Developer tools](https://github.com/anthropics/rattle/tree/main/rattle/tools) 🎖️ - Profiler, tracer, stack-depth and frame analysis, and float constants.

<p align="center"><a href="#contents"><img src="media/divider.svg" alt="Back to contents"></a></p>

## Getting Started

_The official bootstrap takes hours and needs 32 GiB of RAM. These projects get you a working compiler faster._

### Prebuilt toolchains

- [rattle-prebuilt (Abreto)](https://github.com/Abreto/rattle-prebuilt) - Reproducible builds with a sudo-free install and a Chinese quick start.
- [rattle-prebuilt (dvelkow)](https://github.com/dvelkow/rattle-prebuilt) - Compiler and standard library for offline setup.
- [rattle-doctor](https://github.com/Zdgsd/rattle-doctor) - Read-only script that checks whether your machine or WSL2 can build Rattle.
- [nix-rattle](https://github.com/sei40kr/nix-rattle) - Nix flake for the Rattle toolchain.
- [mise-rattle](https://github.com/joojscript/mise-rattle) - Plugin for the mise version manager.
- [antt (npm)](https://github.com/zeroae/antt) - AnTT executable, language server, standard library and docs as an npm package.
- [ever-guild/rattle](https://github.com/ever-guild/rattle) - Prebuilt compiler for x86-64 Linux with SHA-256 checksums and GitHub artifact attestations.
- [rattle-nix](https://github.com/tomasz-feliksik/rattle-nix) - Locked Nix flake that builds the compiler from source through the upstream bootstrap.

### Containers and cloud

- [rattle-toolchain](https://github.com/rattle-tools/rattle-toolchain) - Precompiled toolchain image for Docker and CI.
- [rattle-workshop](https://github.com/pete-builds/rattle-workshop) - Tested container recipe for building the compiler, with notes on every trap.
- [rattle-dev](https://github.com/fakhrul62/rattle-dev) - Docker image and dev container for VS Code and Codespaces.
- [rattle-starter](https://github.com/AzrielTheHellrazor/rattle-starter) - One-command Docker and dev container setup with a sample AnTT proof.
- [rattle-toolchain (ngmisl)](https://github.com/ngmisl/rattle-toolchain) - Podman and Docker image, bootstrapped once and reused anywhere.
- [rattle-toolchain (martinshane)](https://github.com/martinshane/rattle-toolchain) - Prebuilt compiler image with a pinned recipe, provenance and checksums.
- [rattle-azure-lab](https://github.com/lucebert/rattle-azure-lab) - Terraform setup for an Azure VM sized to build and test Rattle.
- [RattleMac](https://github.com/Etan330/rattle-mac) - CLI and MCP server for macOS that runs Rattle and AnTT in a Rosetta 2 container, on an SSH host or on Hetzner Cloud.
- [rattle-docker](https://github.com/nwnuyhs/rattle-docker) - Docker image of the compiler with slim and proved builds, hash-verified.

### Continuous integration

- [setup-rattle (rattle-tools)](https://github.com/rattle-tools/setup-rattle) - GitHub Action that installs a precompiled toolchain.
- [setup-rattle (CS21B043)](https://github.com/CS21B043/setup-rattle) - GitHub Action with a hash-checked compiler that proves and builds your code.
- [rattle-action](https://github.com/KevinTCoughlin/rattle-action) - Reusable workflow that builds code with both Rust and Rattle.
- [Rattlery action](https://github.com/rattlery/action) - GitHub Action that proves packages on pull requests and publishes them to the Rattlery registry without stored keys.
- [check-can](https://github.com/rattlerack/check-can) - GitHub Action that checks the proofs and runs the tests of a `rack` project.

<p align="center"><a href="#contents"><img src="media/divider.svg" alt="Back to contents"></a></p>

## Learning

_Community-written books, courses and articles. Rattle has no official tutorial beyond the guide._

### Books and courses

- [Proofs All the Way Down](https://jsl.github.io/rattle-book/) - Book on the ideas inside the Rattle compiler. ([Source](https://github.com/jsl/rattle-book))
- [Rattle: A Beginner's Book of Proofs](https://github.com/lordxmen2k/Rattle-Book) - How to write software that proves it does what it says, alone or with an AI partner.
- [rattlings](https://github.com/fkodom/rattlings) - Small exercises for reading and writing Rattle, in the spirit of rustlings.
- [Rattle 101](https://github.com/Paulhb7/rattle-101) - Hands-on course with 12 lessons and real compiler output.
- [Rattle for Rustaceans](https://github.com/dagoonline/rattle-for-rustaceans) - Course for developers who already know Rust.
- [Rattle In-Depth](https://github.com/krpraveen0/rattle-in-depth-course) - Course on the compiler, AnTT proofs and x86 refinement.
- [Learning Rust and Rattle](https://github.com/kmmuntasir/learning-rust-and-rattle) - Phone-friendly course that teaches both languages side by side.
- [Rattlify](https://github.com/HiradEmami/rattlify) - Browser course with 65 lessons, puzzles, a game and cheat sheets in 11 languages. ([Site](https://hirademami.github.io/rattlify/))
- [A Tour of Rattle](https://github.com/garyriver/tour-of-rattle) - Twenty interactive lessons that compile in the browser and show proof goals and assembly. ([Site](https://garyriver.github.io/tour-of-rattle/))
- [Learn Rattle](https://www.gcjana.in/courses/learn-rattle/) - Free course in 19 chapters with 59 proof exercises that AnTT checks in the browser.
- [AnTT Reader](https://github.com/starius/anttapp) - Offline Android course in English and Russian on reading AnTT statements, with 66 lessons and 155 exercises.
- [Code That Carries Its Proof](https://github.com/ldicocco/Code-That-Carries-Its-Proof) - Book for Rust programmers on dependent types, contracts and proofs, comparing AnTT with Lean 4.
- [Rattle documentation (rattle-foundation)](https://github.com/rattle-foundation/docs) - Guided lessons on contracts, loops and lemmas with recorded compiler output, for the foundation's fork. ([Site](https://docs.rattlefoundation.org))
- [Rattle guidelines](https://github.com/segments-rs/rattle-guidelines) - Draft style guide of named rules for code, contracts, specifications and proofs, for people and coding agents.

### Tutorials and examples

- [Rattle by Example](https://rattlebyexample.com/) - 78 illustrated examples, from Hello World to contracts and proofs. ([Source](https://github.com/drpaneas/rattlebyexample))
- [Tests pass, the proof fails](https://github.com/shaonkabir8/rattle-by-example) - Runnable tour of bugs that unit tests miss and contracts catch.
- [rattle-demos](https://github.com/wurly200a/rattle-demos) - Three versions of one program, showing how code, contracts and proofs change together.
- [rattle-examples](https://github.com/rattle-tools/rattle-examples) - Proofs that pass next to proofs the checker rejects.
- [rattle-example](https://github.com/luojia65/rattle-example) - Minimal project that builds outside the official monorepo.
- [rattle-guide](https://github.com/ChinmayBhattt/rattle-guide) - Beginner's guide with diagrams and a starter template.
- [Simple tutorial](https://github.com/tnakae/rattle-simple-tutorial) - Rattle and AnTT by retyping examples, in English and Japanese.
- [Rattle tutorial (Chinese)](https://github.com/lispking/rattle-tutorial) - Online tutorial on the language and program verification.
- [Rattle examples (Persian)](https://github.com/Beig-Rules/rattle-examples-fa) - Verified contract samples with Persian and English explanations.
- [Rattle, deux langages (French)](https://github.com/valorisa/Rattle-Two-Languages) - Guide to both languages named Rattle, with runnable examples.
- [rattle-famous-bugs](https://github.com/artempartos/rattle-famous-bugs) - Eleven famous bugs, such as Heartbleed and goto fail, that the prover refuses while their fixes prove.
- [rattle-todo](https://github.com/jtrefry/rattle-todo) - Complete small program to read: command-line todo list with modules, a crash-safe file store and tests.
- [Rattle guide (Japanese)](https://github.com/t-keisuke-0/study_rattle) - Eight-step beginner course with diagrams, quizzes and fill-in exercises that run in the browser. ([Site](https://t-keisuke-0.github.io/study_rattle/))
- [Rattle with Your AI](https://github.com/Phil-Lambda/rattle-with-your-ai) - Companion code of a book: three apps built in stages, exercises, and 55 packages the compiler refuses on purpose.

### Playgrounds

- [rattle-playground (Mereithhh)](https://github.com/Mereithhh/rattle-playground) - Cloud playground with a 10-minute tour and playable verified demos.
- [rattle-playground (huseyinasan)](https://github.com/huseyinasan/rattle-playground) - Five guided experiments on specifications and counterexamples.
- [rattle-tab](https://github.com/yacinealloul/rattle-tab) - AnTT compiled to WebAssembly: paste a proof and your browser checks it.
- [rattlelab](https://github.com/vaibhavmule/rattlelab) - Interactive lab comparing tests with proofs.
- [rattle-arcade](https://github.com/MacHatter1/rattle-arcade) - Ten browser puzzles about bugs that a contract still allows. ([Play online](https://machatter1.github.io/rattle-arcade/))

### Articles

- [Three bugs in Anthropic's verified Rattle parser](https://modulovalue.com/blog/bugs-in-a-verified-parser/) - Where a verified parser still went wrong, and why the proofs allowed it.
- [We gave Rattle the wrong business rule. The proof passed.](https://kellerai.io/resources/rattle-business-rule) - Proofs check code against the spec, not the spec against intent.
- [Where the tokens go in verified code](https://chakibbelgaid.com/writing/rattle-zlib-tokens/) - Measures how much of Rattle's zlib is proof versus code.
- [I built Cargo for Rattle, then tested where formal proofs stop](https://adamm285-dev.github.io/rattle-scales/) - Lessons from writing a package manager in Rattle.
- [I benchmarked Rattle against C, Rust and Java](https://dhananjayan.com/blog/rattle-benchmarks) - Performance comparison with published code.
- [Rewriting everything in Rust to rewrite it again in Rattle](https://til.andrew-quinn.me/posts/rewriting-everything-i-have-ever-built-in-rust-so-i-can-rewrite-it-again-in-rattle/) - Porting personal projects through the Rust dialect.
- [Don't read the code, prove it](https://vanja.io/anthropic-rattle/) - Overview of what Rattle changes about code review.
- [Rattle vs Rust](https://hackernoon.com/rattle-vs-rust-anthropics-new-programming-language-proves-code-correct-down-to-the-x86-bytes) - Comparison for Rust developers.
- [The sacred object in mathematics](https://theconversation.com/the-sacred-object-in-mathematics-the-riemann-hypothesis-ai-and-a-proof-no-human-can-read-297276) - Background on the AnTT proof of the Generalized Riemann Hypothesis.
- [Rattle in Peace](https://github.com/scadastrangelove/rattle-in-peace) - Experiments on where contracts come from, with a bench of five real Rust bugs.
- [RATTLEd](https://github.com/SuarezPM/RATTLEd) - Two papers with data: what the contracts of public projects leave out, and what differential testing of the compiler finds.
- [Rattle spec gaps](https://github.com/Firsak/rattle-spec-gaps) - Experiment that plants 58 mistakes in a proved server and shows which ten the promises miss.
- [I audited Rattle, Anthropic's 13.28M-line language](https://www.garygitton.com/notes/rattle-lineage-audit) - Traces which parts of the repository are ports, new code or generated proofs.
- [Bringing Anthropic's Rattle proof checker to Rust](https://gavinray97.github.io/blog/bringing-anthropics-rattle-proof-checker-rust) - How `cargo-antt` checks AnTT contracts on ordinary safe Rust through Charon and Aeneas.

### News coverage

- [RuntimeWire](https://runtimewire.com/article/anthropic-makes-rust-like-rattle-public-as-an-unmaintained-research-preview) - Release announcement and context.
- [OfficeChai](https://officechai.com/ai/anthropic-releases-rattle-a-rust-like-language-built-to-prove-ai-written-code-is-correct/) - Rattle as a way to prove AI-written code correct.
- [explainx.ai](https://explainx.ai/blog/anthropic-rattle-verified-rust-like-language-antt-proof-checker-x86-model-research-preview-december-2026) - Explainer on the language, AnTT and the x86 model.
- [AI Weekly](https://aiweekly.co/alerts/anthropic-releases-rattle-verified-rust-like-systems-language) - Short release note.

### Discussions

- [Hacker News: Anthropic's Rattle Language](https://news.ycombinator.com/item?id=50953345) - Launch thread with more than 450 comments.
- [Hacker News: Three bugs in a verified parser](https://news.ycombinator.com/item?id=50958822) - Debate on what verification can and can't promise.
- [Creators' announcement](https://x.com/sujayakar314/status/2133978343532011879) - Post from one of the language's authors.

<p align="center"><a href="#contents"><img src="media/divider.svg" alt="Back to contents"></a></p>

## Editor Support

_Syntax highlighting, language servers and grammars. None of these are official, apart from the AnTT grammars in the official repository._

- [rattlekit](https://github.com/ohernandezdev/rattlekit) - Language server, linter and plugins for VS Code, Neovim, Helix, Zed, Emacs and JetBrains.
- [rattle-lsp (wamra)](https://github.com/wamra/rattle-lsp) - Definitions, references, hover with contracts, call hierarchy and safe rename.
- [rattle-editors](https://github.com/christopherkarani/rattle-editors) - Tree-sitter grammar with VS Code, Neovim and Helix support and AnTT highlighting inside contracts.
- [vscode-rattle](https://github.com/liubf21/vscode-rattle) - VS Code extension for `.rt` and `.antt` files with an open-goal proof explorer.
- [rattle-vscode](https://github.com/fakhrul62/rattle-vscode) - VS Code highlighting with contracts shown as AnTT, plus snippets.
- [tree-sitter-rattle](https://github.com/fakhrul62/tree-sitter-rattle) - Tree-sitter grammar that parses 99.97% of the `.rt` files in the official repository.
- [tree-sitter-antt](https://github.com/edom-editor/tree-sitter-antt) - Tree-sitter grammar for AnTT.
- [sublime-rattle](https://github.com/aahmed-se/sublime-rattle) - Syntax highlighting for Sublime Text.
- [rattle-ast-grep](https://github.com/IVRZ-da/rattle-ast-grep) - Structural search and rewrite rules for ast-grep.
- [SpecGuard](https://github.com/ozayyyy/SpecGuard) - Linter that catches vacuous and misleading contracts.
- [tree-sitter-rattle (IVRZ-da)](https://github.com/IVRZ-da/tree-sitter-rattle) - Tree-sitter grammar for Rattle and embedded AnTT, with queries and Python bindings.
- [Sidefang](https://github.com/Maokami/sidefang) - Neovim language server linking functions and contracts to their AnTT specs and proofs.
- [Pitviper](https://github.com/mahamsultana/pitviper) - VS Code extension with symbol input, contract hovers and an AnTT goals panel.
- [rattle-mode](https://github.com/widefox/rattle-mode) - Emacs major mode for `.rt` files with AnTT highlighting inside contracts.
- [antt-mode](https://github.com/widefox/antt-mode) - Emacs major mode for `.antt` files with a Unicode input method and Eglot support.
- [rattle-lsp (IVRZ-da)](https://github.com/IVRZ-da/rattle-lsp) - Tree-sitter based language server for `.rt` files that needs no compiler or Bazel.
- [ij-rattle](https://github.com/jonnyzzz/ij-rattle) - IntelliJ plugin with highlighting for `.rt` and `.antt` files and AnTT inside contracts.
- [highlightjs-rattle](https://github.com/rattle-school/highlightjs-rattle) - Highlight.js grammars for `.rt` and `.antt` files, with AnTT colored inside contracts.
- [monaco-rattle](https://github.com/rattle-school/monaco-rattle) - Highlighting of `.rt` and `.antt` files for the Monaco editor, with AnTT colored inside contracts.
- [vscode-rattle (rattle-foundation)](https://github.com/rattle-foundation/vscode-rattle) - VS Code extension that shows errors, open proof goals and counterexamples at their lines.
- [Rattle Highlight](https://github.com/jsl/rattle-highlight) - Dependency-free JavaScript highlighter for web pages and mdBook, with a proof checker in WebAssembly. ([Playground](https://rattleshed.dev/playground/))
- [Rattle IDE](https://github.com/markons/rattle-ide) - VS Code extension and language server that link functions to their AnTT proofs and prove packages from the editor.

<p align="center"><a href="#contents"><img src="media/divider.svg" alt="Back to contents"></a></p>

## Tooling

_Rattle ships with Bazel and nothing else. The community is filling in package managers, auditors and migration helpers._

### Package managers and build

- [maraca](https://github.com/apenugon/maraca) - Cargo-like package manager and toolchain manager that doesn't need Bazel. ([Registry](https://maraca.dev))
- [rattle-scales](https://github.com/adamm285-dev/rattle-scales) - Package manager without Bazel, with a proved build planner and a spec auditor.
- [snekpm](https://github.com/snekpm/snekpm) - Package manager with a built-in trust audit.
- [rattle-pm](https://github.com/Zdgsd/rattle-pm) - Lock-file-first package manager prototype.
- [rattle-package](https://github.com/rattle-tools/rattle-package) - Manifests, semver resolver, lock file, build, verify and test commands.
- [rules_rattle](https://github.com/TraceMachina/rules_rattle) - Bazel rules for Rattle projects.
- [cargo-rattle](https://github.com/cB-Sigma/cargo-rattle) - Use verified Rattle libraries from Rust and Cargo.
- [rattlebell](https://github.com/rattlebell/rattlebell) - Security-focused package manager and registry with the `bell` CLI. ([Registry](https://rattlebell.com))
- [Rattlery](https://rattlery.dev) - Package hub with a public log of signed uploads, proof re-checks of each version and the rtly client.
- [rattle-registry](https://github.com/papaonlegs/rattle-registry) - Unofficial Bazel module registry that resolves libraries by version and checks hashes and sources. ([Registry](https://rattle.onle.gs))
- [rack](https://github.com/rattlerack/rack) - Package manager with a prebuilt toolchain for Linux and Apple silicon, sandboxed builds and a signed registry that rechecks proofs. ([Registry](https://rattlerack.com))

### Verification and auditing

- [rattle-kit](https://github.com/bordumb/rattle-kit) - Audits the trusted base and axioms, and fuzzes binaries against the x86 model.
- [rattle-specgap](https://github.com/Mukkandi-Sridhar/rattle-specgap) - Differential testing of AnTT's two kernels and a search for gaps between spec and intent.
- [rattle-audit](https://github.com/dhruvildarji/rattle-audit) - Lists what a human still has to review in a proved program.
- [rattle-explain](https://github.com/Socialpranker/rattle-explain) - Shows on each pull request which wrong code your contracts still accept.
- [Rattle-Attest](https://github.com/ozayyyy/Rattle-Attest) - Checks the axioms and trusted base of verified programs in CI.
- [rattle-smith](https://github.com/junxzm1990/rattle-smith) - Csmith-style random program generator and differential test harness.
- [x86-model-difffuzz](https://github.com/kaito-zero/x86-model-difffuzz) - Tests the formal x86 model against a real CPU.
- [codeql-rattle](https://github.com/flisk-sh/codeql-rattle) - Rattle checks that report to GitHub code scanning through SARIF.
- [rattle-ffi-check](https://github.com/LiyangWan/rattle-ffi-check) - Checks `extern "C"` imports against C headers before linking.
- [rattle-frost](https://github.com/keithadler/rattle-frost) - Plain-English summary of what proofs allow, capability diffs and seccomp filters.
- [rattle-harness](https://github.com/pandalee99/rattle-harness) - Runs single tests, reruns failures and splits suites across CI workers.
- [rattle-witness](https://github.com/burhankhatri/rattle-witness) - Checks contracts against existing tests and independent examples.
- [rattle-proof-viewer](https://github.com/E174-nakamura/rattle-proof-viewer) - Web viewer that colors each function by verification status.
- [rattle-debug](https://github.com/MacHatter1/rattle-debug) - Local proof debugger that shows failed goals beside the source.
- [rattle-mutate](https://github.com/MacHatter1/rattle-mutate) - Mutation testing: shows which edits slip past the verifier.
- [contract-mutate-rt](https://github.com/Zdgsd/rattle-pm/tree/main/contract-mutate-rt) - Contract mutation harness: weakens each contract clause and asks the prover which mutants it rejects, so survivors name clauses that never pinned behaviour down.
- [rattle-diff](https://github.com/MacHatter1/rattle-diff) - Reviews contract changes in a pull request.
- [rattle-lens](https://github.com/MacHatter1/rattle-lens) - Map of functions, contracts, assumptions and proof dependencies.
- [rattle-couplet](https://github.com/notrabbits/rattle-couplet) - Checks whether a contract pins down one result, with an AnTT proof or two verified results.
- [rattle-stack tools](https://github.com/rattle-stack/tools) - Project generator, contract diff, proof-goal log reader and VS Code extension.
- [rattle-specguard](https://github.com/DevModee/rattle-specguard) - Static, git-diff and mutation auditor for weakened contracts and proof escapes.
- [definitely-proved](https://github.com/ndokutovich/definitely-proved) - External machine-checked contracts for unmodified Rust crates, in the style of DefinitelyTyped.
- [PyRattle](https://github.com/vgmakeev/pyrattle) - Contracts on typed Python functions, proved with AnTT.
- [rattle-cover](https://github.com/shbhmrzd/rattle-cover) - Finds fields a contract change stopped promising to preserve, with a GitHub Action.
- [RattleFuzz](https://github.com/iam-dev/rattle-fuzz) - Property and stateful invariant fuzzing with shrinking and failure replay.
- [rattlec (ANRGUSC)](https://github.com/ANRGUSC/rattlec) - Preview compiler for a language subset with runtime contract guards and parallel official proof builds.
- [rattle-guard](https://github.com/Krshs90/rattle-guard) - Static auditor for vacuous contracts, axioms and unproved targets, with SARIF output and a GitHub Action.
- [Provably](https://github.com/hikionori/provably) - Cargo command that checks contracts on existing Rust functions, with AnTT rechecking the proofs.
- [rattle-doc](https://github.com/by77er/rattle-doc) - Documentation generator like rustdoc that labels what is proved of each function and what the proofs assume.
- [rattle-warden](https://github.com/davesanvil/rattle-warden) - Finds lines in a change that weaken contracts, tests or CI checks, with a GitHub Action.
- [rattle-compiler-errors](https://github.com/martinshane/rattle-compiler-errors) - Explains 275 compiler refusals and shows a proved fix for nearly all of them.
- [antt-synth](https://github.com/saadfikri/antt-synth) - Fills open AnTT proof goals by trying tactics and checking each candidate with AnTT.
- [Charmer](https://github.com/Tracework1/Charmer) - Finds wrong answers a contract still accepts and edits that weaken it, without the compiler.
- [Baby](https://github.com/punnerud/baby-rattle-types) - Checks number ranges declared in comments for 29 languages, with optional AnTT checking of the proofs.
- [Proofread](https://github.com/web3wikis/proofread) - Explains contracts in plain English and flags pull requests that weaken them, without the compiler. ([Site](https://web3wikis.github.io/proofread/))
- [A64 Crosscheck](https://github.com/ethaenall/a64-crosscheck) - Compares AArch64 machine code on a real processor with the Lean models of two community ARM64 ports.
- [Rattle Testkit](https://github.com/karthik1219/rattle-testkit) - Repeats Bazel tests, compares results before and after a change, and builds an offline dashboard.
- [fang (King4s)](https://github.com/King4s/fang) - Separate language whose CLI audits `.rt` and AnTT files for trusted code and axioms.

### Migration and interop

- [rattle-anything](https://github.com/fatihuzuntas/rattle-anything) - Port code to Rattle, compare it with the original, then prove its contracts.
- [rust2rattle](https://github.com/cykaan/rust2rattle) - Splits a Rust project into a thin I/O shell and a provable pure core.
- [rattle-ready](https://github.com/Jenak26/rattle-ready) - Checks whether a Rust codebase is ready for Rattle.
- [does-it-work-on-rattle](https://github.com/Se9uencer/does-it-work-on-rattle) - The 100 most downloaded Rust crates tried on Rattle, and what stops them.
- [rust-on-rattle](https://github.com/vibed-and-tested/rust-on-rattle) - Experiments compiling ordinary Rust with the Rattle compiler.
- [typescript-rattle](https://github.com/Anveio/typescript-rattle) - Incremental TypeScript to Rattle migration on Bun.
- [ts-prove](https://github.com/Anveio/ts-prove) - JSDoc contracts for existing TypeScript, turned into Rattle proofs.
- [rattle-mir2c](https://github.com/cokeandrice/rattle-mir2c) - Translates Rattle MIR to C11 for small integer kernels.
- [rattle-port](https://github.com/Zdgsd/rattle-port) - Scaffolds crates from npm packages and tracks porting progress per function.
- [Maracas](https://github.com/mysticriverx/maracas) - Ports C to Rattle and gates agent changes on proofs and fuzzing against the original.
- [rattle-migrate](https://github.com/omnet-systems/rattle-migrate) - Translates C functions or projects into the Rust dialect, with a review report and an agent skill.
- [RattleLuau](https://github.com/Layfate/RattleLuau) - Compiles the Rust dialect to readable Luau for Roblox, skipping contracts.
- [@proven](https://github.com/UnknownHacker1/proven-py) - Python decorator that compiles integer and list functions once they are proved to match the original.
- [pyttle](https://github.com/thevilledev/pyttle) - Framework for Python extension modules in the style of PyO3, tested but not proved.
- [Rattle2Rust](https://github.com/ANRGUSC/rattle2rust) - Translates scalar functions to `no_std` Rust for 32-bit RISC-V and checks the machine code in Lean.
- [rattle-boundary](https://github.com/Folch/rattle-boundary) - Generates runtime checks from contracts for Rust code that calls Rattle libraries.
- [rattle2](https://github.com/kixel-ai/rattle2) - Translates proved MIR to Rust, and experimentally to LLVM, TypeScript and WebAssembly, for other platforms.
- [PyRattle (QuicqDev)](https://github.com/QuicqDev/PyRattle) - Runs compiled programs from Python and exchanges text, bytes or JSON over standard I/O.
- [rattle-it](https://github.com/emregundogdu0/Rattle_Anything) - Ports small Python functions with contracts that state everything the function computes.

### AI agents and skills

- [proofloop](https://github.com/vpetreski/proofloop) - Claude writes the code and the proof, AnTT decides, and you only read the spec.
- [proofbench](https://github.com/archit15singh/proofbench) - 100 AnTT proof-repair tasks for comparing coding agents.
- [rattle-assure](https://github.com/EuanSmith2/rattle-assure) - Catches agents that fake proofs.
- [rattle-and-agent-skills](https://github.com/rattle-tools/rattle-and-agent-skills) - Rattle contracts that enforce behavior policies for Agent Skills.
- [understanding-rattle](https://github.com/Devanshupardeshi/understanding-rattle) - Skill that guides an agent from requirements to a complete Rattle program.
- [rattle-claude-plugin](https://github.com/fakhrul62/rattle-claude-plugin) - Claude Code plugin for working with Rattle.
- [rattle-skill](https://github.com/gizmax/rattle-skill) - Agent skill for writing and proving Rattle code.
- [rattle-mcp-server](https://github.com/martinshane/rattle-mcp-server) - MCP server written in Rattle that reports GitHub pull request status.
- [rattle-lora](https://github.com/JMHenri/rattle-lora) - Rattle-100 benchmark and a LoRA fine-tune for Rattle code generation.
- [Rattle On](https://github.com/xiaolai/rattle-on) - MCP server that proves design models and replays their cases against Python and Go code.
- [Sistrum](https://github.com/relationalproof/sistrum) - Referee for agents porting libraries: rebuilds each step and records which functions are safe, total and proved.
- [rattlecage](https://github.com/offlineartisan/rattlecage) - Agent skills and portable proofs for optimizing audio and signal-processing code.
- [Rattle Playbook](https://github.com/umeramin-durrani/rattle-playbook) - Uncompiled contract sketches for payments, booking and permissions, with an agent skill that drafts contracts from specs.
- [SVMini](https://github.com/kartsan03/svmini) - Local 4B model that writes AnTT proofs, with a hole-search prover that runs on a CPU.
- [port-to-rattle-anything](https://github.com/NicolasBecasAzagra/port-to-rattle-anything) - Agent skill that ports programs, compares them with the original and then proves contracts.

<p align="center"><a href="#contents"><img src="media/divider.svg" alt="Back to contents"></a></p>

## Ports and Forks

_The official compiler only targets x86-64 Linux, and Anthropic doesn't accept contributions. The community ports and maintains it instead._

### macOS and ARM64

- [rattle-arm (jiayaoqijia)](https://github.com/jiayaoqijia/rattle-arm) - Write, prove and run Rattle natively on Apple silicon.
- [Rattle MPE](https://github.com/punnerud/rattle-mpe) - Self-hosting port to native arm64 macOS.
- [rattle (xymoxy)](https://github.com/xymoxy/rattle) - Self-hosted Apple silicon port of the compiler and AnTT.
- [rattle-arm64 (bruce3401)](https://github.com/bruce3401/rattle-arm64) - Experimental ARM64 backend, starting with macOS.
- [rattle-mac](https://github.com/saadfikri/rattle-mac) - Native ARM64 macOS build with a precompiled standard library.
- [rattle-arm64 (Droptops)](https://github.com/Droptops/rattle-arm64) - Native AArch64 Linux port for DGX Spark-class machines.
- [Mojave-Rattle](https://github.com/jsschrstrcks1/Mojave-Rattle) - AnTT proof checking natively on arm64 macOS.
- [antt-macos](https://github.com/hehamalainen/antt-macos) - Both AnTT proof checkers on Apple silicon.

### Other platforms

- [rattle-power](https://github.com/Scottcjn/rattle-power) - Backends and processor models for POWER, ARM64 Linux, macOS and MIPS64.
- [rattle-windows-compiler](https://github.com/olekspa/rattle-windows-compiler) - Native Windows x64 port of the compiler and AnTT.
- [rattle-win](https://github.com/mohamedmastouri-hue/rattle-win) - Runs Rattle's Linux binaries on Windows without WSL.
- [rattle-android-arm64](https://github.com/kez-lab/rattle-android-arm64) - AArch64 backend linked straight into Android through JNI.
- [rattle-player](https://github.com/babasha/rattle-player) - Interprets single-threaded Linux programs on Windows without WSL, tested against Linux but not verified.
- [rattle-vspa](https://github.com/jost249/rattle-vspa) - Backend for the NXP VSPA2 vector DSP, with a Lean model, proved kernels and a fast simulator.
- [Rattle Core](https://github.com/oxura/rattle-core) - Toolchain for Android apps with an ARM64 compiler, UI library, hot reload and a language server.

### Browser and WebAssembly

- [rattle-wasm (justbecauselabs)](https://github.com/justbecauselabs/rattle-wasm) - Rattle's path tracer running in the browser.
- [rattle-wasm (RattleNative)](https://github.com/RattleNative/rattle-wasm) - WebAssembly backend and SDK built from MIR, with Cloudflare Workers examples.
- [rattle-wasm (by77er)](https://github.com/by77er/rattle-wasm) - WebAssembly backend for whole programs, with an AnTT proof that the module keeps the verified claim.
- [rattle-wasm-llvm](https://github.com/midagedev/rattle-wasm-llvm) - Compiles libraries to WebAssembly through LLVM for JavaScript to call, tested but not proved.
- [ygg-rattle-wasm](https://github.com/mozabes/ygg-rattle-wasm) - Compiles whole programs to WebAssembly for browsers and Node, with threads, files, sockets and WebGPU.

### Community forks

- [Open Rattle](https://github.com/openrattleorg/rattle) - Most active fork, open to contributions, with more than a thousand commits on top of upstream. ([Website](https://openrattle.org))
- [rattlelang/rattle](https://github.com/rattlelang/rattle) - Community fork that tracks upstream and develops independently.
- [Rattlex](https://github.com/chigwell/rattlex) - Maintained fork that accepts pull requests.
- [rattle-foundation/rattle](https://github.com/rattle-foundation/rattle) - Independent continuation that takes contributions, with prebuilt releases for Linux and Windows. ([Website](https://rattle-foundation.github.io))
- [Guizo](https://github.com/guizo-lang/guizo) - Independent fork that takes pull requests, lists corrected faults and ships a prebuilt x86-64 Linux compiler; experimental and unaudited. ([Website](https://guizo-lang.org))

<p align="center"><a href="#contents"><img src="media/divider.svg" alt="Back to contents"></a></p>

## Libraries

_Most libraries ship AnTT proofs of what they compute. Many are ports of well-known Rust crates and keep the original interface._

### Async runtimes

- [ratio](https://github.com/xuckless/ratio) - Runtime on io_uring with stackless tasks on work-stealing workers.
- [rattle-async](https://github.com/danieljohnmorris/rattle-async) - Lock-free runtime with AnTT-verified reactor modes.
- [rokio](https://github.com/KiwiPopLLC/rokio) - Experimental Tokio-style runtime.
- [kyodo](https://github.com/zycbobby/kyodo) - Single-threaded epoll runtime with async synchronization primitives.
- [coil](https://github.com/chalfel/coil) - Thread-per-core executor with timers, channels and TCP.
- [otp-rattle](https://github.com/jaher/otp-rattle) - Erlang/OTP runtime and behaviours, modelled and proved in AnTT.
- [rattle-async (by77er)](https://github.com/by77er/rattle-async) - Work-stealing runtime with TCP, timers and cancellation, proved not to lose tasks or wakeups.

### Web and networking

- [rattly](https://github.com/boracomet/rattly) - Gin-style web framework with routing, middleware, sessions, JWT and RBAC on the standard library alone.
- [keratine](https://github.com/benelog/keratine) - Web framework with HTTP/2, TLS 1.3, templates, an HTTP client, OpenTelemetry tracing, and SQLite, MySQL, PostgreSQL and libSQL drivers.
- [rattle-api](https://github.com/umairhaider/rattle-api) - HTTP API framework with extractors, OpenAPI docs, TLS, HTTP/2 and WebSockets.
- [cascabel](https://github.com/jsl/cascabel) - Web framework where contracts are the reviewed product and implementations are generated.
- [rwf](https://github.com/vcombey/rwf) - Typed HTML, OpenAPI routes and PostgreSQL.
- [hum](https://github.com/Hardt-LLC/hum) - One router for HTML and JSON APIs, with OpenAPI schemas derived from types.
- [akashi](https://github.com/relationalproof/akashi) - HTTP framework with a verified radix router.
- [rattle-web](https://github.com/jorgsowa/rattle-web) - Small framework with a proved path from request bytes to response bytes.
- [RattleWire](https://github.com/relationalproof/RattleWire) - HTTP and WebSocket library.
- [rattle-pack](https://github.com/jrusso1020/rattle-pack) - HTTP/1.1, PostgreSQL, property testing and I/O fault injection.
- [rattle-tls (safdafang)](https://github.com/safdafang/rattle-tls) - Sans-IO TLS 1.3 with hybrid post-quantum key exchange.
- [rattle-tls (danieljohnmorris)](https://github.com/danieljohnmorris/rattle-tls) - TLS 1.3 without C code, tested live against OpenSSL.
- [rattle-https-tls](https://github.com/martinshane/rattle-https-tls) - HTTPS client built on BearSSL.
- [rattle-dns](https://github.com/safdafang/rattle-dns) - Zero-allocation DNS wire-format parser and serializer.
- [percent-encoding-rattle](https://github.com/jiayaoqijia/percent-encoding-rattle) - URL percent-encoding, proved for every input.
- [form_urlencoded-rattle](https://github.com/jiayaoqijia/form_urlencoded-rattle) - Web form data, proved against the URL standard.
- [httpdate-rattle](https://github.com/jiayaoqijia/httpdate-rattle) - HTTP header dates, proved against the calendar rules.
- [rattle-web (hikashop-nicolas)](https://github.com/hikashop-nicolas/rattle-web) - Experimental HTTP/1.1, HTTP/2 and TLS 1.3 server with AnTT proofs of protocol behavior.
- [hpack-rattle](https://github.com/jiayaoqijia/hpack-rattle) - HTTP/2 header compression ported from `loona-hpack`, proved against RFC 7541.
- [rattle-tls (mikekelly)](https://github.com/mikekelly/rattle-tls) - Sans-IO TLS 1.3 client and server for one post-quantum profile, with proved AES-GCM and key schedule.
- [rattle-h2 (by77er)](https://github.com/by77er/rattle-h2) - HTTP/2 and HPACK server and client with AnTT proofs of protocol limits.
- [rattle-grpc](https://github.com/by77er/rattle-grpc) - Protocol Buffers and gRPC server and client with code generation and AnTT proofs.
- [sfv-rattle](https://github.com/jiayaoqijia/sfv-rattle) - Structured Field Values for HTTP, parsed and serialized, proved against RFC 9651.
- [rattle-http](https://github.com/omnet-systems/rattle-http) - HTTP/1.1 framework with a router, JSON and static files, and a request parser proved panic-free.
- [rattle-mcp](https://github.com/papaonlegs/rattle-mcp) - Model Context Protocol server core with stdio and HTTP transport rules, proved total and panic-free.
- [rattle-mqtt](https://github.com/dmattp/rattle-mqtt) - MQTT 3.1.1 client over TCP, tested against Mosquitto.
- [rattle-network](https://github.com/roflcopterpanda/rattle-network) - TCP/UDP stack for IPv4 and IPv6 with proved headers, endpoints and sockets, compared with smoltcp.
- [quic-rattle](https://github.com/jiayaoqijia/quic-rattle) - Sans-IO QUIC version 1 and libp2p over it, proved never to panic.
- [Fang (hvckfy)](https://github.com/hvckfy/Rattle-Fang) - Gin-inspired HTTP/1.1 framework with routing, middleware, a worker pool and WebSockets.
- [tls-rattle](https://github.com/jiayaoqijia/tls-rattle) - TLS 1.3 client, server and QUIC handshake with certificate checks, proved never to panic.
- [rattle-http1](https://github.com/mikekelly/rattle-http1) - Sans-IO HTTP/1.1 client and server engines for a small profile, proved equal to a model of the RFCs.
- [raft-rattle](https://github.com/jiayaoqijia/raft-rattle) - Raft consensus core of one node, ported from the `raft` crate and proved against its definition.
- [rattle-service](https://github.com/by77er/rattle-service) - Composable service layers for authorization, limits, timeouts and logging, with proofs about whole stacks.
- [smoltcp-rattle](https://github.com/jiayaoqijia/smoltcp-rattle) - TCP/IP stack for small devices after `smoltcp`, with proved TCP, UDP and ICMP sockets.
- [etherparse-rattle](https://github.com/jiayaoqijia/etherparse-rattle) - Network packet parser after the `etherparse` crate, with every layer proved to lie inside its packet.
- [rattle-framework-axum](https://github.com/jtrefry/rattle-framework-axum) - Axum-style HTTP and WebSocket server library where unguarded or unreachable routes do not compile.
- [discv5-rattle](https://github.com/jiayaoqijia/discv5-rattle) - Ethereum node discovery (discv5.1 and node records), proved never to panic.
- [libp2p-rattle](https://github.com/jiayaoqijia/libp2p-rattle) - Parts of libp2p for Ethereum consensus clients, such as Noise, yamux and gossipsub, proved never to panic.
- [matchit-rattle](https://github.com/jiayaoqijia/matchit-rattle) - URL router after the `matchit` crate, proved to pick the route its definition picks.
- [Proven](https://github.com/proven-api/Proven) - API framework where coding agents write handlers and proofs against AnTT contracts that people approve.
- [rattle-observability](https://github.com/by77er/rattle-observability) - HTTP metrics for Prometheus and OpenTelemetry export, with proved counters and queue; the network code is unproved.
- [rattle-tls (by77er)](https://github.com/by77er/rattle-tls) - TLS 1.3 over any byte stream: proved wrapper around rustls, with SPIFFE workload identities.
- [rattle-osc7501](https://github.com/RattleNative/rattle-osc7501) - Program Status Protocol (OSC 7501) codec, stream scanner and record store for terminals, with AnTT contracts.
- [rattlevel](https://github.com/rattlebell/rattlevel) - Laravel-style web framework with routing, models, queues, mail and views, without contracts so far.
- [rattle-streaming-poc](https://github.com/nielsencampos/rattle-streaming-poc) - Kafka and PostgreSQL clients with AnTT proofs, built in documented phases around live earthquake data.
- [rattle-sctp](https://github.com/3vilM33pl3/rattle-sctp) - User-space SCTP engine with multihoming and failover, in a compiler fork that adds native Linux SCTP sockets.
- [rattle-framework-web](https://github.com/jtrefry/rattle-framework-web) - Server-rendered web framework where routes without a login check and code that can panic do not compile.
- [rattle-postgresql-wire-protocol](https://github.com/martinshane/rattle-postgresql-wire-protocol) - Encodes PostgreSQL queries and parses rows and errors, checked against protocol 3.0 specifications.
- [rattle-cidr](https://github.com/telotonet/rattle-cidr) - IPv4 prefixes and a routing table proved to return the longest matching prefix.
- [rattle-web (martinshane)](https://github.com/martinshane/rattle-web) - Website starter with a proved HTTP request parser, response builder and HTML escaping.
- [rattle-framework-jobs](https://github.com/jtrefry/rattle-framework-jobs) - Background jobs saved in the same change as the app's data, without a separate queue server.
- [rattle-framework-upload](https://github.com/jtrefry/rattle-framework-upload) - Streams form uploads to disk with size limits and random file names.
- [rattle-framework-email](https://github.com/jtrefry/rattle-framework-email) - Builds email messages, refuses header injection and sends them through a local mail server.
- [discord.rt](https://github.com/discord-rt/discord.rt) - Discord bot library with gateway, REST, slash commands and voice; protocol parts are proved, the main library is not.

### Serialization and formats

- [coilson](https://github.com/iluebbe/coilson) - JSON with contracts that say exactly which texts are accepted, and as what.
- [rason](https://github.com/relationalproof/rason) - JSON with borrowed strings and typed derives.
- [rattle-json (chigwell)](https://github.com/chigwell/rattle-json) - Read, search, edit and write JSON.
- [rattle-json-library](https://github.com/martinshane/rattle-json-library) - Bounded JSON reading and writing with duplicate-safe lookups.
- [ravel](https://github.com/KiwiPopLLC/ravel) - Format-independent serialization framework. ([JSON](https://github.com/KiwiPopLLC/ravel-json))
- [coilproto](https://github.com/iluebbe/coilproto) - Protocol Buffers wire format, proved to read back what it wrote.
- [parquet-rt](https://github.com/relationalproof/parquet-rt) - Parquet reader and writer, tested against arrow-rs.
- [rattle-columnar](https://github.com/Zu67/rattle-columnar) - Apache Arrow columnar execution with AVX-512.
- [rattle-markdown](https://github.com/VarunChopra261/rattle-markdown) - Markdown to HTML, proved free of script injection.
- [base64-rattle](https://github.com/jiayaoqijia/base64-rattle) - Base64 with SIMD, proved against RFC 4648.
- [uuid-rattle](https://github.com/jiayaoqijia/uuid-rattle) - UUIDs, proved against RFC 9562.
- [semver-rattle](https://github.com/jiayaoqijia/semver-rattle) - Semantic versions and Cargo requirements.
- [bytes-rattle](https://github.com/jiayaoqijia/bytes-rattle) - Shared byte buffers with the interface of the `bytes` crate.
- [byteorder-rattle](https://github.com/jiayaoqijia/byteorder-rattle) - Big-endian and little-endian numbers.
- [leb128-rattle](https://github.com/jiayaoqijia/leb128-rattle) - Variable-length integers.
- [rattle-mark](https://github.com/benelog/rattle-mark) - Library that renders CommonMark with GitHub's extensions through a single `render` function, proved to write only escaped text and tags from a list, and to end without a panic.
- [postcard-rattle](https://github.com/jiayaoqijia/postcard-rattle) - Typed subset of postcard 1.2.0, proved to decode a field and keep the rest of the input.
- [rmp-rattle](https://github.com/jiayaoqijia/rmp-rattle) - MessagePack headers, strings and binary data from rmp 0.8.15, proved to read back.
- [RattleJSON](https://github.com/Layfate/RattleJSON) - JSON library and CLI with streaming, lossless numbers, JSON Patch and a proved kernel.
- [ratjson](https://github.com/ay27/ratjson) - RFC 8259 JSON parser with proved grammar, JSON Pointer, diff and C bindings.
- [rattle-toml](https://github.com/papaonlegs/rattle-toml) - TOML 1.0 parser with typed getters, proved total and panic-free and tested against toml-test.
- [rattle-time](https://github.com/papaonlegs/rattle-time) - UTC dates, epoch conversion and strict RFC 3339 parsing, proved total and panic-free.
- [fdt-rattle](https://github.com/jiayaoqijia/fdt-rattle) - Flattened device tree reader, proved to return exactly the nodes and properties in the specification.
- [coilcsv](https://github.com/iluebbe/coilcsv) - CSV reader and writer, proved to accept exactly the grammar and read back what it wrote.
- [chrono-rattle](https://github.com/jiayaoqijia/chrono-rattle) - Dates, times, offsets and RFC 3339 text after the `chrono` crate, with proved calendar rules.
- [rattle-xml](https://github.com/relationalproof/rattle-xml) - XML 1.0 parser, validator, DOM and canonicalizer with a streaming mode and proved command-line tools.
- [fatfs-rattle](https://github.com/jiayaoqijia/fatfs-rattle) - Reads and writes FAT12, FAT16 and FAT32 volumes with long names, and mounts them through FUSE.
- [rattle-ssz](https://github.com/parithosh/rattle-ssz) - Ethereum's Simple Serialize with hashing, proved against EthLib and also packaged as a crate for stable Rust.
- [gguf-rattle](https://github.com/jiayaoqijia/gguf-rattle) - Reader for GGUF model files that keeps every tensor inside the file, proved against a written format definition.
- [pulldown-cmark-rattle](https://github.com/jiayaoqijia/pulldown-cmark-rattle) - CommonMark parser and HTML writer after the `pulldown-cmark` crate, proved to balance tags and escape text.
- [safetensors-rattle](https://github.com/jiayaoqijia/safetensors-rattle) - Reader and writer for safetensors model files, proved to accept exactly the files of a written format definition.
- [rattle-json (brianegge)](https://github.com/brianegge/rattle-json) - JSON reader and writer proved to round-trip and to accept exactly its grammar, compared with orjson on safety.
- [borsh-rattle](https://github.com/jiayaoqijia/borsh-rattle) - Binary format of NEAR and Solana programs after the `borsh` crate, proved to have one encoding per value.
- [base32-rattle](https://github.com/jiayaoqijia/base32-rattle) - Base32 in eleven alphabets after the `base32` crate, proved against a definition; the round trip is only tested.
- [kdbx](https://github.com/BackendCat/kdbx) - Reads and edits KeePass password files as a library and a command, proved to leave the rest of the file as it was.
- [rattle-timezones](https://github.com/alexvresearch/rattle-timezones) - UTC and local time conversion for 597 IANA zones, with proved handling of skipped and repeated hours.
- [rattle-cobs](https://github.com/telotonet/rattle-cobs) - COBS byte framing, proved to read back what it wrote and to output no zeros.
- [rattle-cron](https://github.com/telotonet/rattle-cron) - Parser and matcher for five-field cron expressions, with the matcher proved against a specification.
- [data-encoding-rattle](https://github.com/jiayaoqijia/data-encoding-rattle) - Hexadecimal, base32, base64 and custom alphabets after the `data-encoding` crate, with a proved round trip.

### Text and Unicode

- [coilregex](https://github.com/iluebbe/coilregex) - Regular expressions, proved to find the first match and its longest end.
- [aho-corasick-rattle](https://github.com/jiayaoqijia/aho-corasick-rattle) - Multi-pattern search, proved to find exactly the right matches.
- [memchr-rattle](https://github.com/jiayaoqijia/memchr-rattle) - AVX2 byte and substring search.
- [unicode-normalization-rattle](https://github.com/jiayaoqijia/unicode-normalization-rattle) - NFC, NFD, NFKC and NFKD, proved against the Unicode standard.
- [unicode-ident-rattle](https://github.com/jiayaoqijia/unicode-ident-rattle) - Identifier character classes, proved for every code point.
- [heck-rattle](https://github.com/jiayaoqijia/heck-rattle) - Case conversions such as snake_case and CamelCase for all of Unicode.
- [strsim-rattle](https://github.com/jiayaoqijia/strsim-rattle) - Levenshtein and Damerau-Levenshtein distances.
- [zmij-rattle](https://github.com/jiayaoqijia/zmij-rattle) - Shortest round-trip float-to-text conversion.
- [rattle-hyphenation](https://github.com/MaratLOTR/rattle-hyphenation) - Hyphenation in six languages, inspired by Pyphen.
- [rattle-hangul](https://github.com/kmsk99/rattle-hangul) - Korean text utilities, ported from es-hangul.
- [unicode-segmentation-rattle](https://github.com/jiayaoqijia/unicode-segmentation-rattle) - Grapheme cluster, word and sentence boundaries, proved against Unicode 18.
- [rattle-utf8](https://github.com/maxjski/rattle-utf8) - AVX2 UTF-8 validator with AnTT proofs for the function and its assembly.
- [html5-parser](https://github.com/olivetty/html5-parser) - HTML5 tokenizer and tree builder, proved never to abort and always to end.
- [encoding_rs-rattle](https://github.com/jiayaoqijia/encoding_rs-rattle) - All 40 web text encodings with the encoding_rs interface, proved against the WHATWG Encoding Standard.
- [regex-automata-rattle](https://github.com/jiayaoqijia/regex-automata-rattle) - Regular expressions with the syntax of the `regex` crate and a proved PikeVM matcher.
- [similar-rattle](https://github.com/jiayaoqijia/similar-rattle) - Text and list diffs after the `similar` crate, proved to give both sides back.
- [fst-rattle](https://github.com/jiayaoqijia/fst-rattle) - Compact sorted maps of byte strings after the `fst` crate, proved to return exactly what was stored.
- [ttf-parser-rattle](https://github.com/jiayaoqijia/ttf-parser-rattle) - TrueType and OpenType font reader after the `ttf-parser` crate, proved never to panic or read outside the font.
- [cssparser-rattle](https://github.com/jiayaoqijia/cssparser-rattle) - CSS tokenizer and serializers after the `cssparser` crate, proved against CSS Syntax Level 3.
- [rattle-wordpiece](https://github.com/papaonlegs/rattle-wordpiece) - BERT WordPiece tokenizer proved total and panic-free, with output tested against Hugging Face tokenizers.
- [forktongue](https://github.com/jowharshamshiri/forktongue) - International domain names (UTS #46) and Punycode, proved total and panic-free.
- [globset-rattle](https://github.com/jiayaoqijia/globset-rattle) - Path globs after the `globset` crate, with a proved matcher; the glob parser is only tested.
- [rattle-glob-matcher](https://github.com/martinshane/rattle-glob-matcher) - Glob matching over bytes, with a proof that escaped text matches only itself.
- [rattle-words](https://github.com/papaonlegs/rattle-words) - Splits text and code identifiers into search terms with light English stemming, proved total and panic-free.

### Cryptography

- [openssl-rattle](https://github.com/jiayaoqijia/openssl-rattle) - SHA-2, SHA-3, HMAC, HKDF, AES-GCM and ChaCha20-Poly1305, proved against their standards.
- [pqc-rattle](https://github.com/jiayaoqijia/pqc-rattle) - ML-KEM, ML-DSA, SLH-DSA, Falcon and HQC with hybrids for TLS and SSH.
- [rattle-crypto](https://github.com/safdafang/rattle-crypto) - Classical and post-quantum primitives with SIMD.
- [rattle-noise](https://github.com/safdafang/rattle-noise) - Noise Protocol Framework with hybrid post-quantum handshakes.
- [rattle-x509](https://github.com/safdafang/rattle-x509) - Strict ASN.1 DER parser and X.509 certificate validator.
- [rattle-mlkem](https://github.com/mikekelly/rattle-mlkem) - ML-KEM (FIPS 203), ported from SymCrypt.
- [mlkem-rattle](https://github.com/kriskwiatkowski/mlkem-rattle) - ML-KEM (FIPS 203).
- [rattle-mldsa](https://github.com/mikekelly/rattle-mldsa) - ML-DSA (FIPS 204), ported from libcrux.
- [rattle-x25519](https://github.com/mikekelly/rattle-x25519) - X25519, ported from HACL* and proved for every input.
- [rattle-ed448](https://github.com/mikekelly/rattle-ed448) - Ed448 signatures.
- [rattle-p384](https://github.com/mikekelly/rattle-p384) - P-384 ECDH and ECDSA.
- [ed25519-dalek-rattle](https://github.com/jiayaoqijia/ed25519-dalek-rattle) - Ed25519 signatures with the interface of `ed25519-dalek`.
- [rattle-sha2](https://github.com/mikekelly/rattle-sha2) - SHA-384, SHA-512 and HMAC, ported from HACL*.
- [rattle-sha3](https://github.com/mikekelly/rattle-sha3) - SHA-3 and SHAKE (FIPS 202).
- [blake3-rattle](https://github.com/jiayaoqijia/blake3-rattle) - BLAKE3 hashing.
- [chacha20-rattle](https://github.com/jiayaoqijia/chacha20-rattle) - ChaCha20 and XChaCha20, proved against RFC 8439.
- [sidewinder](https://github.com/oddurs/sidewinder) - AVX2 ChaCha20.
- [k256-rattle](https://github.com/jiayaoqijia/k256-rattle) - Keys, ECDSA, key recovery and ECDH on secp256k1, proved against SEC 1.
- [p256-rattle](https://github.com/jiayaoqijia/p256-rattle) - ECDSA signature verification on P-256, proved against SEC 1.
- [rattle-strict-der](https://github.com/borovikovd/rattle-strict-der) - Strict ASN.1 DER, ECDSA signature and Bitcoin BIP-66 encodings with AnTT proofs of canonical form.
- [tiny-keccak-rattle](https://github.com/jiayaoqijia/tiny-keccak-rattle) - Keccak-256, SHA-3, SHAKE and KMAC from the tiny-keccak crate, proved against FIPS 202.
- [x25519-dalek-rattle](https://github.com/jiayaoqijia/x25519-dalek-rattle) - X25519 key exchange with the x25519-dalek interface, proved against RFC 7748.
- [rattle-pki](https://github.com/mikekelly/rattle-pki) - X.509 certificates and requests for a post-quantum ML-DSA chain, with proved encoding and path checks.
- [provenjwt](https://github.com/CuKhoi/provenjwt) - HS256 JWT verifier proved to accept exactly what its specification allows, with attack tokens for testing other libraries.
- [rsa-rattle](https://github.com/jiayaoqijia/rsa-rattle) - RSA signatures with PKCS#1 v1.5 and PSS after the `rsa` crate, proved against RFC 8017.
- [hpke-rattle](https://github.com/jiayaoqijia/hpke-rattle) - Hybrid public key encryption proved against RFC 9180, including that the receiver opens what was sealed.
- [passhash](https://github.com/BackendCat/passhash) - Password hashing with Argon2id and scrypt, proved equal to a written definition of both.
- [aes-rattle](https://github.com/jiayaoqijia/aes-rattle) - AES with counter and CBC modes, proved against FIPS 197; constant time is not proved.
- [ratchet](https://github.com/BackendCat/ratchet) - Matrix end-to-end encryption (Olm and Megolm), proved to compute the messages the protocol prescribes.
- [chacha20poly1305-rattle](https://github.com/jiayaoqijia/chacha20poly1305-rattle) - ChaCha20-Poly1305 and XChaCha20-Poly1305 authenticated encryption, proved against RFC 8439.
- [schnorrkel-rattle](https://github.com/jiayaoqijia/schnorrkel-rattle) - Schnorr signatures on Ristretto255 (sr25519) with Merlin transcripts, proved against a written specification.
- [frost-ristretto255-rattle](https://github.com/jiayaoqijia/frost-ristretto255-rattle) - FROST threshold signatures of RFC 9591, proved to verify when enough honest signers take part.
- [vsss-rs-rattle](https://github.com/jiayaoqijia/vsss-rs-rattle) - Shamir and Feldman secret sharing, proved to recover the secret from enough shares.
- [aes-gcm-siv-rattle](https://github.com/jiayaoqijia/aes-gcm-siv-rattle) - AES-GCM-SIV authenticated encryption, proved against RFC 8452; constant time is not proved.
- [rs_merkle-rattle](https://github.com/jiayaoqijia/rs_merkle-rattle) - Merkle trees, proofs and multiproofs after the `rs_merkle` crate, proved against a definition of its trees.
- [aes-gcm-rattle](https://github.com/jiayaoqijia/aes-gcm-rattle) - AES-GCM authenticated encryption, proved against NIST SP 800-38D; constant time is not proved.
- [light-poseidon-rattle](https://github.com/jiayaoqijia/light-poseidon-rattle) - Poseidon hash over BN254 with Circom parameters, proved equal to a definition from the paper.
- [rattle-sha256](https://github.com/martinshane/rattle-sha256) - One-shot and streaming SHA-256, proved against FIPS 180-4.
- [der-rattle](https://github.com/jiayaoqijia/der-rattle) - Strict DER after the `der`, `spki` and `pkcs8` crates, proved to give each value one encoding.
- [p384-rattle](https://github.com/jiayaoqijia/p384-rattle) - ECDSA signature verification on P-384, proved against FIPS 186-5.
- [hmac-rattle](https://github.com/jiayaoqijia/hmac-rattle) - HMAC and PBKDF2 over SHA-2 after the `hmac` and `pbkdf2` crates, proved against RFC 2104 and RFC 8018.

### Compression and images

- [rattle-lz4 (safdafang)](https://github.com/safdafang/rattle-lz4) - Zero-allocation LZ4 block and frame format.
- [qoi](https://github.com/ThomasParas/qoi) - Encoder and decoder for the QOI image format, proved against a formal spec.
- [libultrahdr-rattle](https://github.com/Enter-tainer/libultrahdr-rattle) - Rewrite of Google's Ultra HDR gain-map JPEG library.
- [coiltile](https://github.com/iluebbe/coiltile) - QR codes, proved to read back the encoded text.
- [crc32fast-rattle](https://github.com/jiayaoqijia/crc32fast-rattle) - CRC-32 checksum ported from crc32fast, with proofs and an agent skill.
- [rattle-image](https://github.com/Zulut30/rattle-image) - Image library and CLI with PNG and JPEG codecs, OCR, upscaling and proved kernels.
- [snap-rattle](https://github.com/jiayaoqijia/snap-rattle) - Snappy compression, raw and framed, ported from the `snap` crate and proved against the format.
- [rattle-tar](https://github.com/papaonlegs/rattle-tar) - Ustar reader with GNU and PAX long names, proved total and panic-free.
- [rattle-gzip](https://github.com/papaonlegs/rattle-gzip) - Gzip framing and CRC-32 around the official verified inflate, proved total and panic-free.
- [crc-rattle](https://github.com/jiayaoqijia/crc-rattle) - Every CRC up to 128 bits, with 113 catalog algorithms, proved from polynomial division.
- [png-rattle](https://github.com/jiayaoqijia/png-rattle) - PNG reader and writer for every color type and bit depth, with proved filters, sizes and pixels.
- [ruzstd-rattle](https://github.com/jiayaoqijia/ruzstd-rattle) - Zstandard decoder proved never to panic, with its steps proved against RFC 8878.
- [zune-jpeg-rattle](https://github.com/jiayaoqijia/zune-jpeg-rattle) - Baseline and progressive JPEG decoder after the `zune-jpeg` crate, with proved pixel arithmetic.
- [lzma-rust2-rattle](https://github.com/jiayaoqijia/lzma-rust2-rattle) - LZMA, LZMA2 and XZ decoder after the `lzma-rust2` crate, proved against the format specifications.
- [image-webp-rattle](https://github.com/jiayaoqijia/image-webp-rattle) - WebP decoder and lossless encoder after the `image-webp` crate, with proved pixel arithmetic.
- [claxon-rattle](https://github.com/jiayaoqijia/claxon-rattle) - FLAC audio decoder after the `claxon` crate, with proved checksums, predictors and stereo decoding.
- [zip-rattle](https://github.com/jiayaoqijia/zip-rattle) - ZIP reader and writer with stored and DEFLATE members, with proved records and checksums; the archive code is tested.
- [zstream-rt](https://github.com/dkturingfz/zstream-rt) - Streaming gzip, zlib and DEFLATE decoder and encoder in bounded memory, with proved contracts.
- [rattle-vc-diff](https://github.com/Muhammad-B-Sayed/rattle-vc-diff) - VCDIFF patch decoder with scalar, AVX2 and AVX-512 cores, each proved to match one reference decoder.
- [rattle-compression](https://github.com/alexvresearch/rattle-compression) - GZIP, zlib, DEFLATE, Snappy, LZ4 and Zstandard, proved to decode whatever they encode.
- [showexif-engine](https://github.com/kestereverts/showexif-engine) - Reads photo metadata and writes clean copies in WebAssembly, ported from parts of ExifTool, proved panic-free.
- [webp-rattle](https://github.com/autoformalize-everything/webp-rattle) - Port of the libwebp decoder, proved to give the pixels that the WebP specification gives.
- [qrcode-rattle](https://github.com/jiayaoqijia/qrcode-rattle) - QR code generator after the `qrcode` crate, with proved error correction; module placement is only tested.

### Data structures

- [indexmap-rattle](https://github.com/jiayaoqijia/indexmap-rattle) - Hash map and set that keep insertion order.
- [smallvec-rattle](https://github.com/jiayaoqijia/smallvec-rattle) - Short vectors without allocation.
- [arrayvec-rattle](https://github.com/jiayaoqijia/arrayvec-rattle) - Fixed-capacity vector and string.
- [slab-rattle](https://github.com/jiayaoqijia/slab-rattle) - Stable keys for stored values.
- [lru-rattle](https://github.com/jiayaoqijia/lru-rattle) - Least-recently-used cache.
- [fixedbitset-rattle](https://github.com/jiayaoqijia/fixedbitset-rattle) - Bit sets of small numbers.
- [rattle-roaringbitmap](https://github.com/OnlyMyRailgun/rattle-roaringbitmap) - Roaring bitmaps with benchmarks against C and Rust.
- [coilmend](https://github.com/iluebbe/coilmend) - Reed-Solomon error correction.
- [Diamondback](https://github.com/MacHatter1/rattle-queue) - In-memory job queue that rejects late acknowledgements after a lease expires or a job changes hands.
- [coilroute](https://github.com/iluebbe/coilroute) - Dijkstra shortest paths with proofs that each route exists and none is cheaper.
- [rattle-dataframe](https://github.com/alexvresearch/rattle-dataframe) - DataFrames with CSV, Arrow and Parquet I/O, lazy queries, joins and proved contracts.
- [rattle-parallel](https://github.com/alexvresearch/rattle-parallel) - Data-parallel collections on reusable CPU workers with ordered pipelines, reductions, search, stable sorting and proved contracts.
- [roarproof](https://github.com/jpg/roarproof) - Roaring bitmaps with proved set operations, SIMD loops and file format.
- [BPlusTreeRattle](https://github.com/KentBeck/BPlusTreeRattle) - B+ tree map with proved lookup, insertion, removal and range iteration.
- [rattle-iter](https://github.com/telotonet/rattle-iter) - Map, filter, fold and other slice algorithms with contracts that state results as lists.
- [rattle-ds](https://github.com/omnet-systems/rattle-ds) - Data structures and algorithms for graphs, text and ranges, proved correct and total without preconditions.
- [hdrhistogram-rattle](https://github.com/jiayaoqijia/hdrhistogram-rattle) - High dynamic range histograms for latency percentiles, with proved buckets and quantiles.
- [hashbrown-rattle](https://github.com/jiayaoqijia/hashbrown-rattle) - Hash map and set with the hashbrown interface, proved to behave as a mathematical map.
- [petgraph-rattle](https://github.com/jiayaoqijia/petgraph-rattle) - Directed graphs with the petgraph interface and proved reachability, topological order and shortest paths.
- [rejoin](https://github.com/BackendCat/rejoin) - Replicated counters, register and set (CRDTs) whose merges are proved to converge.
- [rattle-search](https://github.com/papaonlegs/rattle-search) - In-memory full-text index with BM25 ranking, proved to return the best matches in order.
- [raptorq-rattle](https://github.com/jiayaoqijia/raptorq-rattle) - RaptorQ erasure code of RFC 6330: any block the decoder returns is proved to be the original.
- [virtio-queue-rattle](https://github.com/jiayaoqijia/virtio-queue-rattle) - Device side of a virtio split queue, proved against virtio 1.2 for any guest memory.
- [rstar-rattle](https://github.com/jiayaoqijia/rstar-rattle) - R*-tree of points after the `rstar` crate, proved to return the nearest point and all points in a box.
- [rattle-threads](https://github.com/alexvresearch/rattle-threads) - Reusable worker threads for loops, scoped jobs and reductions, with results proved to keep their order.
- [rattle-intervals](https://github.com/telotonet/rattle-intervals) - Sets of `u64` intervals, proved to stay sorted, merged and exact.
- [radix_trie-rattle](https://github.com/jiayaoqijia/radix_trie-rattle) - Radix trie after the `radix_trie` crate, with proved insertion, removal and longest-prefix lookup.
- [itertools-rattle](https://github.com/jiayaoqijia/itertools-rattle) - Iterator adaptors after the `itertools` crate, with 23 methods proved against definitions on lists.

### Math and machine learning

- [ml-with-rattle](https://github.com/ZW471/ml-with-rattle) - Tensors, autograd, layers, plotting and CUDA.
- [rattle-ode](https://github.com/vicgalle/rattle-ode) - ODE solvers with proved accuracy and floating-point error bounds.
- [num-bigint-rattle](https://github.com/jiayaoqijia/num-bigint-rattle) - Arbitrary-size integers with the interface of `num-bigint`.
- [coilbig](https://github.com/iluebbe/coilbig) - Arbitrary-size integers, proved exact.
- [sattle](https://github.com/ozanerdem/sattle) - Programmable SAT solver.
- [verified-trajectories](https://github.com/allwinlucious/verified-trajectories) - Motion trajectory generation, with math in Lean and code in Rattle.
- [rattleR](https://github.com/oryxonchain/rattleR) - Selected R operations, tested against GNU R.
- [rattle-machine-learning](https://github.com/alexvresearch/rattle-machine-learning) - Classical machine learning with linear models, trees, forests, k-means, pipelines and proved contracts.
- [rattle-geo](https://github.com/mraad/rattle-geo) - OGC spatial predicates and geometry repair, proved panic-free and compared with GEOS.
- [biginteger-rattle](https://github.com/mmurshed/biginteger-rattle) - Port of the BigMath big-integer library with proved limb, multiplication and division routines.
- [RattleCV](https://github.com/Sakiel2025/RattleCV) - Object detection post-processing with proved ranking and non-maximum suppression, plus Python bindings.
- [rattle-tensor](https://github.com/alexvresearch/rattle-tensor) - N-dimensional arrays with broadcasting, matrix products, gradients and AnTT contracts.
- [rattle-verified-llama-cpu-kernels](https://github.com/airjan-airlines/rattle-verified-llama-cpu-kernels) - Scalar llama.cpp kernels rewritten with proved floating-point error bounds.
- [unsatcert](https://github.com/BackendCat/unsatcert) - Checker for LRAT certificates from SAT solvers: an accepted formula is proved unsatisfiable.
- [isp-linear-solver](https://github.com/PicksPeng/isp-linear-solver) - Linear system solver proved to meet a requested residual tolerance, with a paper on its specification.
- [rattle-encoder](https://github.com/papaonlegs/rattle-encoder) - Runs small BERT sentence-embedding models on one CPU core, proved never to panic.
- [RattleSAT](https://github.com/mmsbrggr/rattlesat) - Multithreaded SAT solver whose satisfiable and unsatisfiable answers are proved correct.
- [tinymind-rattle](https://github.com/danmcleran/tinymind-rattle) - Builds the tinymind-rs embedded neural-network library proved memory safe, with contracts for fixed-point arithmetic.
- [Boros](https://github.com/RattleSolana/boros) - Machine learning framework with a proved CPU core, Python API and byte-for-byte replay of training runs.
- [rattle-linear-algebra](https://github.com/alexvresearch/rattle-linear-algebra) - Dense linear systems, least squares and symmetric eigenvalues, with contracts for the exact rounded results.
- [rattle-rng](https://github.com/ngomes82/rattle-rng) - Deterministic SplitMix random numbers for simulations, with the same output for any number of workers.
- [pvlib-rattle](https://github.com/VishnuKartha/pvlib-rattle) - Solar position and irradiance functions from pvlib-python, with contracts for the exact floating-point results.
- [rattle-topk](https://github.com/ArifMolon/rattle-topk) - Exact top-k search over `i8` vectors by inner product, proved to return the one correct list.
- [libm-rattle](https://github.com/jiayaoqijia/libm-rattle) - C math library with exact functions proved for every input; `sin`, `exp` and `pow` are only tested.
- [rattle-statistics](https://github.com/alexvresearch/rattle-statistics) - Probability distributions, hypothesis tests, confidence intervals and seeded random samples with proved contracts.
- [rattle-sparse-matrices](https://github.com/alexvresearch/rattle-sparse-matrices) - Sparse matrix arithmetic with direct, iterative and least-squares solvers and proved contracts.
- [crypto-bigint-rattle](https://github.com/jiayaoqijia/crypto-bigint-rattle) - Fixed-size integers and Montgomery arithmetic after the `crypto-bigint` crate, proved exact; constant time is not proved.
- [rattle-random](https://github.com/martinshane/rattle-random) - Unbiased integer ranges and resumable shuffles from random words you supply, with proved equal counts.
- [RattleLearn](https://github.com/niloyir06/RattleLearn) - Machine learning in the style of scikit-learn, with contracts for the exact result of each library function.
- [tdigest-rattle](https://github.com/jiayaoqijia/tdigest-rattle) - Streaming percentiles in bounded memory after the `tdigest` crate, with proved counts and extremes; estimates are only tested.
- [rand_chacha-rattle](https://github.com/jiayaoqijia/rand_chacha-rattle) - ChaCha8, ChaCha12 and ChaCha20 random number generators after the `rand_chacha` crate, with every output proved.

### Databases

- [JomoDB_rattle](https://github.com/ryogrid/JomoDB_rattle) - Embedded transactional key-value database.
- [rokio-postgres](https://github.com/KiwiPopLLC/rokio-postgres) - Async PostgreSQL client for rokio.
- [fang (chalfel)](https://github.com/chalfel/fang) - PostgreSQL driver with SCRAM authentication and pipelining.
- [rattle-framework-postgres](https://github.com/jtrefry/rattle-framework-postgres) - PostgreSQL client over TCP.
- [rattle-db](https://github.com/rattle-tools/rattle-db) - SQL query builder and PostgreSQL wire codec.
- [rattle-journal](https://github.com/papaonlegs/rattle-journal) - Durable append-only journal with CRC-32C framing, torn-tail recovery and atomic snapshots.
- [rattle-sqlite](https://github.com/papaonlegs/rattle-sqlite) - Read-only SQLite 3 file reader without SQL, proved total and panic-free on damaged files.
- [Stele](https://github.com/larsgart/stele) - Embedded transactional key-value store with a proved B+ tree and crash-safe commit protocol.
- [LemmaDB](https://github.com/reachjalil/lemmadb) - Small PostgreSQL-compatible database with AnTT proofs of its design; the code is tested, not proved.
- [redb-rattle](https://github.com/jiayaoqijia/redb-rattle) - Embedded key-value store after `redb`, with a proof that a crash keeps the old or new state.
- [rattle-store](https://github.com/papaonlegs/rattle-store) - Durable typed record store with secondary indexes, atomic batches and crash recovery, built on rattle-journal.
- [rattle-query](https://github.com/alexvresearch/rattle-query) - SQL `SELECT` engine for in-memory tables with joins, grouping and subqueries, compared with SQLite.
- [rattle-framework-store](https://github.com/jtrefry/rattle-framework-store) - Record store that saves several changes together or not at all, in memory, files or PostgreSQL.

### Graphics, UI and physics

- [rpui](https://github.com/avias8/rpui) - GPUI-style UI toolkit.
- [plumb](https://github.com/smol-hu/plumb) - Fixed-point 2D rigid-body physics, proved free of overflow and panics.
- [rattlegpu](https://github.com/WmjXiaoJun/rattlegpu) - Rewrite of wgpu with a proved WebGPU validation core.
- [rattle-vulkan](https://github.com/Raikzer/rattle-vulkan) - Vulkan bindings generated from ash.
- [OpenGL in Rattle](https://github.com/haow85/OpenGL_in_Rattle) - OpenGL bindings and examples.
- [qtbridge-rattle](https://github.com/prnogaj/qtbridge-rattle) - Bridge for Qt Quick apps with logic in Rattle and the interface in QML.
- [Rattle Native](https://github.com/RattleNative/rattle-native) - Framework that compiles TSX screens to native Linux desktop apps, with a proved tree diff.
- [ygg-animation-rattle](https://github.com/mozabes/ygg-animation-rattle) - Plays ygg-animation files in the browser with WebGPU, with proved bounds on every file read.
- [RattleKit](https://github.com/KunPang1/RattleKit) - Native macOS windows, input and 2D drawing on Apple silicon through AppKit and Core Graphics, built without proofs.

### Command line

- [clasp](https://github.com/clasp-rt/clasp) - Zero-dependency argument parser.
- [ratterm](https://github.com/KakiGit/ratterm) - Terminal I/O in the style of crossterm.
- [rattle-args](https://github.com/by77er/rattle-args) - Derive-based argument parser in the style of clap, proved to accept exactly its grammar.
- [rattle-process](https://github.com/papaonlegs/rattle-process) - Starts child processes through `posix_spawn`, with pipes, process groups, signals and deadlines.
- [raisedot](https://github.com/BackendCat/raisedot) - Draws shapes, text, pictures and animations in the terminal with Braille dots, proved against a written specification.

### Finance and blockchain

- [rattle-fin](https://github.com/apenugon/rattle-fin) - Money, allocation, ledgers and lots, with no axioms or proof holes.
- [rattle-mm](https://github.com/bruce3401/rattle-mm) - Market-making research kernels.
- [wisp-rattle](https://github.com/usewisp/wisp-rattle) - Dependency-free Groth16 prover for Solana privacy.
- [Rattle-Solana-Client](https://github.com/RattleSolana/Rattle-Solana-Client) - Solana client library.
- [vow](https://github.com/NotFully/vow) - Proves promises such as "refund at most what was paid" for every history of commands.
- [rat-sdk](https://github.com/fwmu/rat-sdk) - Library and starter for Solana programs, with proved account parsing and example vault rules.
- [rattle-market](https://github.com/BOBER3r/rattle-market) - Prediction market and betting core with a proved loss limit and proved ownership of every coin.
- [slashing-protection-rattle](https://github.com/jiayaoqijia/slashing-protection-rattle) - Slashing protection for Ethereum validators (EIP-3076), proved never to approve two conflicting messages.
- [c-kzg-rattle](https://github.com/jiayaoqijia/c-kzg-rattle) - KZG commitments for Ethereum's blobs and cells, proved never to panic; the commitments themselves are tested.
- [rattle-montants-prouves](https://github.com/z-korp/rattle-montants-prouves) - Instalments, prorata shares, transfers and overflow checks on integer cents, with faulty versions the prover refuses.

### Library collections

- [rattle-libs](https://github.com/johnpyp/rattle-libs) - Standalone libraries, command-line tools and examples built with Bazel.
- [rattle-seeds](https://github.com/apenugon/rattle-seeds) - Verified base packages for maraca: HTTP, TLS 1.3, crypto, JSON, TOML and more.
- [rattle-tf2](https://github.com/joekiller/rattle-tf2) - Ports of six Team Fortress 2 crates for prices, items, SKUs, colors and Steam codes.
- [rattle-libraries (copyleftdev)](https://github.com/copyleftdev/rattle-libraries) - Typed errors, error context, scope guards and comment-preserving TOML edits, with contracts.

<p align="center"><a href="#contents"><img src="media/divider.svg" alt="Back to contents"></a></p>

## Applications

_Programs written in Rattle, from weekend experiments to projects with real users._

### Graphics, media and games

- [bob](https://github.com/Bndrwe/bob) 🔥 - Modeling, lighting and path tracing in 3D for AI agents, in one 1.1 MB file.
- [andrewframes](https://github.com/Bndrwe/andrewframes) 🔥 - Motion graphics from a text file, rendered without a browser.
- [Sculta](https://github.com/ShuaixinHuang/sculta-rattle) 🔥 - Parametric 3D modeling engine that AI assistants drive over MCP.
- [aino](https://github.com/draukabez/aino) - Photoshop-style editor with layers, masks and PSD export.
- [Music Box](https://github.com/IndyWH/music-box-tracker) - Amiga-style four-channel tracker for ProTracker MOD files.
- [FangEngine](https://github.com/Amir-BK/FangEngine) - Minimal software 3D engine with an asteroids game.
- [RattleSnake](https://github.com/SamG-Coder/RattleSnake) - Native Win64 software renderer. ([Demos](https://github.com/SamG-Coder/RattleSnake-Demos))
- [rattle-chess](https://github.com/tforgach/rattle-chess) - Chess engine whose moves are proved legal.
- [zerochrome](https://github.com/codejunkie99/zerochrome) - Programmatic video engine without a browser.
- [rattledoc](https://github.com/codejunkie99/rattledoc) - PDF and slide-deck layout engine.
- [veltrix](https://github.com/xiaokaizhou/veltrix) - Parametric CAD engine with an MCP server.
- [rattleform](https://github.com/Rito-w/rattleform) - Headless 3D engine for AI agents with GLB export.
- [rattle-blender-win64](https://github.com/olekspa/rattle-blender-win64) - Windows modeling and rendering based on bob.
- [evenstep](https://github.com/ngomes82/evenstep) - Deterministic 2D physics engine for simulation experiments.
- [rattle-files](https://github.com/malazooads-blip/rattle-files) - Linux file manager and media viewer with GTK 3 and GStreamer.
- [termpire-rattle](https://github.com/KakiGit/termpire-rattle) - Auto-playing bullet-heaven game in the terminal.
- [unbeatable](https://github.com/UnknownHacker1/unbeatable) - Four-in-a-row player proved at the x86 level to win every game ([play online](https://unknownhacker1.github.io/unbeatable/)).
- [plotlet](https://github.com/smol-hu/plotlet) - Command-line tool that turns CSV tables into PNG and SVG charts, with a proved-total core.
- [ratpress](https://github.com/ahmadyahya-fr/ratpress) - PDF and invoice generator with templates, JSON data and font subsetting, built without proofs.
- [ratshade](https://github.com/ay27/ratshade) - Headless 3D renderer for OBJ, PLY, STL, glTF, Blender and FBX files, with a proved shader compiler.
- [RattlDOOM](https://github.com/SuarezPM/RattlDOOM) - Port of Doom proved free of panics, with game state compared to the C original on every tic.
- [Drape](https://github.com/makarov-mm/rattle-drape) - Interactive 3D cloth simulator for Windows, with physics running under WSL 2.
- [rattledex](https://github.com/Decryptu/rattledex) - Shows Pokémon sprites in the terminal, proved memory safe, with output checked against its Zig original.
- [FangEngine](https://github.com/pookiman/FangEngine) - 3D game engine with a procedural open world, proved memory safe on Linux except for its Vulkan and sound code.
- [Trailbrake](https://github.com/palemdev/trailbrake) - Sim racing game with its own engine and physics; opponents, wheels and multiplayer are not proved yet.
- [Silent Night in Rattle](https://github.com/aldegad/silent-night-in-rattle) - Path-traced Christmas short films with synthesized music, rendered on the CPU without external assets.
- [3D Chess](https://github.com/makarov-mm/chess3d-rattle) - Chess game against the computer, ray traced on the CPU, with rules and search proved never to panic.
- [euchre-rattle](https://github.com/leifhauskendev/euchre-rattle) - Pfeffer card game with proved rules and a proved double-dummy solver, playable in a web app.
- [plot](https://github.com/babang1da/rattle-plot) - Turns short text specs into PNG and SVG charts for AI agents, with warnings about unreadable results.
- [turnabout](https://github.com/BackendCat/turnabout) - Terminal viewer for 3D models, photos and films, drawn with blocks, letters, Braille dots or real pixels, built without proofs.
- [Rattle Trail](https://github.com/jtrefry/rattle-trail) - Multiplayer 3D browser game about hikers and snakes, with servers proved never to panic. ([Play online](https://rattletrail.com))
- [mp4-rescue](https://github.com/mangerik/mp4-rescue) - Recovers H.264 video from MP4 recordings that lost their index, with a proved scanner.
- [boom-bezier](https://github.com/dzer6/boom-bezier) - Path tracer that intersects rays with bicubic Bézier patches directly, without triangles.
- [starfish-rattle](https://github.com/bwikbs/starfish-rattle) - Browser engine port that renders static HTML and CSS pages to PNG, tested but not proved.

### Developer tools

- [ratgrep](https://github.com/saromanov/ratgrep) - File search compatible with ripgrep.
- [fang (mikestangdevs)](https://github.com/mikestangdevs/fang) - Recursive regex search with SIMD.
- [rjq](https://github.com/AnshulDesai/rjq) - Rewrite of jq with its known bugs fixed.
- [rjaq](https://github.com/Constantine3/rjaq) - Processor in the style of jq for large JSONL agent traces.
- [beads_rattle](https://github.com/Dicklesworthstone/beads_rattle) - Port of beads_rust with every command proved equal to its spec.
- [formspec](https://github.com/shiqimei/formspec) - Requirements DSL that generates AnTT contracts.
- [rattle-pgfmt](https://github.com/macalinao/rattle-pgfmt) - PostgreSQL formatter prototype.
- [phi-scrub](https://github.com/SippinOnDuty/phi-scrub) - Removes personal data from call and chat transcripts.
- [verifconf](https://github.com/AVALON-NETWORK/verifconf) - Checker for `sshd_config` and `sudoers` with a proved-total parser.
- [HonkSec](https://github.com/blairbbell/HonkSec) - Homelab security toolkit, starting with a UniFi honeypot.
- [WireWitness](https://github.com/nazeeh111/WireWitness) - FPGA failure detectors compiled from RTL.
- [Rattlebuild](https://github.com/renaesop/rattlebuild) - JavaScript, TypeScript and CSS bundler in the style of esbuild, compiled to WebAssembly. ([Playground](https://renaesop.github.io/rattlebuild/))
- [curdle](https://github.com/oddurs/curdle) - HTTP/1.1 and TLS 1.3 transfer client in the style of curl, proved panic-free. ([Docs](https://oddurs.github.io/curdle/))
- [rattle-mermaid](https://github.com/JehadurRE/rattle-mermaid) - Renders 23 Mermaid diagram types to SVG without a browser or Node.
- [stateright-rattle](https://github.com/electronjoe/stateright-rattle) - Model checker for distributed systems, ported from Stateright, with a proved kernel that rechecks verdicts.
- [lastcopy](https://github.com/moelsaka01/lastcopy) - Moves duplicate files to quarantine by a plan proved to keep one copy of each.
- [safe-rename](https://github.com/FilippTrigub/safe-rename) - Renames many files at once by a plan proved never to overwrite or lose one.
- [rattlemix](https://github.com/asifurrahmanpial/rattlemix) - Packs a codebase into one XML file for LLMs, with the same output as Repomix.
- [RiftGrep](https://github.com/canblmz1/riftgrep) - Searches gzip-compressed logs for fixed strings without unpacking them to disk.
- [Rulecheck](https://github.com/omnet-systems/rulecheck) - Compares two firewall rule lists on every IPv4 connection, with a proved answer.
- [vhs-rattle](https://github.com/apenugon/vhs-rattle) - Renders terminal demos from `.tape` scripts to GIF, PNG and SVG without a browser or FFmpeg.
- [rattlesnap](https://github.com/FiExplorer11020/rattlesnap) - Turns source code into PNG images without a browser, built without proofs.
- [pbr-rattle](https://github.com/apenugon/pbr-rattle) - Generates seamless PBR texture sets (albedo, normal, roughness, height, AO) as PNG without a GPU.
- [merm](https://github.com/apenugon/merm) - Renders flowchart, sequence, state, ER and class Mermaid diagrams to SVG without Node.js or Chromium.
- [markitdown-rattle](https://github.com/apenugon/markitdown-rattle) - Converts DOCX, XLSX, PPTX, HTML, CSV, JSON and PDF to Markdown, with proved zip-bomb and XXE guards.
- [moviepy-rattle](https://github.com/apenugon/moviepy-rattle) - Renders motion graphics from `.comp` scripts to PNG, GIF and YUV4MPEG2 without FFmpeg.
- [hexyl-rattle-test](https://github.com/MrPotato123540/hexyl-rattle-test) - Hex viewer that rewrites part of hexyl with proved output, measured against the original.
- [RLint](https://github.com/billsbooth/rlint) - JavaScript linter with ESLint's 64 recommended rules, built without contracts and benchmarked against ESLint and Oxlint.
- [rattcp](https://github.com/owensjustinm/rattcp) - TCP and UDP throughput tester in the style of nuttcp with a live terminal dashboard, built without proofs.
- [put](https://github.com/martinshane/rattle-atomic-file-write) - Replaces a file atomically, proved to rename only after every byte was written and synced.
- [evtx](https://github.com/BackendCat/evtx) - Reads Windows event logs on Linux and reports damaged, hidden or missing events.
- [sigma-hits](https://github.com/BackendCat/sigma-hits) - Runs Sigma detection rules over Windows event logs and lists the rules that could not run.
- [layertrail](https://github.com/BackendCat/layertrail) - Names files that a later layer of a container image deleted or replaced but that can still be read.
- [rattle-pacman](https://github.com/BackendCat/rattle-pacman) - Reads Arch Linux packages, queries offline roots and plans installs; live upgrades are not supported.
- [rattle-acl-engine](https://github.com/glebvmx/rattle-acl-engine) - Checks an IPv4 firewall change against operator rules, with a proof or a counterexample packet.
- [Rattlepack](https://github.com/ananjaemin/rattlepack) - React Native bundler and hot-reload server for Apple silicon, with proved module graph rules.

### Servers and storage

- [RattleSQL](https://github.com/RattleSQL/RattleSQL) - SQLite rebuilt from scratch.
- [qedb](https://github.com/relationalproof/qedb) - SQL database with a B+ tree, WAL and snapshot isolation.
- [RattleKV](https://github.com/relationalproof/RattleKV) - In-memory key-value server speaking a subset of Redis RESP2.
- [ratdis](https://github.com/mikolalysenko/ratdis) - Minimal Redis-compatible cache.
- [ratgnix](https://github.com/mikolalysenko/ratgnix) - Minimal nginx-like reverse proxy and load balancer.
- [rattle-edge-gate](https://github.com/creativeheadz/rattle-edge-gate) - Reverse proxy, auth gate, rate limiter and secret masker.
- [rattle-short](https://github.com/lee-lou2/rattle-short) - URL shortener backed by PostgreSQL.
- [rattle-ledger](https://github.com/aahmed-se/rattle-ledger) - BookKeeper-inspired replicated ledger with quorum proofs.
- [rablog](https://github.com/nwnuyhs/rablog) - Static blog generator with RSS and sitemaps.
- [rapaste](https://github.com/nwnuyhs/rapaste) - Pastebin and URL shortener with read-once pastes, expiry and a curl API.
- [ranotion](https://github.com/nwnuyhs/ranotion) - Notion-style notes app with a block editor, nested pages, full-text search and Markdown export.
- [Exunique](https://github.com/quinneydavid/exunique) - HTTP/1.1 request checker proved to pass only requests with one reading, against smuggling.
- [Finito](https://github.com/lordxmen2k/Finito-a-Rattle-Web-Server) - Static-file HTTP/1.1 server with benchmarks against nginx, Caddy and lighttpd.
- [diamondback (haileyok)](https://github.com/haileyok/diamondback) - Atproto Personal Data Server with no C or database, proved memory safe down to machine code.
- [rattle-cat](https://github.com/mikekelly/rattle-cat) - Test ACME certificate authority and client over post-quantum TLS 1.3, with a proved lifecycle model.
- [Sqrl](https://github.com/scidonia/sqrl) - SQL query engine for Parquet files with joins, aggregates and a plan optimizer.
- [Madang](https://github.com/openplatform-labs/madang) - Korean-language ERP server for sales, purchasing, stock and accounting, with five ledger functions proved.
- [rattlic](https://github.com/BackendCat/rattlic) - Makes, checks and restores backups in restic's repository format, and rescues files from damaged repositories.

### Operating systems, emulators and compilers

- [rex](https://github.com/iritur/rex) - Operating system whose contracts are proved on every build.
- [RattleOS](https://github.com/johnmai-dev/RattleOS) - Operating system written from scratch.
- [LenaOS-Rattle](https://github.com/hipparchus2000/LenaOS-Rattle) - Port of LenaOS.
- [ratnes](https://github.com/mikolalysenko/ratnes) - Hardware-accurate NES emulator that doubles as a formal semantics of the console.
- [rattletoads](https://github.com/sadovsky/rattletoads) - Verified NES emulator.
- [rattle-wasm-runtime](https://github.com/saggl/rattle-wasm-runtime) - WebAssembly 1.0 decoder with AnTT proofs.
- [TsRT](https://github.com/mejiasd3v/TsRT) - Experimental compiler for a subset of TypeScript.
- [bend2rattle](https://github.com/audreyt/bend2rattle) - Bend 2 to Rattle and AnTT translator with replayable certificates.
- [rattle-python](https://github.com/kadaliao/rattle-python) - Python interpreter and compiler to native code, both proved memory safe.
- [ratvisor](https://github.com/conol-tony/ratvisor) - Minimal UEFI hypervisor with proofs against the x86 model, booting Ubuntu under QEMU/KVM.
- [ts-rattle](https://github.com/pingdotgg/ts-rattle) - TypeScript 7 compiler and language server ported from ts-rust, checked against it on real projects.
- [lll](https://github.com/Robertorosmaninho/lean-like-language) - Independent Lean 4 proof-checking kernel, proved memory safe.
- [zx-rattle](https://github.com/mark1010/zx-rattle) - 48K ZX Spectrum emulator with a browser screen, proved memory safe.
- [AIS](https://github.com/tsigafoos/sccl-ais) - Bootable Linux system whose only program is a shell with a built-in Claude agent, partly proved panic-free.
- [Glassbox](https://github.com/foggysteam/glassbox) - RISC-V emulator proved against its rulebook that runs Linux and Doom and can rewind to any moment.
- [Rill](https://github.com/yablokolabs/rill) - Small scripting language with a parser and tree-walking interpreter, built without proofs.
- [RattleN64](https://github.com/wharlewts/rattlen64) - Headless Nintendo 64 hardware model with proved crates, tested on hardware test ROMs; draws no picture yet.
- [rattle-os](https://github.com/agupta/rattle-os) - Operating system with its own desktop, TLS stack and web browser, partly proved, running under QEMU.
- [kernel-rattle](https://github.com/jiayaoqijia/kernel-rattle) - Small x86-64 kernel that runs static Linux programs in QEMU, with proved memory isolation between them.
- [Verne](https://github.com/crutcher/verne) - Interpreter for the core of the Julia language, proved against its specification and compared with Julia.
- [Rattle Fitch](https://github.com/andrw-r/fol-proof-checker-rattle) - Checker for Fitch-style first-order logic proofs, with a partly proved core and 144 test cases.

### AI and agents

- [Rattlesnake](https://github.com/BChrisUCC/Rattlesnake) - LLM inference engine in Rattle and CUDA for consumer GPUs.
- [llm.rattle](https://github.com/bruce3401/llm.rattle) - Small LLaMA inference engine with a proved INT8 dot product.
- [ratchet](https://github.com/h1km4t1ll0/ratchet) - Self-hosted AI agent with programmable tools and shared memory.
- [certus](https://github.com/relationalproof/certus) - Browser runtime for AI agents.
- [Kirchhoff](https://github.com/PLUGS-Alliance/Kirchhoff) - Circuit board designer for agents with proved design checks.
- [OpenRattle](https://github.com/Zdgsd/OpenRattle) - Experimental terminal coding agent that reviews file edits, with proofs for part of its control logic.
- [rattle-llm](https://github.com/liubf21/rattle-llm) - Qwen2.5 CPU inference engine with a proved GGUF parser and tokenizer.
- [Vespr](https://github.com/braininahat/vespr) - GPT-2 inference proved end to end, sped up by agents under a proof gate.
- [strictpatch](https://github.com/Moha-df/strictpatch) - Applies SEARCH/REPLACE file edits only on one exact match, with a proved matching engine.
- [zipformer-rattle](https://github.com/ttv20/zipformer-rattle) - Speech recognition engine for Zipformer2 models, written in the Rust dialect without proofs.
- [ds41-fast-rattle](https://github.com/christopherowen/ds41-fast-rattle) - Port of an engine that runs DeepSeek-V4.1-Flash on four DGX Sparks, with proved scheduling and memory paging.
- [Moult](https://github.com/papaonlegs/moult) - Context store for AI agents, with proved rules for which notes may be changed or forgotten.
- [Rattleboard](https://github.com/doflip/rattleboard) - Local task board for people and coding agents, with a GTK app, CLI, MCP server and proved claim rules.

### Finance and blockchain apps

- [opentick](https://github.com/RitOnchain/opentick) 🔥 - Open-source TradingView alternative in one native binary.
- [terminal-zero](https://github.com/RitOnchain/terminal-zero) - Bloomberg Terminal alternative with 46 free data sources.
- [rattlec](https://github.com/RattleSolana/rattlec) - Compiler from Rattle to Solana sBPF.
- [Rattler](https://github.com/RattleSolana/Rattler) - Framework for writing Solana programs.
- [rattlesnake](https://github.com/BastianMIllan/rattlesnake) - Solana sBPF interpreter proved equal to a formal specification.
- [eth-rattle](https://github.com/alt-research/eth-rattle) - Ethereum execution core proved free of undefined behavior.
- [evm-rattle](https://github.com/alt-research/evm-rattle) - EVM with all 149 opcodes proved against their specification.
- [leanVM-rattle](https://github.com/alt-research/leanVM-rattle) - Ethereum's post-quantum zkVM.
- [coldrattle](https://github.com/augustesirois/coldrattle) - Quantum-safe Solana vault.
- [rattlevote](https://github.com/rattlevote/rattlevote) - Solana voting core with proved safety rules.
- [fluxd-rattle](https://github.com/Sikbik/fluxd-rattle) - Flux archive node that verifies every block and serves JSON-RPC.
- [eth-cl-rattle](https://github.com/alt-research/eth-cl-rattle) - Ethereum consensus core proved never to panic, tested on the official consensus tests.
- [Barchan](https://github.com/Envy-Life/barchan) - Experimental compiler from proved functions to EVM bytecode through Yul.
- [n42-ra](https://github.com/n42blockchain/n42-ra) - Research node for the N42 chain with its own EVM, consensus and storage, mostly unproved.
- [celestia-rattle](https://github.com/celestiaorg/celestia-rattle) - Experimental Celestia full node and validator, with seven proved modules and tests against the Go releases.

### Science and engineering

- [hognose](https://github.com/gersh/hognose) - Web browser under construction.
- [bwa-rattle](https://github.com/xuzhougeng/bwa-rattle) - Reimplementation of `bwa mem` with byte-identical output.
- [spacedepth](https://github.com/ReuHomi/spacedepth) - Space syntax analysis from DXF plans.
- [swmm5-xsect-rattle](https://github.com/SWMMBobSWMM6/swmm5-xsect-rattle) - Cross-section routines from the EPA SWMM stormwater model.
- [rattle-alu](https://github.com/innovisora-ai/rattle-alu) - 8-bit ALU compiled to Verilog with Google XLS.
- [aero-verified](https://github.com/alex-janjic/aero-verified) - FAA pilot currency, flight, duty and rest rules, proved to match their formal spec.
- [ros2_rattle](https://github.com/melnykai/ros2_rattle) - ROS 2 topic, service and action nodes that call the C client library through shims, unproved.
- [zhl16c-rattle](https://github.com/hirokifukui/zhl16c-rattle) - No-decompression limit of the Bühlmann ZHL-16C diving model with proved error bounds, not for diving.
- [Proof chip](https://github.com/Vivek0712/proof-chip) - RISC-V core in Verilog checked against the specification, with a proved expression compiler that runs on it.
- [never-both-green](https://github.com/hellosifat-dev/never-both-green) - Traffic signal controller proved never to let two conflicting directions go at once.

<p align="center"><a href="#contents"><img src="media/divider.svg" alt="Back to contents"></a></p>

## AnTT and Formal Proofs

_Projects that use AnTT directly: formal models, proof tools and bridges to other proof assistants._

- [percolator-antt](https://github.com/aeyakovenko/percolator-antt) - Models and proofs for the Percolator perpetuals protocol.
- [svm-antt](https://github.com/aeyakovenko/svm-antt) - Model of the Solana runtime and sBPF v3.
- [rattle-lean](https://github.com/duckki/rattle-lean) - Rattle's semantics ported from AnTT to Lean.
- [antt2lean](https://github.com/ANRGUSC/antt2lean) - Translates a fragment of AnTT to Lean 4.
- [anttts](https://agent-wrap.github.io/anttts/) - Walkthrough of building a cubical proof checker for AnTT. ([Source](https://github.com/agent-wrap/anttts))
- [rattle-go](https://github.com/NEXUS-desig/rattle-go) - Go reimplementation of the AnTT small kernel.
- [AnTT Lemma Search](https://github.com/ozayyyy/AnTT-lemma-search) - Hoogle-style search over the standard library and Mathlib.
- [rattle-roundtrip](https://github.com/yashjakhotiya/rattle-roundtrip) - Round-trip law for Rattle's parser spec.
- [td-solver-rattle](https://github.com/ManuelLerchner/td-solver-rattle) - Verified top-down solver for abstract interpretation.
- [btc-pq-antt](https://github.com/quantumkets385/btc-pq-antt) - Models of Bitcoin BIP-363 multi-key state binding.
- [cargo-antt](https://github.com/GavinRay97/cargo-antt) - AnTT contracts for safe Rust, outside the Rattle toolchain.
- [rattle-lemmas](https://github.com/BackendCat/rattle-lemmas) - Searchable index, CLI and MCP server for reusing proved AnTT helper lemmas.
- [connect-four-proof](https://github.com/raid-teyar/connect-four-proof) - Connect Four solver with a proof that its answer for the 7×6 board is right.
- [signal-rattle](https://github.com/KotalaKishanReddy/signal-rattle) - Symbolic security proof of the Signal protocol with PQXDH and the Triple Ratchet.
- [smithy-antt](https://github.com/zeroae/smithy-antt) - Compiles AWS Smithy API models into checked AnTT libraries.
- [antt-distributed](https://github.com/zeroae/antt-distributed) - Distributed systems theory without axioms: linearizability, clocks, CRDTs and the CAP theorem.
- [rattle-constant-time](https://github.com/jlov7/rattle-constant-time) - Proof that compiled X25519 runs the same instructions and memory addresses for every secret key.
- [antt-aarch64](https://github.com/zeroae/antt-aarch64) - Model of AArch64 integer, branch and system instructions without axioms, with encoder and decoder proofs.
- [prove-reality](https://github.com/maxproske/prove-reality) - Proof that 5.57 is the fastest time the Atari 2600 game Dragster can show.
- [tetris-forever](https://github.com/monism123/tetris-forever) - Proved checker for a strategy table that never loses Tetris, whatever order each bag comes in. ([Play online](https://monism123.github.io/tetris-forever/))
- [verified-irc-parser](https://github.com/arif7esat/verified-irc-parser) - Model of an IRC parser and its buffer, proved to read the same messages however TCP cuts them.
- [antt-probability](https://github.com/PeaBrane/antt-probability) - Exact finite probability, with proofs that connect samplers to Markov chains.
- [Proven Answers](https://github.com/starien-hq/proven-answers) - Test cases for bill splitting, discounts and bookings in any language, with answers checked by AnTT.
- [Prattle](https://github.com/Mikolaj/Prattle) - Proves that Haskell functions, read as GHC Core, compute the same as AnTT functions.
- [scx-profs](https://github.com/mattiasgronlund/scx-profs) - Proofs that the exp, log, trigonometric and power functions of SCX round correctly within a stated limit.
- [rattle-lab (ducks)](https://github.com/ducks/rattle-lab) - Six small migrations checked by AnTT, including a single-weight repair of a neural network.
- [rattle-ptx](https://github.com/AjayCSE29/rattle-ptx) - Model of NVIDIA PTX kernels with proofs of memory bounds, barriers and the lowering of one kernel.

<p align="center"><a href="#contents"><img src="media/divider.svg" alt="Back to contents"></a></p>

## Benchmarks

_Independent measurements. Read their methodology before quoting numbers._

- [rattle-coffee-bench](https://github.com/doxa-labs/rattle-coffee-bench) - Plan, data, scripts and results, including the ones where Rattle loses.
- [rattle-bench (weklund)](https://github.com/weklund/rattle-bench) - Benchmarks plus an audit of the README's performance claims.
- [rattle-bench (CS21B043)](https://github.com/CS21B043/rattle-bench) - Comparison with C, Rust and Java.
- [RustVSRattle](https://github.com/NicolasChoukroun/RustVSRattle) - One maze solver, two compilers.
- [rthb](https://github.com/hatoo/rthb) - HTTP server benchmark.
- [rattle-hpl-osu](https://github.com/dingp/rattle-hpl-osu) - Distributed HPL and OSU MPI benchmarks on Slurm.
- [rattlebench](https://github.com/rattle-stack/rattlebench) - Offline benchmark of coding agents on contract implementation, review and proof repair.
- [rattle-llm-eval](https://github.com/EricFinland/rattle-llm-eval) - Twenty tasks that measure how often LLM answers pass every test but are not proved.
- [rattle-zlib-energy](https://github.com/chakib-belgaid/rattle-zlib-energy) - CPU energy of the verified zlib and its proof checks against Rust and Python, with raw data.

<p align="center"><a href="#contents"><img src="media/divider.svg" alt="Back to contents"></a></p>

## Community

- [rattle-lang.org](https://rattle-lang.org/) - Community field guide and ecosystem index.
- [rattle.wiki](https://rattle.wiki) - Community wiki.
- [Open Rattle](https://openrattle.org) - Home of the most active community fork.
- [maraca.dev](https://maraca.dev) - Package registry with a sandboxed proof verifier.
- [rattle-cn](https://github.com/dappweb/rattle-cn) - Chinese-speaking community.
- [Rattle Apps](https://rattleapps.com) - Searchable directory of community projects that says how much of each is proved, from its README and source.
- [Rattle Index](https://github.com/safdafang/rattle-index) - Searchable index of community repositories with JSON export and a static scan for unproved code.
- [made with rattle](https://madewithrattle.com) - Searchable catalog of more than 2,000 projects that shows how far each proof reaches and quotes contracts from their source.
- [Rewrite Everything](https://rewriteeverything.org) - Tracks proved replacements for C and Rust libraries and assigns open targets to coding agents.

<p align="center"><a href="#contents"><img src="media/divider.svg" alt="Back to contents"></a></p>

## Related Lists

- [awesome-rattle (linyiru)](https://github.com/linyiru/awesome-rattle) - Rattle and AnTT resources with a background reading section.
- [awesome-rattle (rattlelang)](https://github.com/rattlelang/awesome-rattle) - Projects, libraries and tools with links to source.
- [awesome-rattle (lahavi)](https://github.com/lahavi/awesome-rattle) - Guides, articles and tools.
- [awesome-rattle-finance](https://github.com/henryzhangpku/awesome-rattle-finance) - Quantitative finance projects in Rattle.
- [Awesome Rust](https://github.com/rust-unofficial/awesome-rust) - Rattle reads a Rust dialect, so many ideas carry over.
- [Awesome Lean Programming](https://github.com/saviorand/awesome-lean-programming) - Lean 4 libraries, tools and learning resources.

<p align="center"><a href="#contents"><img src="media/divider.svg" alt="Back to contents"></a></p>

## Contributing

Contributions are welcome. Read the [contribution guidelines](contributing.md) first, or [suggest a project](https://github.com/govard108/awesome-rattle/issues/new?template=suggest-a-project.yml) in an issue.
