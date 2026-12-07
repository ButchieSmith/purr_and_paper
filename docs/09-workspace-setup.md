# 09 — Workspace and learning setup

## Tools

- [Defold](https://defold.com/download/): select a current stable release, record exact version and use it on all development machines. Do not blindly track latest builds.
- Git and a private remote of your choice; VS Code + Lua language server optional for editing pure modules. Defold Editor remains the resource/scene authoring environment.
- Standalone Lua 5.1-compatible interpreter or LuaJIT for pure tests; verify same numeric assumptions as target engine. Optional linting with Luacheck and formatting with StyLua after agreeing configuration; do not require tools until installed and pinned.
- Art tool of choice (e.g. Krita or Inkscape), a simple audio editor, two actual target phones and a trusted Wi-Fi network.

## Current checkout

The project uses the empty template bundled with Defold 1.14.1. Its logical viewport is 960×540 with a 60 Hz fixed update rate. Both mobile targets use the temporary local identifier `com.example.purrandpaper`. Select an identifier under the owner's control before distribution.

On this Windows workstation the portable editor is at `%LOCALAPPDATA%\Programs\Defold\1.14.1\Defold\Defold.exe`. To reproduce the desktop debug bundle from the repository root in PowerShell, use the matching Bob builder and the editor's Java runtime.

```powershell
$toolsDir = Join-Path $env:LOCALAPPDATA 'Programs\Defold\1.14.1'
$java = (Get-ChildItem "$toolsDir\Defold\packages\jdk-*\bin\java.exe").FullName
& $java -jar "$toolsDir\bob.jar" --platform=x86_64-win32 --variant=debug --archive --bundle-output=dist/windows build bundle
```

## Original bootstrap checklist

1. Initialize repository (`git init` if not already in a repo). Copy this pack into root, commit documentation as baseline. In Defold Editor create an empty project in a new temporary folder if needed, then copy its generated files to the repo root without overwriting docs. Open `game.project` in Defold.
2. Record engine version in README; choose a reverse-domain bundle ID under your control (temporary `com.example.purrandpaper` only for local experimentation). Configure landscape/safe area, proposed 960×540 logical viewport, fixed logical ticks, input actions and a bootstrap collection. Do not handwrite unverified engine config keys.
3. Create `main`, `core`, `gameplay`, `world`, `journeys`, `net`, `presentation`, `scenes`, `ui`, `assets`, `tests`, `tools` as needed, not empty framework scaffolding. Make a cat placeholder sprite and one tilemap or simple collision platform.
4. Run desktop build; verify movement and jump via keyboard, then add touch. Use Defold device development app/hot reload where supported. Make an actual debug bundle and record installation steps on each phone.
5. Android: follow [Defold Android manual](https://defold.com/manuals/android/) for bundling/signing/device installation. iOS: [Defold iOS manual](https://defold.com/manuals/ios/) documents macOS editor bundling and signing/provisioning requirements; verify developer account/certificates as appropriate. The current OS/device mix is unknown. Get this build path working before networking.
6. Add a pure Lua smoke test runner, then a transport loopback demo and a two-device LAN test. Confirm local-network permissions on actual target OS versions. Keep the first milestone playable before setting up CI or additional tooling.

## Git hygiene

Commit text resources, original artwork and small assets; exclude generated builds/cache and local editor settings if not shared. Suggested `.gitignore` entries to verify against generated project: `/build/`, `/.internal/`, `/.editor_settings`, `/dist/`, `*.keystore`, `*.p12`, `*.mobileprovision`, `.env`, `.env.*`, `!.env.example`. Do not commit signing credentials, tokens, personal save exports or private network logs. Keep license inventory for all third-party dependencies/assets. Use small feature branches if desired; no mandatory branching bureaucracy for a solo developer.

## Unity-to-Defold learning sequence

1. Lifecycle: `init`, `update`, `on_input`, `on_message`, `final`; game object components and URLs.
2. Lua: locals vs globals, tables/arrays, closures, module cache, `self`, constructor functions and explicit state. Avoid class-heavy C# patterns by default.
3. Input/render: bindings, GUI safe area, sprites, atlas, tilemap, camera, z order.
4. Physics: kinematic collision resolution, collision groups, triggers and fixed ticks.
5. Collections: proxy vs factory, message routing and lifecycle teardown.
6. Domain design: pure Lua PRNG, generator, repository migrations, tests and fixture-based validation.
7. Network: nonblocking sockets, partial I/O, state replication, disconnect and rejoin.
8. Profiling: debug vs release, memory, GC, CPU/GPU, wire size; remove unneeded dependencies only after measurement.

For Roblox later, learn Luau type annotations and Roblox-specific instances/services separately. Core logic concepts transfer; engine calls do not.

## Working agreements

Use readable `snake_case` for Lua identifiers and filenames; public module APIs receive explicit dependencies; comments document invariants not obvious syntax. Write a short ADR when changing transport, authority, generator algorithm, persistence format or dependencies. Record acceptance evidence (build version, device, reproduction steps, observed result) for milestone closure.

Useful references: [Defold manuals](https://defold.com/manuals/), [Lua](https://defold.com/manuals/lua/), [Roblox Luau](https://create.roblox.com/docs/luau).
