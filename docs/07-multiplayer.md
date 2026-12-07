# 07 — Multiplayer and session protocol

**Approved:** host-authoritative multiplayer. **Proposed:** trusted LAN first, two concurrent players, owner-hosted journeys, remote later.

## Transport decision

Defold includes LuaSocket TCP and UDP. Start with nonblocking TCP over trusted local Wi-Fi, manual IP and port; JSON messages framed with a newline and size limit. TCP simplifies ordering and reliability for a slow cooperative game but can stall on packet loss (head-of-line blocking). Benchmark before choosing UDP or an ENet-like extension; do not assume Godot's networking APIs exist in Defold. The transport adapter hides connection details so a future secure relay or separate snapshot channel does not require changing game rules.

`poll()` must never block the frame: timeouts zero after creating sockets and handle nonblocking connection completion, partial sends/receives, bounded queues and disconnects. Limit frame processing time, packet/message sizes, message rates and connection count; don't deserialize arbitrary Lua code. Use an explicit protocol codec, not `loadstring`.

## State flow

Host and client sample controls locally. Client sends input intent (sequence number, movement axis, jump/interact edges). Host validates and applies at fixed tick; snapshots carry host tick, last applied input sequence, position/velocity, important puzzle flags and entity IDs. Client interpolates remote actors and may predict local kinematic motion, reconcile from authoritative snapshot and replay unacknowledged inputs. Interactions and progression are confirmed by host; visual anticipation is permitted but not authoritative. Begin without prediction on low-latency LAN if controls remain acceptable; add prediction only after measurement. Ensure edge actions are queued or reliably delivered rather than lost through latest-state coalescing.

| Message | Direction | Purpose |
|---|---|---|
| HELLO / JOIN_REQUEST | Client → host | protocol/build, journey request, player identity/token |
| JOIN_ACCEPT / REJECT | Host → client | session ID, membership, versions, error reason |
| WORLD_MANIFEST | Host → client | seed, layout versions, canonical manifest or hash |
| READY | Client → host | layout verified, resources loaded |
| INPUT | Client → host | seq, normalized axis, action edges |
| SNAPSHOT | Host → client | tick, ack seq, actor/prop/puzzle state |
| INTERACT_REQUEST | Client → host | stable entity ID and action ID, no claimed result |
| COMMIT_EVENT | Host → client | revision, authoritative result / reward ID |
| PING / PONG | Both | liveness and RTT |
| RESUME_REQUEST | Client → host | membership credential, last revision |
| FULL_STATE / PAUSE / ERROR | Host → client | reconnect/recovery and status |

Envelope: `protocol_version`, `session_id` (once assigned), `type`, bounded `payload`; validate context, sender, known IDs, sequence and action range. Include journey ID in handshake and commit/full-state context. Version compatibility is explicit; reject incompatible builds rather than silently diverging. Use canonical layout hash for mismatch detection, not security. For mismatches, send authoritative compatible manifest or reject if content missing.

## Timing (initial hypotheses)

60 Hz fixed simulation if devices tolerate it; 15–20 Hz snapshots; input send 20–30 Hz plus important action edges; ~100 ms interpolation buffer subject to LAN measurements. No need to send static terrain per frame. Cap snapshot and input queues; coalesce superseded unsent snapshots before framing them, never discard partially sent TCP frames. Aim under 10 KB/s per device aggregate gameplay traffic including protocol overhead, excluding initial manifest/reconnect. Record actual wire sizes; JSON may require compact encoding later.

## Lifecycle

```text
IDLE → HOSTING / CONNECTING → HANDSHAKE → LOADING → READY → PLAYING
PLAYING → PAUSED / DISCONNECTED → RECONNECTING → FULL_STATE → PLAYING
Any state → LEAVING → IDLE (release sockets, timers, input and world resources)
```

On background, network loss, call or screen lock, pause cooperative progression when detected; the remaining device detects timeout. Suggested heartbeat 2s, timeout 8s, grace period 60s, all tuneable. Freeze unsafe movement and show reason. Reconnect must use correct journey, member and session/host; rotate session token where appropriate. Resend full authoritative state and reinitialize input acknowledgments. Host termination ends session; restart from last durable checkpoint. Do not promise background sockets or uninterrupted host availability on mobile.

## Security and platform risks

Trusted LAN prototype is not internet-safe; no open port forwarding, public discovery or unauthenticated remote transport. A join code alone does not provide encryption. Before remote release, use authenticated encrypted transport or relay, validate membership and credential lifecycle, and model relay availability/cost. iOS local-network permission must be tested with a release manifest appropriate to actual app LAN use; Android network access and platform-version permission behavior must also be verified on target devices. Wi-Fi client isolation may prevent peer connectivity. Avoid logging tokens or personal data.

Acceptance: two physical phones complete room; invalid request rejected; forced disconnect cannot grant rewards; reconnect restores host state; measure latency and bytes; background/foreground both roles. Reference: [Defold sockets](https://defold.com/manuals/socket-connections/), [iOS build and manifest](https://defold.com/manuals/ios/), [Defold manuals](https://defold.com/manuals/).
