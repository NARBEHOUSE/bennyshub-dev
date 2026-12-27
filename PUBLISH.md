# Sharing your game

1. **Save it to GitHub.** Ask your AI assistant: "Upload my game to GitHub." It leaves out the `demo/` folder, so only your game goes up.
2. **Turn on GitHub Pages.** On GitHub, open your game's repo, then Settings > Pages. Under "Branch," pick `main` and `/ (root)`, then Save.
3. **Wait a few minutes,** then open `https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/`.
4. **Play the live link** with default and remapped Scan and Select, then with Auto Scan and Select alone. Check both button timings and play without holds. Go through `CHECKLIST.md` one more time.
5. **Share the link in the NARBE Discord** if you'd like NARBE House to take a look. Your game stays on your own GitHub (keep it public). NARBE House checks that it works with the Benny's Hub core and makes any changes needed before adding it to the hub.

Every game made for the hub stays free and open source.

## For NARBE House: adding a game to the hub

Games hosted under NARBEHOUSE get their own repo, published at `/<repo>/`, and an entry in `apps/games/games.json` in the NARBEHOUSE/bennyshub repo:

```json
{
  "id": "mygame",
  "title": "My Game",
  "description": "One or two short sentences, 120 characters at most.",
  "path": "/my-game/",
  "image": "images/games/mygame.png",
  "genres": ["Interactive"]
}
```

### Offline play after Hub integration

Every catalog game must work without an internet connection or Companion. Keep its engine, modules, fonts, art, sound and levels local. When hosting the game alongside the Hub, use same-origin paths starting with `/bennyshub/` for shared files, including scripts and fonts.

Use the Hub’s current Pages workflow and `.github/publish.cjs` to generate `offline.json` on each release. Include a `sw.js` that imports `/bennyshub/shared/game-offline-sw.js`. Check the inventory, registration and stable ID against the [offline library guide](https://github.com/NARBEHOUSE/bennyshub/blob/main/docs/development/OFFLINE-LIBRARY.md).

1. In a fresh browser profile without Companion, open the Hub before visiting the game. Under **Install, offline, Companion & data**, choose **Download for offline play**.
2. Wait for **Ready offline**, disconnect, restart the Hub and launch the game for the first time from its card. Check controls, a later scene, speech, sound and the return to the Hub.
3. Repeat in the installed app on a phone and computer. Check that **Resume download** recovers from interruption and **Check for updates** picks up a new release. Record anything still unverified.
