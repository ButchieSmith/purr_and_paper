# 03 — Game design

**Status:** mechanics approved; tuning and sequencing proposed.

## Core loop

Cottage → choose expedition → explore rooms → solve cooperative puzzles → find treasures/materials → return home → craft/decorate/unlock → choose next adventure. Target 5–15 minutes per expedition; each room should have a clear safe entry and exit. Optional branches reward curiosity but never trap players or block required progression without feedback.

### First expedition example: The Folded Grove

1. Safe clearing teaches movement and jump.
2. A paper bridge is folded shut. One cat stands on a pressure plate while the other crosses, then activates a latch to hold the bridge open.
3. Both cats regroup at the exit. Optional yarn bundle is in a visible alcove.
4. Both return to the cottage with a pressed leaf keepsake and materials. Place the leaf on a shelf; the room result is committed once.

## Controls and camera

Landscape orientation proposed. Left thumb: left/right; right thumb: jump and contextual paw interaction. Support keyboard in desktop development. Distinguish press, hold and release; multi-touch must permit moving and jumping simultaneously. Use a local-player camera with soft follow and partner off-screen indicator; rooms are compact enough to encourage regrouping. Pause/settings and reconnect state are clear without covering both controls. Respect safe areas, configurable control size/placement, readable labels and non-color-only cues.

Proposed starting tuning: coyote time 100 ms; jump buffer 120 ms; variable jump height; forgiving ledges; respawn within ~2 seconds. Tune against playtests, not genre conventions alone. Reset on a safe checkpoint shared by both cats, not an arbitrary moving partner. Never allow respawn to bypass mandatory puzzle gates.

## Cooperative mechanics catalog

| Mechanic | Cooperation | Failure / reset | Stage |
|---|---|---|---|
| Pressure plate/bridge | One holds, other crosses and latches | Bridge has safe re-entry, reset if both trapped | Slice |
| Cat stacking | One crouches, other reaches ledge; assist return | Detach safely, no precise timing | Expansion |
| Shared physics | Push cardboard boxes or oversized yarn balls | Reset props to known anchor | Expansion |
| Yarn tether | Attach by mutual action; assist pull or traversal | Release on demand; no forced dragging into danger | Expansion |
| Paper folds | Interact to rotate/unfold path; visible state | Preview destination, avoid trapping cats | Expansion |

Both cats share base abilities. Distinct cosmetics do not affect movement or puzzle reach. Avoid permanent roles; alternate who acts. Use anticipation animation and silhouettes to identify interactables; show which cat is holding an action. Do not introduce simultaneous frame-perfect jumps. A room can require both cats in an exit zone or a deliberate joint confirmation.

## Progression

Each journey owns one cottage, shared inventory, chapter, unlocks, furniture placement and completion log. Player appearance preferences may be local defaults, but equipped journey cosmetics are stored with that journey. Materials are shared by default; avoid scarcity-driven competition. Rewards include furniture, paper patterns, keepsakes and biome access, not power that invalidates prior puzzles. No mandatory streaks or timed energy. Daily seeded expeditions are optional; missed days never block content.

Fishing and gardening are cottage-adjacent side activities, not prerequisites for adventure progression. Crafting converts gathered materials into tangible decor or exploration tools; start with a single recipe and furniture slot. Seasonal environments initially mean visual palettes and optional modules rather than live-service calendars.

## Onboarding and accessibility

Show a safe interactive tutorial room. Teach one action at a time, repeat in a new arrangement, then combine. Offer optional hint after a long stall and a manual puzzle reset that does not erase earned persistent rewards. No color-only switch matching; pair color with shapes/icons. Provide reduce-motion option for strong parallax/folds and independent music/SFX volume. Text should remain readable at small phone sizes.

## Content rules

Every puzzle template specifies entry/exit geometry, required players, ability gates, safe restart anchors, expected solution, failure modes and validation contract. Each new mechanic gets an authored teaching room before procedural mixing. Prefer a handful of interesting modules to dozens of near-identical rooms.
