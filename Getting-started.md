# Getting started

## 1. Download
From the [Releases](https://github.com/QROACHATHOME/UCR-Next/releases) page:

- **`UCR-Next-<version>-setup.exe`** (recommended) — installs into `C:\Program Files\UCR-Next` with a Start-menu
  shortcut and an uninstaller. It includes the .NET 8 runtime, so no internet is needed. Running a newer Setup
  upgrades in place.
- **`UCR-Next-<version>-win-x64.zip`** (portable) — unzip anywhere and run `UCR-Next.exe`. Use this to
  [install in place of UCR](Importing-from-UCR#install-in-place-of-ucr).

Your profiles and settings live in `%APPDATA%\UCR-Next`, never in the program folder, so upgrading or
uninstalling keeps them.

## 2. Install the drivers you need
Every driver is optional; install only what your games need.

| Driver | Needed for |
|---|---|
| [ViGEmBus](https://github.com/nefarius/ViGEmBus/releases) | Virtual Xbox 360 and DualShock 4 pads (most PC games and emulators) |
| [vJoy](https://github.com/jshafer817/vJoy/releases) | Virtual joysticks with many axes and buttons |
| [Interception](https://github.com/oblitum/Interception/releases) | Blocking the keys of one keyboard only (rarely needed) |

*Help → Driver and device status* shows what is installed.

## 3. Make your first profile with the wizard
*File → New profile with the wizard* (or the wand above the profile list).

**Step 1** — a name, an optional game type, the games and the program it is for, and a sound.

![Wizard step 1](https://raw.githubusercontent.com/wiki/QROACHATHOME/UCR-Next/images/wizard-step1.png)

**Step 2** — what your controls should act as: an **Xbox 360 controller** (most PC games and emulators), or
**keyboard keys** (MAME and older games; starts with MAME's default keys for player 1 or 2).

![Wizard step 2](https://raw.githubusercontent.com/wiki/QROACHATHOME/UCR-Next/images/wizard-step2.png)

**Step 3** — click *Set up all, one after another* and press each control when it is asked for. Skip the ones
you don't have. An arcade stick's direction buttons become a proper stick axis.

![Wizard step 3](https://raw.githubusercontent.com/wiki/QROACHATHOME/UCR-Next/images/wizard-step3.png)

## 4. Turn mapping on
Press **Start mapping** (the big button top left). It turns green: **Mapping ON**. Try your game, or check the
virtual pad in the [Live view](Live-view) (F3) or in Windows' `joy.cpl`.

**Ctrl+Alt+Pause** always stops mapping, from anywhere.

## 5. Save
Changes apply at once so you can try them, but are only written to disk when you press **Save** (Ctrl+S).
**Revert** goes back to what was saved, and **Undo / Redo** (Ctrl+Z / Ctrl+Y) step through your edits.

## Next
- Tune how a stick or pedal reacts: [Bindings and response curves](Bindings-and-response-curves).
- Coming from UCR: [Importing from UCR](Importing-from-UCR).
- A cabinet that should start remapping by itself: [Background, tray and command line](Background-tray-and-command-line).
