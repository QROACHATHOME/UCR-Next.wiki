# Device slots and identical devices

## Identical devices keep their identity
Each joystick, mouse and keyboard gets an id made of its vendor and product number plus a key for that one
physical device, for example `rawmouse:1241:1111@P3A1B2C4D`:

- `@` + the device's **USB serial number**, if it reports one — the same in every USB port.
- `@P…` when there is no serial number (common for spinners and encoders): the key comes from the **USB port**.
  The id stays the same as long as the device stays in that port.

So two identical spinners or sticks no longer swap after a reboot, as they could in UCR. Moving a device without
a serial number to another port makes it show up as a new device; a device slot is the quickest way to point
your bindings at it again.

## Device slots
*Advanced mode → Settings → Device slots and extra players…*

Bindings can read a named **slot** such as "P1 stick" instead of one exact controller, and the slot says which
controller fills it. Replace a stick, or let Windows renumber it, and you change one setting instead of every
binding. A slot also finds its controller by name if its id changed.

Binding a control of a slot's controller uses the slot automatically, and the dialog can switch existing bindings
over to a slot.

## Extra players (UCR's shadow devices)
Give a slot extra controllers for players 2–4. Every binding that reads the slot then also runs for each of them,
driving the next virtual pad or vJoy device (player 2 → Xbox 360 #2), each with its own states. A player's copy
only runs while that controller is connected, so no virtual pad is plugged in for a missing controller.

One profile can then serve four identical pads without four copies of every binding.

## Your names and pictures
In the **Devices** tab, a device lights up when you press something on it. Double-click it to give it your own
name, notes and a picture; they also appear on bindings and in *Group by controller*.
