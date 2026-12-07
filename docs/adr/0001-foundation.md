# ADR 0001 — Foundation and open decisions

**Date:** 2026-12-07 · **Status:** mixed (approved product choices; proposed implementation details)

| ID | Decision | Status | Rationale / consequence |
|---|---|---|---|
| D01 | Purr & Paper working title | Approved | Strong thematic fit; trademark/domain not cleared |
| D02 | Adventure-first, cozy progression | Approved | Expeditions drive home improvements; avoid farming scope creep |
| D03 | Genuine 2D layered papercraft | Approved | Depth by parallax, z bands, sprites, folds and baked shadows |
| D04 | Defold and Lua | Approved | Lightweight direction and transferable scripting skills; Luau differs |
| D05 | Seeded handcrafted module assembly | Approved | Replayability without random unsolvable geometry |
| D06 | Host-authoritative simulation; no lockstep physics | Approved direction | Reliable shared puzzle state; client prediction as needed |
| D07 | Multiple journeys, one cottage each | Approved direction | Independent campaigns; membership and save boundaries |
| D08 | Exactly two active players per journey initially | Proposed | Interprets different partners as separate campaigns; larger parties need redesign |
| D09 | Creator device sole writable host per journey | Proposed | No cloud conflicts; owner must be present; migration deferred |
| D10 | Nonblocking TCP/JSON over trusted LAN | Proposed | Defold built-in LuaSocket; simple reliability; benchmark TCP stalls |
| D11 | Local persistence with recovery journal + revision | Proposed | Avoid backend; verify storage behavior on devices |
| D12 | Landscape, fixed 60 Hz simulation initially | Proposed | Touch space and responsive movement; tune after tests |
| D13 | Lua 5.1-compatible pure domain modules | Proposed | Testability and learning; avoid engine coupling |
| D14 | Park–Miller seeded PRNG, versioned canonical layout | Proposed | Reproducibility; pin golden vectors; not cryptographic |
| D15 | Private prototype, no monetization/accounts initially | Proposed | Personal use first; revisit if release becomes a goal |

## Unresolved gates

- O01: target phone models and OS versions; access to macOS/iOS signing if needed (blocks target-device bundling only).
- O02: LAN vs internet requirement for initial use; if remote necessary, design secure relay/auth before shipping that mode.
- O03: whether more than two players must occupy a journey simultaneously, or whether multiple saved pair campaigns are sufficient.
- O04: whether either partner must be able to resume/host a journey without owner present; local host migration/cloud saves not yet designed.
- O05: final title, domain/handles, trademark clearance, and publication intent.
- O06: asset tool, exact engine release, resolution and device-measured budgets.

## Revisit triggers

Revisit transport on measured latency/queue issues; persistence on interrupted-write tests or independent hosting requirement; generator on repeated fallback or validation failures; render strategy on profile evidence. Create a new ADR rather than rewriting historical decisions silently.
