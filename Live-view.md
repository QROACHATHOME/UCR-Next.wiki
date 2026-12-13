# Live view

*View → Live view…*, **F3**, or the **Live view** button next to the mapping switch. It shows what the active
profiles are doing right now, so you don't need Windows' game controller panel to check a binding.

![Live view](https://raw.githubusercontent.com/wiki/QROACHATHOME/UCR-Next/images/live-view.png)

## Virtual controllers (what games see)
Each Xbox 360 pad and DualShock 4 that UCR-Next has plugged in is drawn with moving sticks, filling triggers and
buttons that light up. Each vJoy device shows its axes as bars plus the buttons and POV hats held. Keys and mouse
buttons held by bindings are listed at the top.

## Active bindings: input → output
Every binding of the active profiles, as an input bar and an output bar: centred bars for sticks, filling bars
for triggers and pedals, lamps for buttons. Bindings switched off by a state are dimmed; a missing device says
*input not available*. **Only show bindings that moved** hides the rest.

## On/off check
While you move an analog control, the row says **✓ analog** if the output follows smoothly, or **⚠ on/off only**
if the input goes through many positions but the output only jumps between two values. That is a pedal or stick
that has become digital — for example a button mode, the *Increment* mode or a very high sensitivity. **Reset the
on/off checks** starts over after you change a setting.

## When a profile turns on
While the UCR-Next window is in front, the live view can open by itself when a profile becomes active
(*Settings → When a profile turns on → Open the live view*). With that off, a banner says which profile switched
on, with a *Show live view* button. Neither ever appears over a game.

The engine only records these values while the live view is open, so it costs nothing otherwise.
