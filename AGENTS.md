# Building a Benny's Hub game

You are helping someone build a switch-accessible game for Benny's Hub (bennyshub.com). Many of the people using this repo have never written code. Explain in plain words, make small changes, and run the game so they can play each change.

Read this file first. Then read `GAME.md` (the design for this game) and, when you need detail, `hub-reference/ACCESSIBILITY.md` (the hub's full rulebook). If this file and the rulebook ever disagree, the rulebook wins.

## The one test

Can the player get from the hub, into this game, through every menu, into play, into pause, into settings, and back to the hub, **alone, with one switch**? If not anywhere along that path, it's a bug, and a worse bug than a crash.

## How switches reach the game

**Only the Hub Scan Manager’s assigned switches control keyboard navigation and play.** This includes menus, dialogs, instructions, naming screens, pause and recovery. Reassigning a switch replaces its default everywhere. Use Scan and Select in directions or read the current button names for both the display and speech.

- Never add a second way to move focus or act with the keyboard. Block Tab and Shift+Tab navigation, arrow movement, letter shortcuts, Escape actions and native button activation through the shared runtime. Never poll gamepads or treat an unassigned key as a switch. Only assigned keys are switches. The four arrow keys, Home, End, Page Up, Page Down, Insert and Delete can be assigned to either role in Settings → Switch buttons. A Down arrow assigned to Scan does exactly what Scan does, including in Auto Scan. It has no built-in direction or focus action. Keep Tab and Shift+Tab reserved. Escape, Backspace and browser Back cancel where offered. Modifier combinations and system shortcuts are not switch assignments.
- Use the shared choice scanner for menus. In game-specific handlers, accept only switch events routed by the shared runtime. It normalizes the assigned switches to Space and Enter for the demo. A prevented default action suppresses browser behavior and does not mean the switch has already been handled.
- Allow ordinary typing only inside actual editable fields. A scanned on-screen keyboard follows the same switch rules as any other menu. Escape and Back may cancel a warning about leaving switch control.
- Scan moves the highlight. Select chooses. Spacebar and Return (Enter) are defaults. A switch that sends a supported keystroke can be reassigned in Hub Settings. A device sending a click can activate a visible control.
- In Step, each Scan moves one choice. In Auto, the highlight moves on its own every 1 to 5 seconds. Select alone must suffice.
- Respect Button timing across the game. When you let go is the default. When you press down acts once immediately. With Hold for shortcuts enabled, a deliberate hold can also scan backward, jump to Keyboard suggestions or pause while aiming where supported. Never repeat a selection on key repeat or release.
- In release mode, Hold and repeat, Hold without repeating and Taps only have different meanings. Hold without repeating keeps single hold shortcuts. Taps only counts one action on release even after a long press. Always provide a way to finish without holding.
- Mouse and touch must work on visible controls too. Avoid dragging and a second activation from a synthetic click.

## Use the hub's shared files. Never copy them into the game.

Mark each player page with `data-switch-only` on the opening `html` element. Load the live files below in order, before any game script registers input. Follow `demo/index.html` when you replace the root placeholder.

```html
<!DOCTYPE html>
<html lang="en" data-switch-only>
<head>
<script src="https://narbehouse.github.io/bennyshub/shared/switch-input.js?v=20261225c"></script>
<script src="https://narbehouse.github.io/bennyshub/shared/switch-runtime.js?v=20270101a"></script>
<script src="https://narbehouse.github.io/bennyshub/shared/aim-pause.js?v=20261225"></script>
<script src="https://narbehouse.github.io/bennyshub/shared/shot.js?v=20261225c"></script>
<script src="https://narbehouse.github.io/bennyshub/shared/safe-audio.js"></script>
<script src="https://narbehouse.github.io/bennyshub/shared/platform.js?v=20261225"></script>
<script src="https://narbehouse.github.io/bennyshub/shared/scan-status-badge.js?v=20261225"></script>
<script src="https://narbehouse.github.io/bennyshub/shared/choice-scan.js?v=20261225c"></script>
<script src="https://narbehouse.github.io/bennyshub/shared/choice-scan-adapter.js?v=20270101a"></script>
<link rel="stylesheet" href="https://narbehouse.github.io/bennyshub/shared/scan-status-badge.css">
<script src="https://narbehouse.github.io/bennyshub/shared/voice-manager.js?v=20261225"></script>
<script src="https://narbehouse.github.io/bennyshub/shared/communication-channel.js"></script>
<script src="https://narbehouse.github.io/bennyshub/shared/communication-speech.js"></script>
<script src="https://narbehouse.github.io/bennyshub/shared/scan-manager.js?v=20261225"></script>
<script src="https://narbehouse.github.io/bennyshub/shared/ios-audio-fix.js"></script>
</head>
```

Use the shared APIs below. The implementation reference is in `hub-reference/ACCESSIBILITY.md`.

| Global | Use it for |
|---|---|
| `NarbeSwitchInput` | Resolve assignments and preferences at render time with `hints()`. Use `menuHint()` and `autoHint()` for visible and spoken guidance. |
| `NarbeScanManager` | Auto Scan, speed, parking, Scan Brake and Wait for Speech. Subscribe to changes. Use `toggleAutoScan()` and refresh from saved state. Turning Auto Scan off requires another activation on the same control. |
| `NarbeChoiceScanAdapter` | The easy way to make a scannable menu: give it items with `id`, `label` and `element`, plus `onHighlight` and `onSelect`. |
| `NarbeVoiceManager` | All speech. `speak(text)`. It owns the voice and TTS on/off; never keep your own copy. |
| `SafeAudio` | Sound effects. `SafeAudio.preload('select')` with no URL gives a built-in sound. Never use the Web Audio API. |
| `NarbeCommunicationSpeech` | Use `help(fallback, message)` for the pause menu’s I Need Help action. |

The files in `hub-reference/` are a **read-only snapshot** for you to read and understand. Never load them from the game and never edit them. The live files above are the real ones.

## Rules every game follows

**Scanning (handled by the shared files if you use the adapter):**
- Ask “If Ben stops pressing, does anything in the game keep happening?” Use a choice scanner for decisions that wait. Keep real-time mechanics separate and suspend controls that no longer own the input.
- Step has a recurring silent blank with no selection. Auto without parking passes it silently. With parking active, fresh menus open parked. Select starts the scan without choosing. Restore stable IDs on redraw or return.
- Entered rows use `enterGroup(context, {wrap:true, backStop:true})`. Keep scanning inside the row. A dashed outline and spoken Back return to the same parent row. Read predicted words in display order. The optional row scanning setting for Games and Tools affects only the Hub catalog.
- Respect the Auto brake and speech timing. The brake uses a dotted outline. Keep the Parked indicator separate. With Wait for Speech, wait for the current label’s completion and one full scan interval. Keep input available.
- The shared Input Sensitivity guard filters bounce at 50, 100, 200 or 300 ms after release. Add no minimum duration or extra delay. Clear held state after blur, cancellation or a mode change.

**Make the game itself scannable:**
- Where you can, the choices are things in the game scene, not just menu buttons. In Benny's Fish Mystery the casting spots on the water light up and get scanned, so the player sees what they're choosing.
- Every switch action also has an on-screen button for touch and mouse. In Benny's Football, the left and right buttons work by touch or with the two switches.

**Independent play:**
- The player gets in and out alone: from the hub, into the game, into pause, and back to the hub.
- Never require a hold. Keep Pause and Exit reachable by tap in every relevant state. Preserve familiar hold controls for players who use them. Use the existing game controls instead of adding a menu for each action.
- Auto Scan must always work: the highlight moves through the choices by itself and one switch picks.

**Choices, not reflexes:**
- Offer an accessible route around timed or precision actions. Automatic charging starts at zero, waits about one second at full power, then falls and repeats. Step by step gives single-tap adjustments. Use existing directional indicators for steering and respect one-switch play.
- Keep each screen to about five or six choices.
- Anything that moves by itself gets a speed setting, defaulted to slow.
- Prefer turn-based and stepwise play. Offer a no-fail mode where it fits.

**Speech:**
- Speak on highlight, on selection, on outcomes and on errors. Short and meaningful.
- Speech never blocks input.

**Looks:**
- High contrast, big targets (64 px or more), a highlight that changes thickness as well as color. Never show state with color alone.

**Players are not children** unless the game is meant for children. Adapt the access, not the dignity.

## The standard shape of a game

Match this. A player who learns one hub game has learned them all.

1. **Main menu:** Play, mode choices, How to Play, Settings, Exit Game.
2. **Settings** (from the main menu and from pause), in this order: Text to Speech, Voice, game-specific options, Auto Scan (`On: One Switch` / `Off: Two Switches`), Scan Speed (1 to 5 s, default 2 s), Sound Effects, Reset Progress (two-step confirm), Back.
3. **Pause** is reachable without holding. Include Continue, I Need Help, Restart, Settings, Main Menu and Exit Game where applicable. Pass a fallback to `NarbeCommunicationSpeech.help(fallback, message)` that returns `NarbeVoiceManager.speak(message, {force:true})` so the request still speaks with menu speech off. See `callForHelp` in the demo.
4. **Basic and Advanced:** Basic is the default and keeps settings few and simple. Advanced adds control.
5. **Save progress** to `localStorage` as it happens.
6. **Exit Game** returns to the hub:

```js
if (window.parent && window.parent !== window) {
  window.parent.postMessage({ action: 'focusBackButton' }, '*');
} else {
  window.location.href = 'https://narbehouse.github.io/bennyshub/';
}
```

7. **Leaving switch control.** Keep instructions inside the game. Audit credit links, websites, editors, new windows, files, pickers and native apps. Warn before every game action that leaves switch control, including links opened by click or tap outside the scan. Keep data and permission confirmations. Show and speak the full warning on opening. Name the destination, say switch scanning stops there and that the player may need help to return. Mark the active dialog with `data-switch-handoff` and remove the attribute on close. Restrict scanning to the dialog with Cancel first and separate explicit confirmation. Back or Escape cancels and restores the previous choice. Intercept the launch when testing a deliberate confirmation.

8. **Offline play.** Every catalog game must work after the library download without an internet connection or Companion. Verify the first offline launch from the Hub as described in PUBLISH.md.

## Design lessons from Ben

- Depth comes from choices with different outcomes, not plain cause and effect alone.
- Balance what the player chooses with what the game plays for them. Early versions of Benny's Baseball auto-played too much.
- Skip team building, stats and tuning dials. Get straight to the game.

## Better visuals

Use existing local libraries and assets when possible. Review dependencies, pin versions and retain licenses. Keep engines, fonts and media local. Use SafeAudio for playback. A graphics-intensive game should inherit Hub quality before rendering and keep controls readable at each quality level.

## The demo and the new game

- `demo/` is NARBE Magic Button. Follow its shared script order, menu, scan-to-pause, help and exit patterns. Leave the demo intact when creating your own game.
- Build the person's new game at the top level of this folder: `index.html`, `css/`, `js/`. Copy what you need from `demo/` (especially `demo/js/input.js`'s scanning approach and the shared-file `<script>` tags in `demo/index.html`) and change the screens, scenes, sounds and names.
- Prepare a separate publishing copy of the new game that leaves out `demo/`. Keep the local demo intact.

