# Build a game for Benny’s Hub

Make a game someone can play independently with one or two switches. You can start with an idea and describe it in everyday language. The kit includes a playable example and connects to [Benny’s Hub](https://www.bennyshub.com) for scanning and speech.

Made by NARBE House. Free and open source under the [MIT license](LICENSE).

## Choose your starting point

| Start here | Choose this if… | What you’ll use |
| --- | --- | --- |
| [Claude](#start-with-claude-or-codex) | You already use Claude and want to start with one prompt. | Claude desktop with access to the Code tab |
| [Codex](CODEX-QUICKSTART.md) | You use ChatGPT or want the guided baseball workshop. | ChatGPT desktop with Codex access |
| [Local AI](LOCAL-AI-QUICKSTART.md) | You want to run a downloaded model on your own computer. | Ollama with a compatible model and a coding assistant |

**New to this?** Pick the desktop app you already have access to. You only need one path. Local AI takes more setup. Speed and results vary with the model, your computer’s memory and processor, how much project information fits, and the task you give it.

All three paths let you work on a copy of the game on your computer. A local project folder alone doesn’t tell you where the AI runs. The demo and your game need internet access for the Hub’s shared tools. Publishing is optional.

## Start with Claude or Codex

Create an empty folder called `Games`. Open it in **one** of these apps.

- **Claude** · [Install Claude desktop](https://code.claude.com/docs/en/desktop-quickstart) and sign in. In the **Code** tab, choose **Local → Open folder** and select `Games`.
- **Codex** · [Install ChatGPT desktop](https://learn.chatgpt.com/docs/quickstart) and sign in. Select **Codex**, open `Games` as a local project and start a chat there. For step-by-step setup without Git, use the [Codex workshop guide](CODEX-QUICKSTART.md).

Paste this into the app you chose. Change `my-first-game` to the folder name you want.

```text
Download a fresh copy of https://github.com/NARBEHOUSE/bennyshub-dev
into a new folder here called my-first-game. Leave the original
repository alone. Work inside the new folder. Read AGENTS.md first,
then GAME.md. Explain any missing software and ask before installing.
Start a local web server there, open /demo/ and give me the links
for the demo and my game. Don't edit the demo or publish anything.
```

For future chats, open the new game folder itself so your assistant can find `AGENTS.md`. Then [play the demo](#play-the-demo).

**If the download is blocked**, choose **Code → Download ZIP** on [the starter kit page](https://github.com/NARBEHOUSE/bennyshub-dev). Extract it, open the folder containing `AGENTS.md` in your chosen app and ask it to read the instructions and run the demo. Python 3 or Node.js can serve the game.

**Already using GitHub?** You can also choose **Use this template → Create a new repository**. This copies the whole kit, including the demo. Choose a private working copy if you want to keep drafts private. Open your copy in your connected coding environment or clone it to your computer. Publish only the finished game files when you’re ready.

## Start with local AI

Follow the [local AI guide](LOCAL-AI-QUICKSTART.md) to download a model, connect it to your editor and check where it runs. If your computer struggles, try [brainstorming in local chat](LOCAL-AI-QUICKSTART.md#just-want-to-brainstorm). You can save the design in `GAME.md` and switch tools later.

## Play the demo

Open the **/demo/** link for **NARBE Magic Button**. The address ending in **/** without `demo` is where your own game goes. Use the server links instead of double-clicking `index.html`.

1. With **Auto Scan off**, use **Scan** to move the highlight and **Select** to choose. The defaults are Spacebar and Enter. Try **Fireworks → Magic! → Pause**.
2. In **Settings**, use **Scan to Pause**. Turn **Auto Scan** on. Use **Select alone** to choose Back and play again. If you see **Parked**, press Select once to start scanning. To turn Auto Scan off, choose that option again to confirm.
3. In Benny’s Hub, open **Settings → Switch buttons** to change the keys, choose **When you press down**, or use **Taps only** with release timing. Test the same journey with the new controls. The demo on your own computer uses the settings saved on its own site. To test Hub-wide settings together, serve the game and Hub from the same origin.

Only the assigned switches control keyboard play and menus. After reassigning both switches, try the old keys. They should do nothing. Tab and arrows should never move through choices. Mouse and touch still work. When building your game, copy the demo’s `data-switch-only` attribute and load the shared Hub scripts before game input.

## Build your game

Use these prompts in your chosen coding assistant. Replace the words in brackets. If you’re following the [workshop](CODEX-QUICKSTART.md#3-build-one-round), you can use its example instead.

**1. Brainstorm**

```text
Read AGENTS.md and GAME.md. I want to make [game idea] for someone
who enjoys [interest] and uses [one or two switches]. Ask me one
question at a time. What should the player get to decide?
```

**2. Design**

```text
Fill in GAME.md from our answers. List each screen, the choices
in scan order and what each says aloud. Show how a player can
pause, get help and leave with one switch. Let me review it first.
```

Read [GAME.md](GAME.md). If something needs a fast reaction, decide which part the player should choose and which part the game can handle. In baseball, the player can pick a swing and the game can time the hit.

**3. Build**

```text
Follow AGENTS.md and hub-reference/ACCESSIBILITY.md. Show me a plan
and wait for my approval. Then build the smallest playable round in
the top-level index.html, css/ and js/. Use demo/ as the pattern.
Keep the live Hub scripts in order. Leave demo/ and hub-reference/
unchanged. Run the game and give me the play link. Don't publish.
```

Play a round. Tell your assistant what happened and what you expected. Change one thing at a time.

## Test and share

Play the full journey from opening menu to a round, Pause, I Need Help, Settings, Continue and Exit Game. Try Scan and Select together, then Auto Scan with only Select. Follow [the checklist](CHECKLIST.md) for remapped buttons, tap modes, voice, focus and safe exits.

When you’re ready, [prepare a clean copy and publish on GitHub Pages](CODEX-QUICKSTART.md#5-publish-when-ready). Those steps work with any coding assistant. Keep private information, the demo and starter instructions out of the public copy. Retest the live link. [PUBLISH.md](PUBLISH.md) explains how to share it with NARBE House for review.

## What’s in the kit

| File | What it does |
| --- | --- |
| [AGENTS.md](AGENTS.md) | Gives coding assistants the Hub’s rules and setup instructions. |
| [CLAUDE.md](CLAUDE.md) | Points Claude to the shared instructions and game design. |
| [GAME.md](GAME.md) | Holds your design, including choices and speech. |
| [index.html](index.html) | Starts as a placeholder. Your game goes here. |
| [demo/](demo/) | Contains the playable Magic Button example. |
| [hub-reference/](hub-reference/) | Holds a read-only copy of the rulebook and scripts. Games load the live scripts from the Hub. |

## Questions

Send them through our [Get in Touch form](https://docs.google.com/forms/d/e/1FAIpQLSf2bGKJdF-wUodX1JYJK03Mz3jqXV3y00dCzvaSa7DmvIVVDg/viewform).
