# bennyshub-dev

Everything you need to build a switch-accessible game for [Benny's Hub](https://www.bennyshub.com), and nothing you don't. You never need to download all of Benny's Hub. Your game plugs into the real hub's scanning and voice over the web.

Made by NARBE House. Free and open source (MIT).

## Fastest start: one prompt

Working on your computer with Claude Code (the Claude desktop app's Code tab, or VS Code)? After you've signed up for GitHub and Claude, paste this:

> Make me a new public game repo from the template at https://github.com/NARBEHOUSE/bennyshub-dev, using the GitHub CLI. Help me install and sign in to it if I haven't yet. Name the repo [my-game-name], clone it, open it, then read its AGENTS.md and help me build my game.

## Start a new game by hand

1. On this page, click **Use this template** > **Create a new repository**. Name it after your game (lowercase, with dashes, like `feed-the-monster`) and make it **Public**.
2. Pick how you want to work:
   - **On the web (nothing to install):** connect GitHub to Claude, open Claude Code on the web, and choose your new repo.
   - **On your computer (recommended):** in the Claude desktop app's Code tab, or VS Code with the Claude Code extension, ask Claude to clone your new repo and open the folder.
3. Follow the three prompts below.

"Use this template" gives you your own fresh copy. Changes you make never touch this repo or Benny's Hub.

## The three prompts

**1. Brainstorm**
> Read AGENTS.md. I want a switch game called [name] for [who it's for]. Interview me one question at a time until you could fill in GAME.md.

**2. Design**
> Fill in GAME.md from our answers. List every screen, its choices, and what each one says out loud.

Read GAME.md yourself before the next step. Fixing a sentence now saves an hour of fixing code later.

**3. Build**
> Turn the starter game into the smallest playable version of GAME.md. Plan first and show me the plan. Then run it so I can play.

After that, keep going one change at a time: play it, tell Claude what felt wrong in plain words, repeat.

## Play it

- **On your computer:** ask "Run this so I can play it." Claude starts a small local server and gives you a link like `http://localhost:8000`. (Double-clicking `index.html` won't work.)
- **On the web:** turn on GitHub Pages (see PUBLISH.md) and open your game's link. It takes a few minutes to update after each change.

Use only Space and Enter. Space moves, Enter picks. Then try it with Auto Scan on.

## What's in here

| File | What it is |
|---|---|
| `AGENTS.md` | The rules and wiring your AI assistant follows. Works with Claude, ChatGPT/Codex and other coding assistants. |
| `CLAUDE.md` | Points Claude to AGENTS.md and GAME.md. |
| `GAME.md` | Your game's design. You fill it in with your assistant. |
| `CHECKLIST.md` | Test before you share. |
| `PUBLISH.md` | How to put your game online and send it to us. |
| `index.html`, `css/`, `js/` | The starter game: a copy of NARBE Magic Button, a complete hub game that already follows every rule. You turn it into yours. |
| `hub-reference/` | A read-only snapshot of the hub's rulebook and shared scripts, so your assistant understands what it's plugging into. Not loaded by the game. |

## Questions

Email connect@narbehouse.com.