## Reference games for bigger ideas

The demo shows the basic wiring. When an idea is bigger, find the closest finished hub game below and read its source on GitHub before planning. Copy its patterns (how choices are scanned, how timing is avoided, how pause and settings work), not its content. All are public. `hub-reference/ACCESSIBILITY.md` section 8 describes how each one plays.

Every game has its own public repo at `https://github.com/NARBEHOUSE/<repo>`, served at `https://narbehouse.github.io/<repo>/`. The hub itself (shared scripts, tools, `ACCESSIBILITY.md`) is https://github.com/NARBEHOUSE/bennyshub.

| Kind of game | Look at | Where |
|---|---|---|
| Cause and effect, one press | NARBE Magic Button, NARBE Build n Bash | repos `magic-button`, `build-n-bash` |
| Board and grid games | Benny's Tic Tac Toe, Connect Four, Battle Boats (row then column) | repos `bennys-tic-tac-toe`, `bennys-connect-four`, `bennys-battle-boats` |
| Card and memory | Benny's Matchy Match | repo `bennys-matchy-match` |
| Quiz and words | Trivia Master, Benny's Word Jumble | repos `trivia-master`, `bennys-word-jumble` |
| Turn-based sports (2D) | Benny's Football (Easy Throw), Benny's Baseball (Pick a Swing) | repos `bennys-football`, `bennys-baseball` |
| 3D sports | Robot Football, Robot Baseball | repos `robot-football`, `robot-baseball` |
| Aiming and shooting | Benny's Basketball Shooter, NARBE Mini Golf, Benny's Bowling | repos `bennys-basketball`, `mini-golf`, `bennys-bowling` |
| Racing and steering | NARBE Racer, Benny's Race Tracks | repos `narbe-racer`, `bennys-race-tracks` |
| Calm exploring in 3D | NARBE Space Explorer, NARBE Build n Ride | repos `space-explorer`, `build-n-ride` |
| 3D scene with scannable spots | Benny's Fish Mystery | repo `bennys-fish-mystery` |
| Creative, no fail | NARBE Color Splash | repo `color-splash` |
| Stories and adventures | NARBE A Maze In Stories, Switch Stories | repos `a-maze-in-stories`, `switch-stories` |
| Management and cooking | Ben's Food Court | repo `bens-food-court` |

