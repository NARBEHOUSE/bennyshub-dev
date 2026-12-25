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
  "onlineOnly": true,
  "image": "images/games/mygame.png",
  "genres": ["Interactive"]
}
```
