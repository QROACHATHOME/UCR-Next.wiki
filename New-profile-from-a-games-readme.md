*File → New profile from a game's readme…* (also when you right-click the profile list)

Many PC ports, recompilations and emulators have fixed keys that are only listed in their readme. Instead of
setting up swaps key by key, paste that list: UCR-Next reads it and builds a profile that makes your arcade
panel send exactly those keys. The text is read on your PC; nothing is sent anywhere.

**Before you start:** set up your panel in the [Control layout](Control-layout) (F2) and link its controls
(*Link all…*). That's how UCR-Next knows which key each button and stick of your panel sends.

## Step 1 — paste the controls

Paste the controls part of the readme (or the whole readme), or click **Open a readme file…**. It understands
lines such as:

| Style | Example |
|---|---|
| player line | `Player 1   Arrow keys = stick, Space or Z = push, 5 = coin` |
| colons | `Fire: Left Ctrl, Jump: Left Alt, Start: 1` |
| one key per line | `F2   TEST switch` |
| dashes | `P2: IJKL = move, U - punch` |
| directions | `Up: W, Down: S, Left: A, Right: D` |

"Arrow keys", "W A S D", "WASD" and "IJKL" are read as a joystick. Combinations like `Alt+Enter` are noted but
can't be one panel button.

## Step 2 — choose the controls to use

![Choosing the controls](https://raw.githubusercontent.com/wiki/QROACHATHOME/UCR-Next/images/readme-wizard-choose.png)

One tick box per line. Operator menus, test switches, fullscreen and screenshot keys start unticked: you usually
don't want them on your panel. The profile is named after the game, and if the readme names the program
(e.g. `chomp.exe`) the profile is only active while that program is in front.

**Game name** is the name your front end (LaunchBox, BigBox…) uses for the game. It goes in the profile's Games
list, and it's how LED-Next finds the game (below). **Platform** is optional: only needed when the same name is on
more than one platform.

## Step 3 — check what each panel control does

![The mapping](https://raw.githubusercontent.com/wiki/QROACHATHOME/UCR-Next/images/readme-wizard-map.png)

- **Sticks** go to the player's joystick, **buttons** in readme order to the player's buttons 1, 2, 3…,
  **coin** and **start** to that player's coin and start.
- **already right** (green): your panel already sends that key.
- **swapped** (blue): your panel's key is blocked and the game's key sent instead.
- **blocked** (red): your panel sends a key the game uses for something else — for example P2's button 2 sends S,
  which is P2's stick down in this game, or P1 start sends 1, which opens the operator menu.
- **left alone**: the game doesn't use that key.

Change any row with its list. Options at the top:

- **Give each alternative key its own button** — "Space or Z = push" fills two buttons (untick for one).
- **Xbox controller per player** — for games that also take a controller: the panel drives a virtual pad per
  player instead.

**Create profile** adds the profile (unsaved, like any new profile) and opens the
[keyboard view](Keyboard-block-and-swap-keys) on it, so you can check or fine-tune it. Press **Save** to keep it.

## Lighting the buttons in LED-Next

If you use [LED-Next](https://github.com/QROACHATHOME/LED-Next) 0.2.4 or later for your button lights, tick **Also light these
buttons in LED-Next** in step 3 (it's ticked for you when LED-Next is running). UCR-Next sends the controls the game
uses, with what each does ("push", "coin"):

- LED-Next keeps them as a template, **UCR-Next: *game name***, in its Games tab.
- When the game name matches **one** game that has **no lights of your own**, LED-Next also lights them for that game:
  buttons red, blue, yellow… in order, start, coin and stick white, with the labels (spoken at launch if you use that).
- No match, several matches, or lights of your own already: only the template is made — apply it to the game in
  LED-Next's Games tab. Its status bar says which happened.
- LED-Next not running: the lights wait in `%LOCALAPPDATA%\LED-Next\inbox` and are picked up when it starts.
- Nothing on the panel changes when they arrive; you see them the next time the game is selected.

Tip: import your panel from LED-Next in the [Control layout](Control-layout) (*Import from LED-Next…*), so both
programs use the same control names.

## Good to know

- Swaps are ordinary *key → key* bindings with *Block* on; they show in the bindings list and can be edited there.
- Keys UCR-Next sends itself always reach the game, so swapping D → A and G → D at the same time works.
- A panel stick wired as a joystick (axes) instead of keys gets half-axis bindings.
- Keys are only blocked while mapping is on and the profile is active.