Check each game's licence before reusing code. Most are MIT. Ben's Food Court and A Maze In Stories are source-available under their own licence, and their characters, stories, art and voices belong to NARBE, so learn from their code but don't copy their content.

## Setting up the computer

The person may be starting with a fresh computer. To download the kit and run games you'll probably need **Git** (to download from GitHub) and something to run a small local web server, such as **Python** or **Node.js**. If something is missing, explain in one plain sentence what it is and why it's needed, then help install it for their system (Windows, Mac or Linux). If an install or command fails, don't leave them stuck: read the error, explain it simply, and try another way.

## What gets uploaded

When the person shares their game, their new repo gets the game (`index.html`, `css/`, `js/`, any assets) plus `AGENTS.md`, `CLAUDE.md`, `GAME.md` and `LICENSE`, so anyone who edits it later follows the same rules. Leave out `demo/`, `hub-reference/`, `CHECKLIST.md`, `PUBLISH.md` and the README's kit instructions (replace the README with a short one about their game).

## How to work

- The person doesn't need to know anything about switch access or therapy. When an idea would be hard to play with one or two switches (timing, aiming, holding, too many choices), push back kindly: explain the problem in plain words, ask how they'd like it to work, and suggest switch-friendly ways to do it (see `hub-reference/ACCESSIBILITY.md` sections 3, 4 and 9).
- Plan first and show the plan before big changes.
- One change at a time, then run it so the person can play it.
- To run it: start a local web server in this folder (for example `python -m http.server 8000`) and give them `http://localhost:8000` (the new game) or `http://localhost:8000/demo/` (the demo). Opening `index.html` straight from a file won't work.
- Test default and remapped Scan and Select, both timings, Taps only, Auto Scan using Select alone and all options in `CHECKLIST.md`. Unassigned keys and old bindings must leave the highlight, browser focus and game state alone.
- Before publishing, go through `CHECKLIST.md` and check the game against `hub-reference/ACCESSIBILITY.md`.
- Ask before changing how the game plays.

## Keeping the snapshot fresh

Refresh the reference from the approved [Hub source](https://github.com/NARBEHOUSE/bennyshub) when its shared controls change. Record the source revision in `hub-reference/README.md`. Include the rulebook, games.json and the shared modules used by the demo. Keep the demo loading live scripts.
