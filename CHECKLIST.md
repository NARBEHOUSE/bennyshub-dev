# Before you share your game

- [ ] Test a Down arrow assignment for Scan and Right arrow for Select. Confirm both twice, reload, then check Step, one-switch Auto Scan, Pause and return. The remaining arrows, Tab and the original Space and Return must stay inactive. Restore the buttons and confirm the arrows become inactive again.

Play the full route from the Hub to the game, into play, through Pause, Help and Settings, and back to the Hub. Put the mouse out of reach for the switch tests.

## Switch controls

- [ ] Every player page has `data-switch-only` on its root `html` element. Shared switch input and runtime load before any game input. The game never polls a controller or installs a second keyboard navigation path.
- [ ] On a menu, a dialog, during play and on pause, try Tab, Shift+Tab, arrows, Escape and unrelated keys. Unassigned keys must leave focus, the scan and gameplay unchanged. Repeat after clicking a button to check that native keyboard activation cannot fire it. Allow typing only in actual text fields and Escape or Back to cancel a handoff warning.
- [ ] Finish with Auto Scan off using only Scan and Select (Space and Enter by default). Repeat with Auto Scan on using only Select.
- [ ] Assign two different buttons. Check that the old keys stop acting as switches and the visible and spoken directions name the new ones. Repeat with one reassigned button in Auto Scan.
- [ ] Try activation on release with all three hold options. Check that taps alone can always complete the game, including Pause and Exit.
- [ ] Try activation on press with shortcuts off and on. Each press acts immediately. Only a supported, enabled shortcut can follow a deliberate hold. Release never chooses again. A fresh press works again after the chosen Input Sensitivity interval.
- [ ] Check bounce filtering on press and release at 50, 100, 200 and 300 ms. Test a quick tap, a held switch, focus loss, a redraw and a mode change. No stuck or doubled actions.
- [ ] Try mouse and touch on visible controls. A switch press cannot also activate a control under the pointer.
- [ ] Test any steering, aiming and charging in one- and two-switch play. Automatic power starts at zero, pauses for about one second at full power, then falls and repeats. Step by step works with single taps. There is a route around precise timing.

## Navigation and speech

- [ ] Step menus begin blank. The blank returns on every loop in both directions and does nothing on Select. Auto with parking off passes silently.
- [ ] With Parking enabled, a fresh Auto menu starts parked. Select resumes without choosing. Check Park when chosen and Auto park after one, two and three loops.
- [ ] With Scan Brake on, Scan pauses immediately and the dotted outline appears. A second tap or the end of a brake hold resumes after a full interval. Try Brake off as well. Preserve each player's controls in multiplayer.
- [ ] Test all scan speeds from one to five seconds. Wait for Speech allows the current label to finish before a full interval begins. Switch input still works during speech.
- [ ] Turning off Auto Scan asks for another selection inline. Try cancelling and confirming. Verify the saved value in both the game and the Hub.
- [ ] Every highlighted choice is spoken when speech is on. Empty or disabled cells are skipped. Redraws keep the same choice.
- [ ] Inside a row, both directions loop through its cells and a dashed, spoken Back stop. Back returns to the same parent row. The Hub Games and Tools scanning option leaves gameplay unchanged.
- [ ] Text and highlights stay legible on small and large screens. Test selected, parked, disabled and paused states. Keep menus short and Basic mode easy to follow.
- [ ] Pause has a working I Need Help action. Settings are reachable from both the main menu and Pause. Reset Progress requires confirmation.

## Returning safely

- [ ] Exit works in the Hub frame and on a direct game link. Keep learning and reference material inside the game.
- [ ] Check every in-game link, credit, editor, file picker, new window and native app, including links reached only by click or tap. Before leaving switch control, the full visible and spoken warning names the destination and explains that scanning stops and help may be needed to return. Preserve permission and data confirmations.
- [ ] Test a mistaken selection. Only the warning scans, Cancel comes first and nothing launches. Cancel, Back and Escape return to the same choice. Test deliberate confirmation separately with the launch intercepted.

## Final checks

- [ ] For Hub integration, follow PUBLISH.md. In a fresh profile, download the library before opening the game. At **Ready offline**, disconnect, reopen the Hub and play from the game card through a later scene and back.

- [ ] Compare the game with AGENTS.md and hub-reference/ACCESSIBILITY.md. Record any untested cases and remaining issues.
- [ ] Have a switch user play through the game and test the published link on the intended device.
