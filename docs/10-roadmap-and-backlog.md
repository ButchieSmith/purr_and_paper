# 10 — Roadmap and initial backlog

**Approach:** deliver playable vertical slices, not a full architecture before gameplay. No calendar estimates until device/setup constraints and available development time are known.

| Milestone | Deliverable | Exit gate |
|---|---|---|
| M0 — Workspace | Engine installed, repo initialized, desktop + two device builds | Both phones launch debug build; actual OS/build recorded |
| M1 — Cat feel | Greybox movement, jump, interact and safe respawn | Touch controls work simultaneously; novice player crosses room without frustration |
| M2 — Together | LAN host/client and one authored bridge-latch room | Both phones solve puzzle; forced disconnect and rejoin tested |
| M3 — Journeys | Independent local campaigns, save/reload, one shared reward | Two separate journeys persist; duplicate reward and wrong journey rejected |
| M4 — Expeditions | Versioned generator, five templates, fallback, validator | 1,000 seeds valid; two phones agree on canonical layout; complete generated run |
| M5 — Cottage | Return to shared cottage, craft/place one keepsake, cat customization | Adventure → reward → home → next adventure works and persists |
| M6 — Paper world | Original paper sprites, layers, fold animation, sounds | Readable on both phones; measured release build performance; no unlicensed assets |
| M7 — Expanded alpha | Additional puzzle mechanics, fishing/gardening, optional daily/seasonal content | Each mechanic has teaching room and validation; repeated paired playtests |

Remote play, owner migration, wider public distribution and larger groups are separate epics with their own acceptance criteria; not prerequisites for private LAN alpha.

## First sprint — ordered work items

| ID | Task | Acceptance | Depends on |
|---|---|---|---|
| PP-001 | Create Defold project and commit generated resources | Editor opens; desktop build starts | — |
| PP-002 | Bundle to actual phones | Both can launch; record device and signing steps | 001 |
| PP-003 | Placeholder cat controller | Move, jump, land; fixed tick and collision behavior tested | 001 |
| PP-004 | Touch GUI and safe area | Simultaneous move/jump; release clears input | 003 |
| PP-005 | Respawn and jump assist | Fall resets safely; buffered jump and coyote time work | 003 |
| PP-006 | Author one bridge-latch room | Both exits reachable, no softlock; manual reset | 003 |
| PP-007 | Nonblocking transport spike | Loopback handles partial send, invalid frame and close without blocking | 001 |
| PP-008 | Join handshake and two-device connection | Correct version/token accepted; wrong version rejected | 002,007 |
| PP-009 | Host authoritative actor and bridge state | Second phone controls its cat; no client-authored rewards | 006,008 |
| PP-010 | Pause/reconnect and full snapshot | Call/background or Wi-Fi loss pauses; rejoin restores room or safe entry | 009 |
| PP-011 | Paired usability playtest | Both complete room, record time/falls/hints/feedback | 010 |
| PP-012 | Profile release-like build | Record frame timings, RAM and network traffic on both phones | 011 |

## Next backlog

- PP-020 Profile + journey index and owner/member records; test identity and isolation.
- PP-021 Recoverable save repository and migration fixtures; test interrupted write.
- PP-022 Journey selector / create / join / rename; no cross-journey mutations.
- PP-023 Idempotent expedition completion and shared inventory; test replay.
- PP-030 Stable PRNG and canonical manifest golden tests.
- PP-031 Template schema and authored five-room catalog; validator and fallback.
- PP-032 Procedural assembly + same-seed comparison across devices.
- PP-040 Cottage collection, return portal and furniture slot.
- PP-041 One recipe, keepsake reward and customization persistence.
- PP-050 Art style frame; atlas, parallax, cat animation and audio assets.
- PP-051 Performance budgets and readability pass on release bundles.
- PP-060 Introduce stack, push and tether incrementally; authored teaching rooms and safe reset.
- PP-061 Optional fishing, garden, daily and seasonal modules.

## Definition of done

Feature has clear acceptance tests, works in intended scene and supported roles, does not regress journey isolation or reconnect, has updated documentation, records test evidence and leaves no unbounded resource/network work. Art includes provenance. No task is marked complete based on planning alone.

## Risk register

| Risk | Mitigation |
|---|---|
| iOS signing or device access delays | M0 early device build; identify target OS and macOS availability |
| Touch controls frustrate casual player | M1 playtests; generous assistance; puzzles before timing |
| Networking latency or interruptions | LAN spike, nonblocking I/O, pause/rejoin; measure before changing transport |
| Procedural softlocks | Authored modules, abstract solver, conservative geometry, fallback and reset |
| Save loss or divergence | Single owner, recoverable journal, revision checks, backups and idempotency |
| Art workload too high | One original style frame; reusable atlases, shapes and variants |
| Scope creep from cozy mechanics | Adventure loop first; side activities optional and later |
| Name conflict before publishing | Preliminary only; formal clearance gate |
