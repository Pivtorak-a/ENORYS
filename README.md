<div align="center">

<img src="docs/assets/enorys-banner.png" alt="ENORYS — modular cognitive engine for autonomous AI agents and game NPCs" width="100%">

**A modular cognitive engine for autonomous AI agents and game NPCs.**

[![Version 0.1.0](https://img.shields.io/badge/version-0.1.0-0891b2)](VERSION.toml)
[![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-0891b2.svg)](LICENSE)
[![.NET 10](https://img.shields.io/badge/.NET-10-512BD4.svg)](https://dotnet.microsoft.com/)
[![Core CI](https://github.com/Pivtorak-a/ENORYS/actions/workflows/core.yml/badge.svg)](https://github.com/Pivtorak-a/ENORYS/actions/workflows/core.yml)
[![Tests](https://github.com/Pivtorak-a/ENORYS/actions/workflows/tests.yml/badge.svg)](https://github.com/Pivtorak-a/ENORYS/actions/workflows/tests.yml)
[![Status: Research prototype](https://img.shields.io/badge/status-research%20prototype-d97706.svg)](#project-status)

[Quick start](#quick-start) · [Architecture](#architecture) · [Research](#research--benchmarks) · [Documentation](#documentation) · [Contribute](#contributing)


[Versioning policy](VERSIONING.md) · [Changelog](CHANGELOG.md) · [Roadmap](ROADMAP.md) · [Demo](docs/DEMO.md)

</div>

---

## Why ENORYS?

> **An agent should act on what it has observed and come to believe—not on information it could not possibly know.**

ENORYS is a headless, experimental C# / .NET 10 cognitive engine. It gives autonomous characters and agents their own memory, beliefs, goals and decision processes, while keeping the simulation host authoritative over the world.

Instead of scripting every possible reaction or making a language-model call for every decision, ENORYS explores a reusable, inspectable cognitive layer that can operate without an LLM.

| For games and simulations | For AI research |
| --- | --- |
| NPCs with individual memories and motivations | Agent-local memory and evidence |
| Social trust, rumours and evolving relationships | Causal explanations of decisions |
| Context-dependent behaviour | Bounded planning and modular policies |
| Reproducible multi-agent scenarios | Experiments with optional cognitive modules |

## Architecture

```mermaid
flowchart TD
    W["Authoritative world / simulation host"] --> O["Filtered observations"]
    O --> M["Private memory and evidence"]
    M --> B["Beliefs and social context"]
    B --> G["Goals and bounded planning"]
    B -.-> A["Optional affective module"]
    A -.-> G
    G --> D["Decision policy"]
    D --> P["Action proposal"]
    P --> V["World validates and executes"]
    V --> W
    M -.-> C["Optional causal graph / decision traces"]
    B -.-> C
    G -.-> C
    D -.-> C
    classDef primary fill:#0e7490,color:#fff,stroke:#22d3ee
    classDef optional fill:#334155,color:#fff,stroke:#94a3b8,stroke-dasharray: 4 3
    class W,D,V primary
    class A,C optional
```

- **Private knowledge:** observations are filtered; agents cannot read hidden global facts or each other's private memories.
- **World authority:** cognition proposes actions; the host validates and applies their effects.
- **Explainability:** decision traces and the optional causal graph expose supported relationships between observations, beliefs, motivations and actions.

For example, an NPC may hear a rumour about missing water without treating it as a fact. Retellings from the same source need not count as independent evidence. A later valid retraction can change its current motivation while preserving the history of actions already taken.

## Capabilities

| Module | What it explores |
| --- | --- |
| Memory & evidence | Agent-local observations, source provenance, social reports and belief revision |
| Goals & decisions | Bounded planning and utility-based action selection |
| Affective Cognitive Map | Optional configurable affective state influencing decisions |
| Causal cognition graph | Optional observation → belief → motivation → decision links and supported retractions |
| Extension examples | JSON rule/data packs and a sample external C# behaviour module |
| Research tooling | Repeatable experiments, CI benchmarks and decision-certificate research |
| Browser sandboxes | Independent JavaScript demonstrations of selected concepts |

## Quick start

**Requirements:** Git and the .NET 10 SDK. Node.js 20+ is needed only for the independent JavaScript demonstrations.

```bash
git clone https://github.com/Pivtorak-a/ENORYS.git
cd ENORYS
dotnet run --project tests/Enorys.Integration/Enorys.Integration.csproj -c Release -- test
```

Run a seeded simulation and inspect the JSON event story:

```bash
dotnet run --project tests/Enorys.Integration/Enorys.Integration.csproj -c Release -- simulate 42 24 14
```

<details>
<summary><strong>Run the browser demonstrations</strong></summary>

```bash
npm ci
npm test
python3 -m http.server 8000
```

Open [localhost:8000](http://localhost:8000/) in a browser. These sandboxes illustrate selected concepts independently; they are not frontends connected to the .NET engine.

</details>

<details>
<summary><strong>Run benchmarks and causal cognition tests</strong></summary>

```bash
dotnet run --project tests/Enorys.Integration/Enorys.Integration.csproj -c Release -- bench
dotnet run --project benchmarks/Enorys.CausalLab -c Release -- test
```

</details>

## Research & benchmarks

| 500 NPCs | 6.57× | 5,500 NPCs |
| :---: | :---: | :---: |
| 21,000 decisions in ~303 ms median | Speedup in one sparse PulseGraph workload | Hybrid scheduling experiment |
| [Methodology](docs/NET-MIGRATION-BENCHMARK.md) | [Experiment 008](docs/EXPERIMENT-008-PULSEGRAPH-BENCHMARK.md) | [Experiment 009](docs/EXPERIMENT-009-HYBRID-SURVIVAL.md) |

These are historical, scenario-specific measurements, not general engine speedups or in-game frame rates. The sparse PulseGraph result was slower in a dense scenario; hybrid scheduling experiments sometimes changed outcomes or failed to improve runtime.

<details>
<summary><strong>Explore additional research and limitations</strong></summary>

- [Causal cognition graph](docs/EXPERIMENT-011-CAUSAL-GRAPH.md): explanation and motivation mechanisms with measured CPU and memory overhead.
- [Conflicting private evidence](docs/EXPERIMENT-012-CONFLICTING-PRIVATE-EVIDENCE.md): experimental heuristic belief comparison, bounded belief timelines and optional belief-aware social policy with independent-source gating. The latter is off by default; the heuristic is not a calibrated probability model.
- [Verified-source trust feedback](docs/EXPERIMENT-012-CONFLICTING-PRIVATE-EVIDENCE.md#verified-outcome-source-trust-fourth-increment): optional trust adjustment from a synthetic verification oracle; off by default.
- [Episodic outcomes](docs/EXPERIMENT-013-EPISODIC-OUTCOMES.md): bounded actor-private action/outcome history; the proxy index is diagnostic, not causal reward or policy learning.
- [Adaptive experience policy](docs/EXPERIMENT-013-ADAPTIVE-POLICY.md): opt-in action preference adjustments for self-care; excludes social accusations and does not establish causal improvement.

</details>

## Documentation

| Start here | Explore the code |
| --- | --- |
| [Architecture](docs/ARCHITECTURE.md) | [Core runtime](src/Enorys.Core) |
| [Architecture roadmap](docs/ARCHITECTURE-ROADMAP.md) | [Core contracts](src/Enorys.Abstractions) |
| [Research and ADRs](docs) | [Survival domain](src/Enorys.Domains.Survival) |
| [Data packs](data-packs) | [Affective module](src/Enorys.Affect.ACM) |
| [Examples](examples) | [Causal graph](src/Enorys.Cognition.Graph) |
| [Tests](tests) · [Benchmarks](benchmarks) · [Experiments](experiments) | [Custom behaviour example](examples/Enorys.CustomBehavior) |

## Project status

**Active research prototype.** The main implementation is the C# engine, with runnable examples, tests and reproducible experiments. Extension interfaces are experimental, not a stable SDK or an untrusted-plugin sandbox.

Future work includes durable state persistence, a Godot adapter, versioned extension contracts, measurable scalability improvements and optional LLM integration. These are research directions, not shipped features.

ENORYS is not a language model, a finished game-engine integration or a validated model of human cognition. It does not currently generate dialogue or train neural networks.

## Contributing

Bug reports, reproducible scenarios, benchmark comparisons and design critiques are welcome via [GitHub Issues](https://github.com/Pivtorak-a/ENORYS/issues). For significant changes, please discuss the scope before opening a pull request. See [CONTRIBUTING.md](CONTRIBUTING.md) for reproducibility and review guidelines.

Include the scenario, seed, command, .NET version, expected result and observed result when reporting issues.

## License

Licensed under the [Apache License, Version 2.0](LICENSE). Commercial integration is permitted under its terms, including required notices.

Copyright 2026 Andrii Pivtorak. See [NOTICE](NOTICE).

---

<div align="center">

**Build agents that remember, reason and act within their world.**

</div>
