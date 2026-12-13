# Control layout

*View → Control layout…* or **F2**. Your controls as they really look — an arcade panel, a racing or flight
cabinet, or a game controller — for linking and checking them at the cabinet.

![A 2-player arcade panel with player 1's joystick selected](https://raw.githubusercontent.com/wiki/QROACHATHOME/UCR-Next/images/control-layout-arcade.png)

## Start from a template
**Start from…** gives you a ready-made layout to adjust: *Xbox controller*, *2-player arcade panel* (with or
without trackball and spinner), *4-player arcade panel*, *Racing cabinet* or *Flight stick and throttle*.

![The racing cabinet template](https://raw.githubusercontent.com/wiki/QROACHATHOME/UCR-Next/images/control-layout-racing.png)

Or **Import from LED-Next…**: it reads LED-Next's `cabinet.json` — every control with its id (`P1_B1`,
`P2_START`…), label, player, position and the panel photo — so you don't draw your panel twice.

## Build and arrange
- **Add ▾**: button, start, coin, joystick (8-way or 4-way gate), analog stick, trackball, spinner, pedal or
  lever, wheel.
- Drag to move, arrow keys to nudge (Shift = 10×), drag the small square to resize, Tab to step through controls.
- Ctrl+C / Ctrl+V / Ctrl+D, Ctrl+Z / Ctrl+Y undo, Esc to deselect.
- **Set photo…** puts a photo of your panel behind the controls; **Photo opacity** fades it.

## Link each control
Select a control and press **Link…**, then press it on the real panel. **Link all…** goes through every control
that isn't linked yet, player by player. A joystick asks for each direction, a pedal to be pressed all the way,
a wheel to be turned, a spinner for one turn (so two identical spinners are told apart). Controls that aren't
linked yet have a **dashed orange ring**.

Sticks, pedals and wheels are **calibrated** after linking: move them through their whole range so the drawing
follows them exactly. It also tells you if a pedal doesn't reach its end. Calibration only affects the drawing.

## See it live
Buttons light up white while you press them; sticks, pedals and wheels move with the real ones. A miswired or
wrongly linked control shows at once.

## See and change what each control does
Pick a **profile** at the top. Every linked control is labelled with what it does in that profile (`A`,
`LeftX`, `Z`…). Select a control to change its output, or press **Add binding** if it does nothing yet.
Double-click opens the binding's settings; Ctrl+S saves the profiles.

Moving or linking controls never changes your bindings. The layout is saved as `panel.json` in
`%APPDATA%\UCR-Next` after every change.
