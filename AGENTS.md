# Contributor and coding-assistant instructions

Read README.md, docs/05-technical-architecture.md and the relevant feature document before changing code. Respect the decision log; proposed choices are not immutable requirements.

- Build Purr & Paper with Defold and Lua; keep the game genuinely 2D and mobile-first. Preserve the adventure-first focus.
- Use Lua 5.1-compatible syntax for pure modules. Prefer local variables, explicit dependencies and small functions. Avoid mutable module-global state for per-journey or per-player data. Defold engine calls belong in adapters or thin scripts.
- Keep generation, progression and protocol validation testable without a running engine. Use integer/grid coordinates for layout data and stable IDs; do not serialize Defold userdata or URLs.
- Never make client messages authoritative for rewards, ownership, physics or persistent progression. Validate sender, journey, session, schema, limits and permissions before mutation.
- Keep journey state isolated by ID. Do not silently merge saves, overwrite newer revisions, migrate data destructively or conflate player profile with journey identity.
- Use a fixed, versioned PRNG and canonical ordering; avoid `math.random()` and `pairs()` order for canonical layout generation.
- Do not add libraries, cloud services, native extensions, monetization, accounts or complex frameworks without a documented need and owner approval. Do not claim device performance without measurements.
- Keep commits small. Add tests for new behavior and regressions. Run tests that are available; report commands actually run and untested paths. Update docs and decision records when contracts change.
- Do not copy Nintendo assets, characters, interface or branding. Use original or licensed assets and track provenance.
- First deliverable: two phones can solve one cooperative room. Do not build an entire content pipeline or backend before that works.
