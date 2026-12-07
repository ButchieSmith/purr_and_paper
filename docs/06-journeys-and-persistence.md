# 06 — Shared journeys and persistence

**Approved:** one shared cottage and multiple journeys with different partners. **Proposed interpretation:** exactly two active members per journey at launch; multiple concurrent *saved* journeys, not simultaneous sessions on one phone. Membership/authority rules below are proposed.

## Model

One local player profile can belong to many journeys. A journey is the campaign, not the network session. A session is temporary and may be recreated whenever members play. Each journey owns exactly one cottage and one independent progression record. Example: Alex + partner have Journey A; Alex + friend have Journey B. Both appear on Alex's device, but neither journey can spend the other's inventory or change its cottage. Allow the same pair to start more than one campaign under separate IDs.

```mermaid
erDiagram
  PROFILE ||--o{ MEMBERSHIP : has
  JOURNEY ||--|{ MEMBERSHIP : contains
  JOURNEY ||--|| COTTAGE : owns
  JOURNEY ||--|| PROGRESSION : owns
  JOURNEY ||--o{ EXPEDITION_RESULT : records
  JOURNEY ||--o{ SESSION : plays
```

### Proposed record shape

```json
{
  "schema_version": 1,
  "journey_id": "journey-example-a",
  "name": "Our Little World",
  "owner_profile_id": "profile-a",
  "members": [
    {"profile_id": "profile-a", "role": "owner", "cat": {"coat": "ginger"}},
    {"profile_id": "profile-b", "role": "member", "cat": {"coat": "gray"}}
  ],
  "revision": 3,
  "world_seed": 482910,
  "generator_version": 1,
  "catalog_version": 1,
  "progression": {"chapter": 1, "next_expedition": 2, "unlocks": ["forest"]},
  "inventory": {"paper_scrap": 4, "yarn": 2},
  "cottage": {"furniture": [{"id": "f1", "item": "leaf_frame", "slot": "shelf_1"}]},
  "completed_expeditions": ["expedition-1"],
  "active_expedition": null
}
```

Illustrative only: use generated collision-resistant IDs, not these example IDs. Store profile ID, local settings and journey index separately. Profile identity persists across sessions; it is not a nickname, IP address or authentication credential. Do not assume phone installs identify a real person securely.

## Ownership and joining

For the prototype, the creator's phone is the canonical owner and only writable host of that journey. The second phone keeps journey metadata and last acknowledged read-only snapshot for display/reconnection. Owner must be present to resume shared play. A member can create another journey on their own phone and host it independently. This intentionally avoids conflicting writes and host migration; it means the partner cannot independently advance that journey yet.

Create → name journey → invite partner with manual LAN address and random session join token → confirm partner and cat → host records membership and sends snapshot. Returning partner must match the stored member and authenticate using a previously issued secret, not merely claim their profile ID. Use an unguessable credential stored locally; select secure RNG/storage before implementing durable authentication. For trusted LAN prototyping, temporary session tokens are not a substitute for authenticated remote security. Reject uninvited members and additional active players; do not automatically replace a member. For public/remote play, design encrypted authenticated sessions first.

Journey selector shows name, partner name, last played, owner/local-host availability and progress. Rename is owner-authorized. Archive locally rather than deleting by default. Explicit confirmation for permanent deletion and backup export. Never merge two independent journey IDs automatically.

## Storage and transaction boundary

Use a repository adapter with `list`, `load`, `create`, `commit(id, expected_revision, record)`, `archive` and `export_backup`. For the first implementation, use `sys.get_save_file` + `sys.save`/`sys.load` (or a bounded JSON envelope via file adapter if reliable backup/replace semantics are needed). Verify target platform behavior and file size limits. No claim of atomic writes is made for engine save APIs. Implement a recoverable two-slot journal (A/B) or verified temp+replace strategy: write inactive revision, read back and validate, retain prior known-good revision; on load choose highest valid revision for the correct journey ID. Test interrupted writes. Keep profile/index rebuildable from known journey records or a validated journal index.

Commit on explicit boundaries: membership accepted, cottage placement/crafting, expedition start/checkpoint if supported, expedition completion, unlock. Host validates expected revision, calculates authoritative rewards, adds completion ID, increments revision and persists before acknowledging success. Duplicate completion IDs are no-ops; never grant reward twice after reconnect. Active expedition for slice may restart at room entry on interruption, with completed rewards intact. Later store manifest and checkpoint state to support resume.

Version schema, generator, and catalog independently. Validate input types, allowed item IDs, counts and limits; migrate stepwise from supported versions, backup before migration, reject unknown future versions without overwriting. Export only explicit user-selected backups; keep credentials out of shared backup files unless a separate secure recovery design is approved. Store network secrets separately from world state.

## Future portability

Owner transfer, cloud synchronization, remote-host availability, offline independent edits and >2 simultaneous players are not solved by local storage. Add an authenticated service with conditional revision writes/leases or a carefully designed explicit handoff when needed. Do not introduce last-write-wins synchronization for a shared campaign. If ownership transfer is requested, require old authority to relinquish write permission before new authority starts; investigate offline conflict recovery separately.

Acceptance: create two journeys with different partners, earn reward in one, reload both, verify isolation; crash/retry completion, verify exactly one reward; reconnect member, reject unknown identity; corrupt newest slot and recover prior valid record. No real save tests have been run yet.
