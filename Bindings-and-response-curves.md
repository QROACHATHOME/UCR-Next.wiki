# Bindings and response curves

A binding connects one **input** (a button, axis, key, mouse movement…) to one **output** (an Xbox button or
axis, a vJoy axis, a key, mouse movement…). The list shows each binding's name, input, output and a small
picture of its response. Click a binding to see all of it in the **Binding** panel on the right.

## Adding a binding
1. **+ Binding**.
2. **Bind…** and press or move the control. Push a stick or pedal all the way.
3. Pick the output.

Or use the [wizard](Getting-started#3-make-your-first-profile-with-the-wizard), or add one from the
[Control layout](Control-layout) by clicking a control.

## The response graph
For analog inputs, the details show how the output follows the input — exactly what the engine does.

| Stick (centred axis) | Pedal (full range) |
|---|---|
| ![Stick curve](https://raw.githubusercontent.com/wiki/QROACHATHOME/UCR-Next/images/binding-details-stick.png) | ![Pedal curve](https://raw.githubusercontent.com/wiki/QROACHATHOME/UCR-Next/images/binding-details-pedal.png) |

- The input runs along the bottom, the output up the side. The dashed line is "unchanged".
- Drag the **square handle** to set the **deadzone** (the shaded band, where small movements are ignored).
- Drag the **round handle** to change the **sensitivity**.
- **Click the line** to make your own curve and add a point there; drag points to shape it, right-click to
  remove one (up to 12). The curve never overshoots your points.
- **Presets:** *Straight*, *Precise* (slow near the centre — aiming, steering), *Quick* (reacts strongly to
  small movements), *S-curve*.
- A **dot** follows your control live and shows input → output in %.

**Pedals** (an axis sent to a trigger with *Full range*): the curve runs over the whole travel — left is
released, right is fully pressed — and the deadzone is the start of the press.

Under the graph: **Deadzone**, **Anti-deadzone** (Advanced; for games that add their own deadzone) and
**Invert**. Everything else is under **More settings…** (the **···** on the row).

## More settings
- **Block** (keyboard and mouse inputs): the original key no longer reaches other programs.
- **Toggle** (press for on, press again for off) and **Pulse** (a fixed-length press).
- **Threshold** for an axis driving a button, and pressed/released values for a button driving an axis.
- **Only while states** — see [Binding modes → States](Binding-modes#states-shift-layers).

## Mouse output
For a binding that moves the mouse pointer, the panel also shows how fast it moves on screen — see
[Mouse speed and Windows pointer settings](Mouse-speed-and-Windows-pointer-settings).
