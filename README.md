# bennyshub-dev

Everything you need to build a switch-accessible game for [Benny's Hub](https://www.bennyshub.com), and nothing you don't. You never need to download all of Benny's Hub. Your game plugs into the real hub's scanning and voice over the web.

Made by NARBE House. Free and open source (MIT).

## Fastest start: one prompt

1. Download the Claude desktop app (claude.ai/download) and sign in.
2. Make a new, empty folder on your computer named `Games`. In Claude, open the **Code** tab and pick that folder.
3. Paste this, with your game's name:

> Download a copy of the game starter kit from https://github.com/NARBEHOUSE/bennyshub-dev into a new folder here called [my-game-name]. Help me install anything that's missing. Then open it, read its AGENTS.md, and run the demo game so I can play it.

You build and play on your own computer. Nothing goes online until you choose to share.

**What might get installed.** If your computer doesn't have them yet, Claude will ask to install:
- **Git**, to download the kit from GitHub.
- **Python** (or Node.js), to run your game on your computer so you can play it.
- Later, only if you share your game: the **GitHub CLI**, GitHub's tool for uploading.

Click Allow when Claude asks. If anything goes wrong, tell Claude what happened ("That didn't work, help me fix it") and it will troubleshoot with you.

## When you're ready to share

You'll need a free GitHub account (github.com). Then paste these, one at a time:

> Help me connect you to my GitHub account so you can upload my games. Install anything that's missing.

> Create a new public repo on my GitHub called [my-game-name], upload this game to it (leave out the demo folder), and turn on GitHub Pages. Then give me the link to play it.

Post the link in the NARBE Discord if you'd like NARBE House to take a look.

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
> Build the smallest playable version of GAME.md, using the demo as the pattern. Plan first and show me the plan. Then run it so I can play.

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
| `index.html` | Where your new game goes. Claude builds it here. |
| `demo/` | NARBE Magic Button, a complete hub game that follows every rule. Play it first; Claude uses it as the pattern. It's left out when you upload. |
| `hub-reference/` | A read-only snapshot of the hub's rulebook and shared scripts, so your assistant understands what it's plugging into. Not loaded by the game. |

## Questions

Send them through our [Get in Touch form](https://docs.google.com/forms/d/e/1FAIpQLSf2bGKJdF-wUodX1JYJK03Mz3jqXV3y00dCzvaSa7DmvIVVDg/viewform).
