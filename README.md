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

---

## Research

Formalizing deterministic replay, provenance sovereignty, and observer-relative state over immutable causal history:
* **AIΩN Foundations Series** (Papers I–VII)
* **Observer Geometry Series** (Papers I–III)

Published on Zenodo · [flyingrobots.dev](https://flyingrobots.dev)

---

*State is a cache. History is the truth. Tabs, not spaces.*
