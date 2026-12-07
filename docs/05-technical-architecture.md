# 05 — Technical architecture

**Approved:** Defold/Lua, modular seeded generation, host authority, lightweight composition. **Proposed:** specific module boundaries and runtime contracts.

## Architectural shape

```mermaid
flowchart TD
  UI[GUI and touch input] --> Session[Session controller]
  Session --> Sim[Authoritative simulation on host]
  Session --> Net[Transport adapter]
  Net --> Remote[Peer device]
  Sim --> Rules[Puzzle and progression rules]
  Gen[Pure seeded generator] --> Layout[Immutable layout manifest]
  Layout --> Sim
  Layout --> View[Defold presentation]
  Sim --> View
  Rules --> Store[Journey repository]
  Remote --> Client[Client prediction and replica]
```

Separate canonical state, generated layout, and visual state. The host is the source of truth for gameplay and saves; a client renders a replica and predicts local movement only as needed. No full deterministic physics lockstep. A stable seed reconstructs static layout, not dynamic physics.

## Repository map (planned)

```text
purr-and-paper/
  game.project                  # created by Defold editor
  main/                         # bootstrap collection and session coordinator
  core/                         # pure Lua types, IDs, PRNG, time contracts
  gameplay/                     # simulation, rules, movement, puzzle state
  world/                        # generator, validators, templates, layout
  journeys/                     # models, repository interface, progression
  net/                          # protocol, session, transport adapters
  presentation/                 # cat GO, animation, camera, render helpers
  scenes/                       # menu, cottage, expedition collections
  ui/                           # GUI scripts, touch, journey selector
  assets/                       # atlases, textures, audio, fonts
  art-source/                   # original editable artwork and provenance
  tests/                        # pure Lua tests, fixtures, integration notes
  tools/                        # lint, build and generation checks
  docs/                         # this pack
```

Defold requires project resource paths rooted at `/`; Lua module paths use dotted names in `require`. Keep domain logic independent of engine resources, and use `.script` / `.gui_script` adapters to bind engine callbacks. Do not construct a universal event bus or dependency-injection framework before a concrete need.

| Layer | Responsibility | Dependency rule |
|---|---|---|
| core | Small pure helpers, stable IDs and versioned RNG | No engine or game feature dependency |
| gameplay | Movement intent, puzzle transitions, authoritative results | Core and explicit layout/state inputs |
| world | Template selection and validation | Core and template data, no scene objects |
| journeys | Profiles, campaign records, migrations, reward commits | Core; storage passed in |
| net | Transport, message validation and replication | Core and public session contracts |
| presentation/UI | Defold components, scene instantiation and input | Calls use cases, not direct save mutation |

## Defold mapping

- Bootstrap collection stays resident; session coordinator owns lifecycle, profile index and navigation. Use collection proxies to switch between cottage and expedition scenes; they create separate physics worlds, so do not use one proxy per room. Use collection factories or tilemaps inside a single expedition physics world. Load/unload adjacent chunk objects at safe boundaries.
- Actor game object contains sprite, collision component and thin script. Use a kinematic controller with explicit collision resolution, or simple custom AABB movement if tests show better predictability; choose after a spike. Dynamic props can use host physics; clients do not author their state.
- GUI controls capture input actions and convert them to normalized intent. Simulation consumes intent at a fixed logical tick; rendering is frame-based. Confirm Defold fixed-update settings/callbacks in the pinned engine. If a custom accumulator is needed, cap catch-up ticks and avoid double-stepping engine physics.
- Store state in `self` or explicit per-instance tables. Lua modules are cached: avoid putting mutable journey/session state on the module table. Return functions or constructors. Prefer local variables, minimal per-frame allocations and explicit lifecycle teardown.
- Begin with default rendering and shared atlases; use a custom render script only for proven needs. Separate static collision tiles from decorative sprites.

## Contracts (illustrative, not shipped code)

```lua
-- pure modules receive plain data and injected dependencies
local layout = generator.generate(seed, generator_version, catalog, options)
local result = validator.check(layout, catalog, capabilities)
local next_state, events = puzzle.apply(state, command, layout)
local ok, err = repository.commit(journey_id, expected_revision, next_record)
```

An engine adapter handles side effects; state transitions return explicit events. A session may be local test, host, or client, but only authority calls progression commits. Stable IDs must be independent of Defold object IDs. Never persist `vmath` values, engine hashes or object URLs; encode ordinary scalar/table data. Do not treat pseudocode signatures as implemented APIs.

## Learning and portability

Use Lua 5.1-compatible core modules, optional Lua-language-server annotations, and a small test runner. The skill transfer to Roblox is real: tables, closures, modules, events, state machines and networking concepts transfer. Roblox uses **Luau**, a Lua-derived language with optional types and different engine APIs; Defold assets, callbacks and APIs will not port directly. Learn Luau syntax later rather than bringing Luau-only syntax into Defold.

References: [Defold manuals](https://defold.com/manuals/), [Lua contexts](https://defold.com/manuals/lua/), [collection proxies](https://defold.com/manuals/collection-proxy/), [components](https://defold.com/manuals/components/), [Roblox Luau](https://create.roblox.com/docs/luau).
