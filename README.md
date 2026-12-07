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

## First session

1. Read the product brief, architecture and workspace setup.
2. Install Defold and create the empty engine project at the repository root. This pack deliberately does not include an untested `game.project` or assets.
3. Pin the chosen stable engine release and record actual target devices.
4. Create a tiny room with a cat placeholder, movement, jump and reset.
5. Bundle to both phones before expanding content.

## Documentation convention

Owner-approved direction is marked **Approved**. Implementation choices not explicitly settled are **Proposed**; unresolved questions are **Open**. A milestone is complete only when its acceptance criteria pass. Update the decision log when a proposed choice changes.

This documentation is a design baseline, not a working engine project. No trademark clearance, device tests or user research interviews have been completed. Sources for research and engine facts appear in the relevant documents.
