# History over state.

Most software is built on mutable state, chiefly concerned with what is true now. But state isn't the fundamental primitive of computation. The transition between states is.

Treat transitions as the fundamental primitive, and state becomes a projection of what happened. Record more than the diff: who caused it, under what authority, and why. Make the computational model executable and deterministic. Now you can replay what happened, inspect what made each step possible, and explore what could have happened instead.

FlyingRobots is where I explore these foundations through independent research and open-source engineering. My work is grounded in three principles:

- Transitions are fundamental. History is their immutable record, and state is a projection of that history.
- Computation is explicitly authorized and bounded, and execution is deterministic within its ambit.
- Every transition is witnessed and leaves machine-verifiable evidence.

Computation should be honest and accountable. This matters more than ever as AI takes on real work. When actions are explicitly authorized, bounded, and witnessed through reproducible execution, their consequences can be independently verified.

Humans and AI can then collaborate without either taking the other on faith, and without surrendering sovereignty or agency.

---

## What I'm Building

| Layer | Project | What it does |
| :--- | :--- | :--- |
| **Language & Contracts** | [**Ambyte**](https://github.com/ambyte-lang/ambyte) | Bounded, deterministic language with static authority, footprint, and budget verification. |
| | [**Wesley**](https://github.com/flyingrobots/wesley) | GraphQL SDL semantic contract compiler generating TypeScript, Rust, SQL, and runtime manifests from one source of truth. |
| **Runtimes & Protocols** | [**Echo**](https://github.com/flyingrobots/echo) | Deterministic Rust WARP graph-rewrite runtime with 0-ULP determinism and holographic replay. |
| | [**Continuum**](https://github.com/flyingrobots/continuum) | Shared protocol and contract layer for distributed causal computation across heterogeneous runtimes. |
| | [**Parley-vous**](https://github.com/flyingrobots/parley-vous) | Agent-first JSONL CLI protocol for durable execution receipts, invocation fingerprints, and bounded reader queries. |
| **Git-Native & Dev Tools** | [**git-warp**](https://github.com/git-stunts/git-warp) | Causal graph database and provenance tooling living directly in Git plumbing (`@git-stunts`). |
| | [**Graft**](https://github.com/flyingrobots/graft) | Tree-sitter AST context governor and structural memory for coding agents. |
| | [**Taskalisk**](https://github.com/flyingrobots/taskalisk) | Deterministic compiler turning GitHub issue frontmatter into a transitively reduced dependency DAG with Parley receipts. |
| | [**Bijou**](https://github.com/flyingrobots/bijou) / [**Geordi**](https://github.com/flyingrobots/geordi) | Zero-allocation TypeScript TUI toolkit and deterministic GPU scene IR. |

## Research

Formalizing deterministic replay, provenance sovereignty, and observer-relative state over immutable causal history:
* **AIΩN Foundations Series** (Papers I–VII)
* **Observer Geometry Series** (Papers I–III)

Published on Zenodo · [flyingrobots.dev](https://flyingrobots.dev)

---

<details>
  <summary>Repository Index</summary>

<details>
  <summary>flyingrobots</summary>

[AI-TTS](https://github.com/flyingrobots/AI-TTS) / [aion](https://github.com/flyingrobots/aion) / [aion-computer-book](https://github.com/flyingrobots/aion-computer-book) / [aion-paper-01-warp](https://github.com/flyingrobots/aion-paper-01-warp) / [aion-paper-02-worldlines](https://github.com/flyingrobots/aion-paper-02-worldlines) / [aion-paper-03-holography](https://github.com/flyingrobots/aion-paper-03-holography) / [aion-paper-04-observer-geometry](https://github.com/flyingrobots/aion-paper-04-observer-geometry) / [aion-paper-05-dynamics](https://github.com/flyingrobots/aion-paper-05-dynamics) / [aion-paper-06](https://github.com/flyingrobots/aion-paper-06) / [aion-paper-07](https://github.com/flyingrobots/aion-paper-07) / [baker-street](https://github.com/flyingrobots/baker-street) / [**bijou**](https://github.com/flyingrobots/bijou) / [**bijou-job-monitor**](https://github.com/flyingrobots/bijou-job-monitor) / [blacklight](https://github.com/flyingrobots/blacklight) / [bunny](https://github.com/flyingrobots/bunny) / [ccpm](https://github.com/flyingrobots/ccpm) / [claude-auto-tee](https://github.com/flyingrobots/claude-auto-tee) / [claude-changeling-agent](https://github.com/flyingrobots/claude-changeling-agent) / [claude-marcus-aurelius](https://github.com/flyingrobots/claude-marcus-aurelius) / [claude-repo-expert](https://github.com/flyingrobots/claude-repo-expert) / [claudio](https://github.com/flyingrobots/claudio) / [colorful-language](https://github.com/flyingrobots/colorful-language) / [continuum](https://github.com/flyingrobots/continuum) / [~~DATA~~](https://github.com/flyingrobots/DATA) / [db8](https://github.com/flyingrobots/db8) / [***DESIGN-BOOK***](https://github.com/flyingrobots/design-book) / [**devcontainers**](https://github.com/flyingrobots/devcontainers) / [dotfiles](https://github.com/flyingrobots/dotfiles) / [draft-punks](https://github.com/flyingrobots/draft-punks) / [**echo**](https://github.com/flyingrobots/echo) / [~~echo-geom~~](https://github.com/flyingrobots/echo-geom) / [~~echo-scalar~~](https://github.com/flyingrobots/echo-scalar) / [~~echo-vector~~](https://github.com/flyingrobots/echo-vector) / [enthropic](https://github.com/flyingrobots/enthropic) / [flyingrobots](https://github.com/flyingrobots/flyingrobots) / [***FOOTPRINT***](https://github.com/flyingrobots/footprint) / [gatos](https://github.com/flyingrobots/gatos) / [geordi](https://github.com/flyingrobots/geordi) / [git-holaudit](https://github.com/flyingrobots/git-holaudit) / [git-kv](https://github.com/flyingrobots/git-kv) / [git-mind](https://github.com/flyingrobots/git-mind) / [git-stargate](https://github.com/flyingrobots/git-stargate) / [git-together](https://github.com/flyingrobots/git-together) / [github-ultimate-starter-pack](https://github.com/flyingrobots/github-ultimate-starter-pack) / [go-redis-work-queue](https://github.com/flyingrobots/go-redis-work-queue) / [gpg-fortress](https://github.com/flyingrobots/gpg-fortress) / [**graft**](https://github.com/flyingrobots/graft) / [gumbar](https://github.com/flyingrobots/gumbar) / [hello-echo](https://github.com/flyingrobots/hello-echo) / [**html-to-cloth**](https://github.com/flyingrobots/html-to-cloth) / [hubless](https://github.com/flyingrobots/hubless) / [image-dump](https://github.com/flyingrobots/image-dump) / [image-lite](https://github.com/flyingrobots/image-lite) / [***ISSUE-DAG***](https://github.com/flyingrobots/issue-dag) / [**jim-editor**](https://github.com/flyingrobots/jim-editor) / [**jim-warpspace**](https://github.com/flyingrobots/jim-warpspace) / [jsdoctor](https://github.com/flyingrobots/jsdoctor) / [keep](https://github.com/flyingrobots/keep) / [**ledger-kernel**](https://github.com/flyingrobots/ledger-kernel) / [**libgitledger**](https://github.com/flyingrobots/libgitledger) / [llmrmgcore](https://github.com/flyingrobots/llmrmgcore) / [***LUMEN***](https://github.com/flyingrobots/lumen) / [markdown-transclusion](https://github.com/flyingrobots/markdown-transclusion) / [method](https://github.com/flyingrobots/method) / [mktxt](https://github.com/flyingrobots/mktxt) / [ninelives](https://github.com/flyingrobots/ninelives) / [og-1](https://github.com/flyingrobots/og-1) / [og-2](https://github.com/flyingrobots/og-2) / [og-3](https://github.com/flyingrobots/og-3) / [open-charter](https://github.com/flyingrobots/open-charter) / [***PARLEY-VOUS***](https://github.com/flyingrobots/parley-vous) / [praxis](https://github.com/flyingrobots/praxis) / [quartz](https://github.com/flyingrobots/quartz) / [**reader**](https://github.com/flyingrobots/reader) / [***REGULATE***](https://github.com/flyingrobots/regulate) / [~~rmg-ident~~](https://github.com/flyingrobots/rmg-ident) / [rust-target-gc](https://github.com/flyingrobots/rust-target-gc) / [***SCHOOL***](https://github.com/flyingrobots/school) / [shiplog-testing-sandbox](https://github.com/flyingrobots/shiplog-testing-sandbox) / [tadpole](https://github.com/flyingrobots/tadpole) / [**taskalisk**](https://github.com/flyingrobots/taskalisk) / [***TASKALISK-MOVE-REHEARSAL***](https://github.com/flyingrobots/taskalisk-move-rehearsal) / [***TASKALISK-MOVE-REHEARSAL-PEER***](https://github.com/flyingrobots/taskalisk-move-rehearsal-peer) / [TASKS](https://github.com/flyingrobots/TASKS) / [TASKS-bash](https://github.com/flyingrobots/TASKS-bash) / [the-opposite-type](https://github.com/flyingrobots/the-opposite-type) / [***THEME-BOOK***](https://github.com/flyingrobots/theme-book) / [think](https://github.com/flyingrobots/think) / [totally-legal-bro](https://github.com/flyingrobots/totally-legal-bro) / [visor](https://github.com/flyingrobots/visor) / [warp-drive](https://github.com/flyingrobots/warp-drive) / [warp-ttd](https://github.com/flyingrobots/warp-ttd) / [~~waveops~~](https://github.com/flyingrobots/waveops) / [**wesley**](https://github.com/flyingrobots/wesley) / [***WESLEY-BRAINFUCK***](https://github.com/flyingrobots/wesley-brainfuck) / [***WESLEY-CLI***](https://github.com/flyingrobots/wesley-cli) / [***WESLEY-JSON-SCHEMA***](https://github.com/flyingrobots/wesley-json-schema) / [***WESLEY-PARLEY-VOUS***](https://github.com/flyingrobots/wesley-parley-vous) / [wesley-postgres](https://github.com/flyingrobots/wesley-postgres) / [***WESLEY-PYTHON***](https://github.com/flyingrobots/wesley-python) / [***WESLEY-RUST***](https://github.com/flyingrobots/wesley-rust) / [***WESLEY-TYPESCRIPT***](https://github.com/flyingrobots/wesley-typescript) / [***WESLEY-ZOD***](https://github.com/flyingrobots/wesley-zod) / [wide-md](https://github.com/flyingrobots/wide-md) / [xyph](https://github.com/flyingrobots/xyph) / [yalikedags](https://github.com/flyingrobots/yalikedags) / [zdog](https://github.com/flyingrobots/zdog)

</details>

<details>
  <summary>git-stunts</summary>

[alfred](https://github.com/git-stunts/alfred) / [docker-guard](https://github.com/git-stunts/docker-guard) / [**git-cas**](https://github.com/git-stunts/git-cas) / [git-cms](https://github.com/git-stunts/git-cms) / [**git-warp**](https://github.com/git-stunts/git-warp) / [git-warp-tui](https://github.com/git-stunts/git-warp-tui) / [**locks**](https://github.com/git-stunts/locks) / [plumbing](https://github.com/git-stunts/plumbing) / [shiplog](https://github.com/git-stunts/shiplog) / [trailer-codec](https://github.com/git-stunts/trailer-codec) / [vault](https://github.com/git-stunts/vault)

</details>

<details>
  <summary>ambyte-lang</summary>

[**ambyte**](https://github.com/ambyte-lang/ambyte)

</details>

Legend: _**NEW**_ / **recently updated** / ~~retired~~

</details>

*State is a cache. History is the truth. Tabs, not spaces.*
