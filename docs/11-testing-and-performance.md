# 11 — Testing, performance and device validation

All budgets below are proposed, not measurements. Record actual hardware/OS/build mode, screen resolution, scene, duration, ambient conditions and network before comparing results. Use debug for diagnosis, release for representative budgets. No automated or device tests have been run on this design pack.

## Initial budgets

| Metric | Target | Measurement |
|---|---|---|
| Installed distribution download | <50 MB | actual compressed store-equivalent APK/AAB or IPA size as applicable; report installed size separately |
| Frame rate | 60 FPS target; optional 30 FPS battery mode | frame-time distribution, P95 near 16.7 ms for 60 FPS / 33.3 ms for 30 FPS; note dropped frames |
| Working memory | <150 MB | platform process memory metric (document which); repeat scene cycles |
| Gameplay network | <10 KB/s/device aggregate | measured bytes sent + received including protocol overhead; exclude initial load/reconnect from steady-state metric |
| Layout generation | <100 ms | pure manifest generation/validation timing; report instantiation separately |
| Expedition length | 5–15 min | paired playtest median and range; not a hard gate for every level |
| Reconnect | restores last committed state or safe room entry | foreground/background and interrupted Wi-Fi tests; record time |

Do not sacrifice usability for an arbitrary target; revisit budgets using evidence. Procedural layout reduces content burden, not necessarily CPU/GPU time. Reuse atlases, minimize transparent overdraw, use simple collision, bounded active objects, avoid allocating tables/vectors per frame, unload scenes intentionally and test garbage collection spikes. Do not force manual GC before measuring.

## Test layers

Pure Lua: PRNG golden vectors, generator determinism and ordering, validator counterexamples, save migration and revision conflict, reward idempotency, inventory bounds, message framing/rate limits, invalid membership, journey isolation. Run under a standalone compatible interpreter when possible; keep engine APIs out of fixtures.

Engine integration: touch press/hold/release and focus loss, collision and reset anchors, atlas/scene loading, module instantiation, collection unload and repeated return, sound, safe area, UI scale, render layers, save paths, pause behavior.

Network integration: loopback, two desktop instances, host phone/client phone, swapped device roles, Wi-Fi interruption, background/killed app, wrong versions, malformed/oversized frames, duplicate reward events, stale snapshots, mismatch manifest, rejoin wrong journey and unauthorized member. Emulate latency/loss if tooling available; test head-of-line stalls and queue bounds. Do not expose prototype on public Internet.

## Device matrix to populate

| Device | OS | Role | Result |
|---|---|---|---|
| Developer phone (TBD) | TBD | Host and client | Not tested |
| Partner phone (TBD) | TBD | Host and client | Not tested |
| Windows x64 development computer | Windows build 26300 | Local | 2026-12-07, Defold 1.14.1 debug. Editor opened the project. Windows bundle loaded the archive, initialized OpenGL and Box2D, and opened a responsive game window. |

## Manual test script for first vertical slice

1. Launch both apps; create Journey A; connect partner. Verify correct names and distinct cats.
2. Walk and jump simultaneously; fall once; verify safe respawn. Stand on plate, cross bridge, latch, regroup; verify both contribute and room can reset.
3. Interrupt client before completion; host pauses or safely freezes; rejoin. Interrupt host; restart last durable checkpoint.
4. Complete expedition; verify exactly one reward; replay duplicate completion or reconnect. Restart both apps; verify progress and cottage placement (once M5 exists).
5. Create Journey B with distinct ID/partner membership fixture or third test device/profile. Modify it and check Journey A unchanged. Archive B and ensure A remains accessible.
6. Repeat 10 scene transitions; inspect memory trend and frame-time spikes. Run a 10–15 minute normal session; record thermal/battery observations and wire rates.

## Test evidence template

```text
Build / commit:
Engine version:
Device + OS:
Scene / journey fixture / seed:
Network conditions:
Steps:
Expected:
Actual:
Frame P50/P95/P99, memory, bytes/s (if relevant):
Pass / fail / blocked:
Reproduction notes:
```

References: [Defold manuals and profiling](https://defold.com/manuals/), [resource management and texture profiles](https://defold.com/manuals/).
