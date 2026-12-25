# hub-reference (read-only)

This snapshot comes from the 2026-12-25 web switch update in NARBEHOUSE/bennyshub.

- `ACCESSIBILITY.md`: the hub's full build rules. The authority on anything AGENTS.md doesn't cover.
- `shared/`: shared switch input, scanning, gameplay, speech, sound and settings examples. The demo loads the subset a game needs. The Hub owns the settings panels and code entry.
- `games.json`: the hub's game list, for examples of entries and genres.

**Do not load these files from your game, and do not edit them.** Your game loads the live versions from `https://narbehouse.github.io/bennyshub/shared/`. These copies are here so an AI assistant can read how the shared code works without downloading the whole hub.
