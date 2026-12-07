# Purr & Paper

> Little paws. Big adventures. Better together.

**Status:** pre-production / private prototype · **Revision:** 0.1 · **Date:** 2026-12-07

Purr & Paper is a mobile-first, adventure-led cooperative puzzle-platformer in a layered 2D paper world. Two cats explore modular expeditions, solve environmental puzzles, collect keepsakes, and decorate a shared cottage. A player can maintain multiple independent journeys with different partners.

## Start here

| Document | Purpose |
|---|---|
| [01 Product brief](docs/01-product-brief.md) | Vision, audience, pillars and scope |
| [02 Market and naming](docs/02-market-and-naming.md) | Preliminary research and validation plan |
| [03 Game design](docs/03-game-design.md) | Loop, controls, puzzles and progression |
| [04 Art direction](docs/04-art-direction.md) | Layered papercraft and production rules |
| [05 Technical architecture](docs/05-technical-architecture.md) | Defold/Lua boundaries, runtime and repo layout |
| [06 Journeys and persistence](docs/06-journeys-and-persistence.md) | Multi-partner campaigns, ownership and saves |
| [07 Multiplayer](docs/07-multiplayer.md) | Authority, transport, messages and reconnect |
| [08 Procedural generation](docs/08-procedural-generation.md) | Modules, deterministic layout and validation |
| [09 Workspace setup](docs/09-workspace-setup.md) | Tools, project bootstrap and learning path |
| [10 Roadmap and backlog](docs/10-roadmap-and-backlog.md) | Milestones, acceptance criteria and scope gates |
| [11 Testing and performance](docs/11-testing-and-performance.md) | Device matrix, test suites and budgets |
| [Decision log](docs/adr/0001-foundation.md) | Approved and provisional architectural decisions |
| [AGENTS.md](AGENTS.md) | Instructions for coding assistants and contributors |

## Run the project

Open [game.project](game.project) in **Defold 1.14.1** and choose **Project → Build**. The starter opens an empty 960×540 landscape window. Its entry point is [main/main.collection](main/main.collection). The desktop launch is verified. The next workspace milestone is to launch debug builds on both target phones and record the results in the [device matrix](docs/11-testing-and-performance.md).

The editor and command-line builder stay outside the repository. Use the matching [Defold 1.14.1 release](https://github.com/defold/defold/releases/tag/1.14.1).

## Documentation convention

Owner-approved direction is marked **Approved**. Implementation choices not explicitly settled are **Proposed**; unresolved questions are **Open**. A milestone is complete only when its acceptance criteria pass. Update the decision log when a proposed choice changes.

Trademark clearance, phone testing and user research interviews are pending. Sources for research and engine facts appear in the relevant documents.
