# 08 — Seeded modular generation

**Approved:** modular handcrafted puzzles assembled procedurally. **Proposed:** bounded pipeline, stable PRNG and validation contract.

## Why modules

Procedural generation reduces authoring burden and enables replayable layouts; it is not inherently faster at runtime. Make puzzle solutions deliberate. Use authored modules with controlled permutations, not arbitrary noise terrain or randomly placed switches. Start with five templates; 20–30 is an expansion goal, not a requirement for the slice.

## Pipeline

1. Derive expedition seed from journey seed, expedition index and generator version (stable, documented mapping). A daily seed can be derived from UTC date plus version, independent of local timezone; rewards remain journey-specific.
2. Select biome and required mechanics from unlocked capability set.
3. Build a directed progression graph: entry → teaching/known puzzle → variation → optional treasure branch → exit. Avoid circular unlock dependencies.
4. Choose compatible modules by sorted stable ID and integer weight; connect entry/exit ports with matching geometry, capability and safe landing constraints.
5. Validate coarse geometry, reachability, puzzle logic, recovery and bounds; backtrack on failure up to a finite attempt budget. Proposed 32 attempts, then return known-good authored fallback and log failure.
6. Generate optional decorations and rewards using separate random streams. Decoration cannot alter collision or mandatory reachability.
7. Produce immutable layout manifest (sorted stable IDs, transforms, objects, reward slots, version/hash). Instantiate only required/nearby modules; retain or serialize live puzzle state if unloading. Do not unload active player, tether partner or pending interaction.

## Template contract (example)

```json
{
  "id": "forest.bridge_latch.01",
  "revision": 1,
  "biomes": ["forest"],
  "players_required": 2,
  "difficulty": 1,
  "weight": 10,
  "size_tiles": [24, 12],
  "ports": [{"id": "in", "x": 0, "y": 8}, {"id": "out", "x": 23, "y": 8}],
  "requires": ["jump", "interact"],
  "provides": [],
  "mechanic": "bridge_latch",
  "safe_spawn_anchors": [[1, 8], [2, 8]],
  "reward_slots": [{"id": "leaf", "x": 20, "y": 8}],
  "solution_contract": "plate_then_cross_then_latch_then_regroup"
}
```

Actual catalog also needs collision geometry, interaction IDs and link targets, safe reset anchors and explicit traversal graph. Coordinates and transforms must have documented grid origin/axis. Use runtime manifest IDs such as `room_index/template_local_id` to avoid collisions. Mirroring is allowed only if ports, puzzle direction, art and collision transforms have explicit support.

## Determinism

Choose a small explicitly defined RNG rather than platform `math.random`. Proposed Park–Miller with multiplier 48271, modulus 2147483647, initial state 1..2147483646. With standard double-precision Lua numbers the multiplication remains within exact integer range. For integer weighted selection, use integer arithmetic and rejection sampling if unbiased draws matter. Specify seed normalization, stream derivation and exact draw order; never use unordered `pairs()` for canonical traversal. Use separate streams for layout, reward and decor. Pin golden test vectors and canonical manifest serialization; compare across desktop and target phones. Hash canonical bytes using a pinned algorithm; no security assumption. Existing saves preserve version and active manifest; if old generator/catalog is unavailable, use stored layout or explicit migration, never silently regenerate changed geometry.

## Validation

Static checks: unique IDs, compatible ports, non-overlap, known required abilities, safe entries/exits, jump reach under conservative movement bounds, no mandatory unreachable rewards. Abstract cooperative solver: represent both cats' regions, switches/latches/prop states and reachable interactions. Explore reachable states (bounded BFS) and require both cats can reach exit. Check that reachable nonterminal states have a reset/recovery path, or supply a safe whole-room reset. Abstract reachability is not proof of physically executable timing: playtest each template and validate movement clearance on-device. Dynamic physics/tether puzzles start as curated modules with conservative constraints, not solver promises.

Automated targets: 1,000 seeds per catalog version in regular tests; zero invalid emitted manifests, record fallback rate and generation timing; deeper 10,000-seed run before release. Unit tests for golden seeds, ordering independence, incompatible ports, trapped player, unreachable latch, cycle, fallback, version mismatches. First five modules: entry tutorial, bridge latch, cat stack, prop push, exit treasure; implement bridge first and keep unsupported mechanics gated out.
