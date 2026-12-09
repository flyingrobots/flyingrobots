# History over state.

Most software is built on mutable state, chiefly concerned with what is true now. But state is not the fundamental primitive of computation. Change is.

History preserves what happened; witnessed intent and causal relationships help explain why. State is a projection of that history. With an executable model, we can replay what happened, examine what made a transition possible, and explore what could have happened instead.

FlyingRobots is where I explore the foundations of computation through independent research and open-source engineering. These projects are what happens when you treat the transition between states as the real thing.

I build languages, runtimes, protocols, and tools that embody my philosophy of computing:

- History is fundamental, and state is derived from that history.
- Computation is explicitly authorized and bounded. Execution is deterministic within that ambit.
- Transitions are witnessed and leave verifiable evidence.

These principles are foundational to a future in which humans and AI can build, explore, and collaborate without surrendering agency, sovereignty, or trust.

---

## What I'm Building

| Layer | Project | What it does |
| :--- | :--- | :--- |
| **Language & Contracts** | **Ambyte** | Bounded, deterministic language with static authority, footprint, and budget verification. |
| | **Wesley** | GraphQL SDL semantic contract compiler generating TypeScript, Rust, SQL, and runtime manifests from one source of truth. |
| **Runtimes & Protocols** | **Echo** | Deterministic Rust WARP graph-rewrite runtime with 0-ULP determinism and holographic replay. |
| | **Continuum** | Shared protocol and contract layer for distributed causal computation across heterogeneous runtimes. |
| | **Parley-vous** | Agent-first JSONL CLI protocol for durable execution receipts, invocation fingerprints, and bounded reader queries. |
| **Git-Native & Dev Tools** | **git-warp** | Causal graph database and provenance tooling living directly in Git plumbing (`@git-stunts`). |
| | **Graft** | Tree-sitter AST context governor and structural memory for coding agents. |
| | **Taskalisk** | Deterministic compiler turning GitHub issue frontmatter into a transitively reduced dependency DAG with Parley receipts. |
| | **Bijou** / **Geordi** | Zero-allocation TypeScript TUI toolkit and deterministic GPU scene IR. |

---

## Research

Formalizing deterministic replay, provenance sovereignty, and observer-relative state over immutable causal history:
* **AIΩN Foundations Series** (Papers I–VII)
* **Observer Geometry Series** (Papers I–III)

Published on Zenodo · [flyingrobots.dev](https://flyingrobots.dev)

---

*State is a cache. History is the truth. Tabs, not spaces.*
