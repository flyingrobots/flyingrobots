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

[think](https://github.com/flyingrobots/think) / [reader](https://github.com/flyingrobots/reader) / [school](https://github.com/flyingrobots/school) / [lumen](https://github.com/flyingrobots/lumen) / [jim-warpspace](https://github.com/flyingrobots/jim) / [AI-TTS](https://github.com/flyingrobots/AI-TTS) / [db8](https://github.com/flyingrobots/db8) / [colorful-language](https://github.com/flyingrobots/colorful-language) / [xyph](https://github.com/flyingrobots/xyph) / [taskalisk](https://github.com/flyingrobots/taskalisk) / [agent-hub](https://github.com/flyingrobots/agent-hub) / [warp-ttd](https://github.com/flyingrobots/warp-ttd) / [code-quality](https://github.com/flyingrobots/code-quality) / [bijou](https://github.com/flyingrobots/bijou) / [bijou-job-monitor](https://github.com/flyingrobots/bijou-job-monitor) / [git-stargate](https://github.com/flyingrobots/git-stargate) / [mktxt](https://github.com/flyingrobots/mktxt) / [yalikedags](https://github.com/flyingrobots/yalikedags) / [warp-drive](https://github.com/flyingrobots/warp-drive) / [totally-legal-bro](https://github.com/flyingrobots/totally-legal-bro) / [wesley](https://github.com/flyingrobots/wesley) / [issue-dag](https://github.com/flyingrobots/issue-dag) / [footprint](https://github.com/flyingrobots/footprint) / [theme-book](https://github.com/flyingrobots/theme-book) / [ninelives](https://github.com/flyingrobots/ninelives) / [bunny](https://github.com/flyingrobots/bunny) / [geordi](https://github.com/flyingrobots/geordi) / [keep](https://github.com/flyingrobots/keep) / [continuum](https://github.com/flyingrobots/continuum) / [claude-marcus-aurelius](https://github.com/flyingrobots/claude-marcus-aurelius) / [claude-changeling-agent](https://github.com/flyingrobots/claude-changeling-agent) / [enthropic](https://github.com/flyingrobots/enthropic) / [github-ultimate-starter-pack](https://github.com/flyingrobots/github-ultimate-starter-pack) / [draft-punks](https://github.com/flyingrobots/draft-punks) / [baker-street](https://github.com/flyingrobots/baker-street) / [html-to-cloth](https://github.com/flyingrobots/html-to-cloth) / [the-opposite-type](https://github.com/flyingrobots/the-opposite-type) / [praxis](https://github.com/flyingrobots/praxis) / [open-charter](https://github.com/flyingrobots/open-charter) / [aion-computer-book](https://github.com/flyingrobots/aion-computer-book) / [shiplog](https://github.com/git-stunts/shiplog) / [alfred](https://github.com/git-stunts/alfred) / [git-cas](https://github.com/git-stunts/git-cas) / [plumbing](https://github.com/git-stunts/plumbing) / [locks](https://github.com/git-stunts/locks) / [git-warp](https://github.com/git-stunts/git-warp) / [ambyte](https://github.com/ambyte-lang/ambyte)

## Research

Formalizing deterministic replay, provenance sovereignty, and observer-relative state over immutable causal history:
* **AIΩN Foundations Series** (Papers I–VII)
* **Observer Geometry Series** (Papers I–III)

Published on Zenodo · [flyingrobots.dev](https://flyingrobots.dev)

---

*State is a cache. History is the truth. Tabs, not spaces.*
