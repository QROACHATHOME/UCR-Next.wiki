# Troubleshooting

**Start with the [Controller health check](Controller-health-check) (F4)** — it finds USB problems,
disconnects, jitter, drift and worn switches, and *Copy report* gives you text to paste into an issue.

| Problem | What to check |
|---|---|
| The game doesn't see a controller | Is mapping on (green)? Is the profile switched on, and is its program in front? *Help → Driver and device status* — is ViGEmBus installed? Check the pad in the [Live view](Live-view) or `joy.cpl`. |
| Keys don't reach a game that runs as administrator | Start UCR-Next as administrator too: *Settings → Start with Windows → as administrator*. |
| A pedal or stick acts like a button | The [Live view](Live-view) shows *⚠ on/off only*. Check the binding's mode (use *Direct*) and sensitivity. |
| A pedal doesn't reach 100 % | Calibrate it in the [Control layout](Control-layout); the health check reports the range. Stretch it with the binding's curve. |
| A stick drifts | Raise its deadzone in the [binding details](Bindings-and-response-curves); the health check suggests a value. |
| Two identical spinners swapped | See [Device slots and identical devices](Device-slots-and-identical-devices). Keep devices without a serial number in the same USB ports. |
| The mouse moves at a different speed on another PC | Windows' pointer settings — see [Mouse speed](Mouse-speed-and-Windows-pointer-settings). |
| A profile doesn't turn on | Its *Profile settings*: a program it waits for, a device that makes it skip, or *Wait until its controllers are connected*. `ucrnext status` says why. |
| "Any keyboard" keys don't work while UCR-Next is in front | A Windows limitation; they work in games and other programs. |
| A controller shows up twice | Third-party Xbox pads appear as XInput and DirectInput; bind the XInput one. |
| Something is stuck | **Ctrl+Alt+Pause** stops mapping and releases everything. |

## Reporting a problem
Open an [issue](https://github.com/QROACHATHOME/UCR-Next/issues) with:
- the health check's **Copy report**,
- the output of `ucrnext status`,
- for a binding problem, `%LOCALAPPDATA%\UCR-Next\bind-debug.log`.
