# Sharing your game

1. **Save it to GitHub.** Ask your AI assistant: "Commit and push my changes." (If you built on the web, it's already there.)
2. **Turn on GitHub Pages.** On GitHub, open your game's repo, then Settings > Pages. Under "Branch," pick `main` and `/ (root)`, then Save.
3. **Wait a few minutes,** then open `https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/`.
4. **Play the live link** with Space and Enter only. Go through `CHECKLIST.md` one more time.
5. **Send the link to NARBE House** at connect@narbehouse.com so it can be added to Benny's Hub and SwitchedGames.

Every game made for the hub stays free and open source.

## For NARBE House: adding a game to the hub

Games hosted under NARBEHOUSE get an entry in `bennyshub/apps/games/games.json`:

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
