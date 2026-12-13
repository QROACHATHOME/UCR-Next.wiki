# Binding modes

*Advanced mode.* Most bindings are **Direct**: one input to one output. Pick another **Mode** in the binding
details for anything more. Each mode matches a UCR plugin, so imported profiles behave the same.

| Mode | What it does | Example | UCR plugin |
|---|---|---|---|
| **Direct** | One input → one output, optionally only the high or low half of an axis | Stick → Xbox stick; a button → a key | Button/Axis to Button/Axis, Axis Splitter |
| **ButtonsToAxis** | Two buttons → one axis (+1 / −1 / centre) | Gear up / down buttons on a lever axis | Buttons to Axis |
| **StickPair** | Two axes as one stick: circular deadzone, rotation | A stick mounted at an angle | Axes to Axes (Rotation) |
| **StickTrim** | Stick pair plus trim and reset-trim buttons | Flight trim | Axes to Axes (Trim) |
| **AxesRange** | A button while both axes are inside a box | "Stick in the corner" → button | Axes Range to Button |
| **DeltaToAxis** | Mouse / trackball / spinner movement → an axis | Spinner as a steering axis | Delta to Axis |
| **DeltaToButtons** | Movement → a button per direction | Trackball as a D-pad | Delta to Buttons |
| **LongPress** | Short and long press of one button → two outputs | Short = Start, long = menu | Button to Buttons (Long Press) |
| **Increment** | An axis moves the output gradually | Throttle that stays where you leave it | Axis to Axis Increment |
| **AxisMerger** | Two axes → one: average, greatest or sum | Two pedals on one combined axis | Axis Merger |
| **AxisToDelta** | Stick → mouse movement | Aim with a stick in a mouse-only game | Axis to Delta |
| **DefaultValue** | An output axis starts at a value until something moves it | A throttle that starts at idle | Axis Initializer |
| **FpvMix** | Roll and yaw mixed by a camera angle | FPV drones | FPV Angle Mix |
| **ReversibleThrottle** | A throttle drives half an axis; a button flips forward/reverse | Boats, tanks | Reversible Throttle |
| **SetState** | A button (or an axis in a range) switches a named state | A shift button | Button / Axis to Filter |

## States (shift layers)
A **SetState** binding switches a named state such as `shift` on, off, or toggles it. Any binding can be limited
to *Only while states* `shift` (or `!shift` = while it is off) in *More settings*. One button can then do
different things with and without a shift button held, or while a "menu" state is toggled on. Each profile has
its own states, and a binding switched off by a state releases its output instead of freezing it.

## Tip
If a pedal or stick behaves like a button (only full on / full off), open the [Live view](Live-view): it flags
bindings whose output only jumps between two values, which usually means the wrong mode — for example
*Increment* instead of *Direct*.
