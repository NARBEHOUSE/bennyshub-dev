# Build a Benny’s Hub game with Codex

**NARBE House · University workshop**

*Build for one, extend to many.*

Can a player choose a strategy, play a round, ask for help and leave the game using one switch? That’s the question you’ll test today.

First, play Magic Button. Then build a baseball game where the player chooses **Bunt** or **Swing for the fences**. The player decides how much risk to take. The game times the swing.

**Workshop route** · [Set up](#1-open-the-starter-kit) · [Play the demo](#2-play-magic-button) · [Build](#3-build-one-round) · [Test](#4-test-for-independent-play) · [Publish when ready](#5-publish-when-ready)

[Choose another starting point](README.md#choose-your-starting-point) · [Use a local model](LOCAL-AI-QUICKSTART.md)

## 1. Open the starter kit

Use a computer with sound and a ChatGPT account with Codex access. A keyboard can stand in for switches during development. Stay online. Your game runs locally and loads scanning and voice tools from Benny’s Hub.

1. Open the [OpenAI quickstart](https://learn.chatgpt.com/docs/quickstart). Choose **Desktop**, install the ChatGPT desktop app for your system and sign in. Choose **Codex** in the product selector.
2. In your browser, open [NARBEHOUSE/bennyshub-dev](https://github.com/NARBEHOUSE/bennyshub-dev). Choose **Code → Download ZIP**. Extract the ZIP. Open the extracted folder until you see `AGENTS.md`, `GAME.md`, `index.html` and `demo/` together.
3. Rename **that folder** after your game, for example `bottom-of-the-ninth`. In the desktop app, open it as a **local project** and start a new Codex chat there. If several folders are attached, make the game folder primary under **Edit project**. Codex looks there for project instructions.
4. Paste the prompts one at a time into that chat. Review any install request. If campus restrictions block setup, pair up on a working laptop and take turns designing and testing.

You can start without Git, a GitHub account or an API key. Use a fictional player. Leave names, case notes and private recordings out of prompts and files.

## 2. Play Magic Button

```text
Read AGENTS.md first, then GAME.md. Confirm you see demo/index.html.
Explain the one-switch goal in one sentence. Don't edit anything yet.

Check for Python 3 or another available local web server. If I need
an install, explain why and ask first. Serve this folder only on
127.0.0.1, port 8000 or another free port. Keep it running and give
me clickable links to /demo/ and /. Check both and tell me how to stop it.
Don't upload anything.
```

Open the **/demo/** link from Codex. At port 8000, that’s [NARBE Magic Button](http://localhost:8000/demo/). The [game home page](http://localhost:8000/) says “Your new game goes here” until you build. Double-clicking `index.html` won’t run the kit correctly.

**Try two switches first.** These examples use the defaults. Space scans and Enter selects. Use the assigned keys if they differ. Scanning means moving a highlight through the choices. Use short presses and release each key.

| At this point | What to do | What to expect |
| --- | --- | --- |
| Fresh menu, Auto Scan off | Tap **Space**, then **Enter** | Fireworks highlights, then opens. |
| Fireworks | Tap **Space** to highlight **Magic!**, then **Enter** | You set off the fireworks. |
| Still playing | Tap **Space** until **Pause** highlights, then **Enter** | The pause menu opens without a hold. |
| Paused | Scan to **Main Menu**, select it, then choose **Settings** | You can adjust access before playing again. |

In Settings, check that **Pause** shows **Scan to Pause** and **Speaking** is on. Set **Auto Scan** to **On — One Switch**. Put Space aside. When **Back** highlights, tap **Enter** to choose it. Try Fireworks, Magic! and Pause with Enter alone. If a choice goes by, let it come around again.

**Seeing “Parked”?** Tap Enter once to start scanning. That tap doesn’t choose an item. In manual mode, a blank step is normal. Space moves to the first choice.

## 3. Build one round

Paste one block at a time. Swap in your own idea or use the example as written.

### Interview the designer

```text
Read AGENTS.md and GAME.md. Interview me one question at a time.
My game is Bottom of the Ninth for an adult baseball fan who uses
one switch and needs spoken choices. With a runner on third, choose
a safer bunt or a risky swing. Ask what each outcome should mean.
Keep the decision with the player and automate the timing. If an idea
needs fast reactions or a hold, offer a switch-friendly way to play.
Don't edit files yet.
```

### Agree on the design

```text
Fill in GAME.md only. Include every screen, choices in scan order,
what each says aloud, outcomes, replay and exit. Show how to pause,
change scan speed and resume without losing the turn. Keep Basic
as the default. Aim for five or six choices at most per screen.
Show me the design and wait for my review.
```

Read `GAME.md` together. Ask your partner which outcome would make them try the other strategy next time. If both choices feel the same, revise the design now.

### Review a plan, then build

```text
Read hub-reference/ACCESSIBILITY.md. It takes priority if the kit
instructions disagree. Use demo/index.html and demo/js/input.js as
patterns. Plan the smallest playable round in the top-level index.html,
css/ and js/. List what you'll change and how you'll test it. Stop
before editing so I can review the plan.
```

Once the plan matches your design, send this.

```text
Build the approved plan locally. Replace the root placeholder.
Load the live Hub files in demo/index.html order before game scripts.
Use the shared scan, voice, help and audio tools. Leave demo/ and
hub-reference/ untouched. Never load the reference copies.
Make the scene choices, Pause and Exit Game scannable. Give every
action a touch and mouse control. Follow the kit's menu and settings
rules. Save progress as play unfolds. Run the game, give me the
root link and list what you tested.
Ask before changing gameplay. Do not publish.
```

Open the **root link** (the address ending in `/` without `demo`) for your game. Refresh after each change. Keep **/demo/** handy for comparison.

## 4. Test for independent play

Work in pairs. One person plays. The other records the first place the player needs a hint, an extra key or a click. Let the player set the pace. If they request help, give it and record where it was needed.

| Run | Set up before starting | During the run |
| --- | --- | --- |
| Two switches | Settings → Auto Scan → Off. Choose it again to confirm. | **Scan** moves the highlight. **Select** chooses. |
| One switch | Settings → Auto Scan → On. Pick a comfortable Scan Speed, 1–5 seconds, default 2. | Wait for the highlight. Use **Select alone**. |

**Repeat this route in both modes.** Start at the opening menu with the mouse out of reach. If you need a hold, a timed hit, Escape or a helper to get through, record a bug.

- [ ] Open **How to Play**, go **Back**, visit **Settings** and return. Try every menu and mode. Nested rows should offer a spoken **Back**.
- [ ] Start a round. Before committing to a play, scan to **Pause** and select it without holding. Choose **I Need Help**. Listen for the request and check that the game stays paused. Repeat with regular speech off.
- [ ] From Pause, open **Settings**, change Scan Speed, go **Back** and **Continue**. Confirm the same turn resumes. Pause again, try **Restart**, finish a round and replay with a different strategy.
- [ ] Return to **Main Menu**. Open **Settings → Reset Progress** with test data. One selection must leave progress intact. Cancel, check and go back. Then choose **Exit Game** and verify you reach Benny’s Hub.

**Check the details as you go**

- **Input** · Fresh menus start blank or parked. Test the default release timing and When you press down. Hold Select on an ordinary menu choice and check that a repeat or release cannot trigger the next choice. Try Taps only on release and reassign both switches. Check that the old keys no longer act. Test a game alongside the Hub on the same origin to share those settings.
- **Keyboard** · Only the assigned switches may control menus and play. Try unassigned keys, Tab, Shift+Tab, arrows and Escape before and after clicking a button. Neither focus nor gameplay should change. Preserve typing inside text fields and Escape to cancel handoff warnings. Check that each player page uses `data-switch-only` on its `html` element and loads the shared runtime before game input. Never add gamepad polling.
- **Safe exits** · Keep reference material in the game. For every action that leaves switch control, including links reached by touch or mouse, test a mistaken selection, the full visible and spoken warning, Cancel and return. Intercept deliberate confirmation.
- **Speech** · Listen for highlights, selections, results and errors. You should still be able to act during speech.
- **Display** · Check for high contrast, large targets (at least 64 px) and a highlight that changes thickness as well as color. Test mouse and touch separately on every control.

**Record what happened.** For example, “One switch, 3 seconds, laptop, Chrome. After Pause → Settings → Back, scanning stopped. I expected Continue to come around.” Mark untested devices and routes as pending.

```text
Audit the game against CHECKLIST.md, AGENTS.md and the full
hub-reference/ACCESSIBILITY.md. Separate observed results from code
review and untested items. Start with anything that blocks independent
play. Suggest the smallest fix and wait for my approval.
```

Replace the last line with one observation. Run both tests again after the fix.

```text
Fix only the issue I describe below. Ask first if gameplay must change,
and update GAME.md first for approved design changes. Run it again and
give me the link and exact steps to check the fix.
[Replace this line with what happened.]
```

**Test with a switch user.** Invite a player to use their own setup, finish the route and tell you what they’d change. Keep this check pending until they’ve played. A classroom keyboard run covers only part of it.

**Test the Hub connection.** From the standalone link, check that Exit Game opens the Hub. Once NARBE House integrates the game, test **Hub → game → play → pause → settings → exit → Hub** with one switch. Confirm focus returns to the Hub’s Back control and the player can activate it.

**Test offline play after Hub integration.** Use a clean profile without Companion. Download from the Hub before opening the game. At **Ready offline**, disconnect, reopen the Hub, start the game from its card and play through a later scene. Check the return to the Hub. See [PUBLISH.md](PUBLISH.md) for the full test.

## 5. Publish when ready

Publishing is optional for class. Everyone can read the files in a public repository, including `GAME.md`. Keep Hub games free and open source. Share only assets you have permission to use and distribute.

### Prepare a clean copy

```text
Read PUBLISH.md and the upload rules in AGENTS.md. Create a fresh
publish-ready/ folder inside this project. If it exists, stop and ask.
Copy only index.html, css/, js/, required game assets, AGENTS.md,
CLAUDE.md, GAME.md and LICENSE. Write a short game README.md there
with controls and credits. Exclude demo/, hub-reference/, CHECKLIST.md,
PUBLISH.md, kit instructions, private data, credentials and Git history.
Preserve the originals. Flag anything sensitive in the included files.
Serve /publish-ready/ and verify local assets resolve inside it. Show me
the link and the complete file list. Do not upload, commit or publish.
```

Play that copy. Check the file list and read the public text yourself for personal details. For fixes, edit the working game and prepare a fresh copy.

### Put your game on GitHub Pages

1. Sign in to a free [GitHub account](https://github.com/) and [create a repository](https://github.com/new), a project folder online. Choose your own account, a name like `bottom-of-the-ninth` and **Public**. Leave it empty and choose **Create repository**.
2. Choose **uploading an existing file** on the empty repository page, or **Add file → Upload files**. Drag the **contents** of `publish-ready/` into the browser. Keep subfolders intact. Check that `index.html` sits at the top level beside `README.md`. Leave the ZIP and outer folder on your computer.
3. Enter a short message like “First playable round” and choose **Commit changes** to save the files. Confirm your branch is `main`, or note its name if different.
4. Open **Settings → Pages**. Under **Build and deployment**, select **Deploy from a branch**. Choose `main` (or the branch holding your files), **/ (root)** and **Save**.
5. Allow up to 10 minutes. Under **Settings → Pages**, choose **Visit site**. The play link usually looks like `https://YOUR-USERNAME.github.io/bottom-of-the-ninth/`.
6. Repeat **both switch runs** and [the kit checklist](https://github.com/NARBEHOUSE/bennyshub-dev/blob/main/CHECKLIST.md) on the live link. Check speech and Auto Scan settings again on the new site. If you want NARBE House to review it, share the **play link** in the NARBE Discord. Keep the repository public. NARBE House reviews compatibility before adding games to the Hub.

### If something stalls

- **No local page** · Ask Codex to restart the server in the folder containing `AGENTS.md` and give you the active port. With Python 3 installed, you can also open a terminal in that folder and run `py -m http.server 8000 --bind 127.0.0.1` on Windows or `python3 -m http.server 8000 --bind 127.0.0.1` on macOS or Linux. Stop it with **Ctrl+C**.
- **No scanning or voice** · Check page focus, volume, speech and Auto Scan. Try the demo. Ask Codex to check whether the live files from `narbehouse.github.io` loaded. A campus network may block them.
- **Live page missing or unstyled** · Check the Pages branch, root folder and `index.html`. Ask Codex to check capitalization and relative file paths under your repository name. Check the **Actions** tab for a failed deployment.

---

**Workshop references · Checked December 22, 2026**

- NARBE House · [Starter README](https://github.com/NARBEHOUSE/bennyshub-dev/blob/main/README.md) · [AGENTS.md](https://github.com/NARBEHOUSE/bennyshub-dev/blob/main/AGENTS.md) · [Accessibility rulebook](https://github.com/NARBEHOUSE/bennyshub-dev/blob/main/hub-reference/ACCESSIBILITY.md) · [PUBLISH.md](https://github.com/NARBEHOUSE/bennyshub-dev/blob/main/PUBLISH.md)
- OpenAI · [Desktop setup and Codex selector](https://learn.chatgpt.com/docs/quickstart) · [Local projects and folders](https://learn.chatgpt.com/docs/projects)
- GitHub · [Download a ZIP](https://docs.github.com/en/repositories/working-with-files/using-files/downloading-source-code-archives) · [Upload files](https://docs.github.com/en/repositories/working-with-files/managing-files/adding-a-file-to-a-repository) · [Configure Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
- Python · [Local web server](https://docs.python.org/3/library/http.server.html)
