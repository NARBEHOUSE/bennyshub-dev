# hub-reference (read-only)

A snapshot of Benny's Hub's rulebook and shared scripts, copied from NARBEHOUSE/bennyshub on 2026-12-19, commit 92789bb. The 2026-12-26 documentation update covers switch warnings, Companion 1.2.1 and offline play. The shared code is unchanged.

- `ACCESSIBILITY.md`: the hub's full build rules. The authority on anything AGENTS.md doesn't cover.
- `shared/`: the scanning, voice and sound scripts every hub game uses.
- `games.json`: examples of game entries and genres from this snapshot, with obsolete offline exclusions removed. See the [current Hub catalog](https://github.com/NARBEHOUSE/bennyshub/blob/main/apps/games/games.json) for the full list.

**Do not load these files from your game, and do not edit them.** Your game loads the live versions from `https://narbehouse.github.io/bennyshub/shared/`. These copies are here so an AI assistant can read how the shared code works without downloading the whole hub.
