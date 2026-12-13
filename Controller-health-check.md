# Controller health check

*View → Controller health check…*, *Help → Controller health check…*, or **F4**. It finds problems with your
controls and their USB connections, in plain language, with what to do about each one.

![Controller health check](https://raw.githubusercontent.com/wiki/QROACHATHOME/UCR-Next/images/health-check.png)

## Right now (no input needed)
| Check | Normal | What a problem looks like |
|---|---|---|
| **How often UCR-Next reads your controls** | Every 4 ms (250 times a second) | A longer interval means the PC is too busy or the timer is coarse |
| **USB and game devices** | "Windows reports no problems" | The yellow mark from Device Manager: *Unknown USB Device (Device Descriptor Request Failed)* (code 43), can't start (code 10), no driver (code 28) |
| **Connections since UCR-Next started** | No disconnects | A controller that dropped out, with the time. Usually a loose cable, an unpowered hub or Windows switching off USB power to save energy — the advice says how to turn that off |

Leave UCR-Next running while you play and press **Check again** afterwards to catch dropouts.

## Test your controls (about 30 seconds)
Press **Start the test**, leave everything alone for 4 seconds, then move every stick, pedal, wheel, spinner and
trackball all the way and press every button a few times. Press **Finish** when done.

![The test running](https://raw.githubusercontent.com/wiki/QROACHATHOME/UCR-Next/images/health-check-running.png)

The results, per device:
- **USB report rate** — e.g. *125 Hz — USB adds up to 8 ms* (normal for most arcade encoders) or *1000 Hz — up
  to 1 ms*. Mice, spinners and trackballs only report while moving, so move them quickly.
- **Jitter** while untouched (a worn or dirty potentiometer), with the deadzone that would hide it.
- **Drift** — a stick that rests off centre, with how to recalibrate it.
- **Range** — an axis that doesn't reach its ends.
- **Double presses** — a button released and pressed again within 25 ms: a worn microswitch.
- **Stuck buttons** — pressed the whole time nothing was touched.

**Copy report** puts everything on the clipboard as text, for a support request or a forum post.

## What it can't measure
The total delay from pressing a button to the game reacting needs a camera or special hardware. The USB report
rate and UCR-Next's read rate are the parts that can be measured from the PC.
