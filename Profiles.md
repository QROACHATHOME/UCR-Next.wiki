# Profiles

A profile is a set of bindings for one game, one controller or one job. Unlike UCR, **several profiles can be
active at once**, and each one can switch itself on and off.

![Profiles on the left, bindings in the middle, details on the right](https://raw.githubusercontent.com/wiki/QROACHATHOME/UCR-Next/images/main-window.png)

## The profile list
- The **switch** next to a profile turns it on or off. That applies and is saved at once.
- Under the name: its bindings and groups, which virtual controllers it uses, which programs it waits for and
  how many games it lists.
- The buttons above the list: wizard, new, duplicate, copy, paste, delete (also Ctrl+D, Ctrl+C, Ctrl+V, Del, and
  the right-click menu). Profiles are copied as text, so you can paste one into a message to share it.
- **Group by game type** lists the profiles under a heading per type (Racing, Fighting, Light gun…).
- *File → Export selected profile* and *File → Import → Profile from a file* move profiles between PCs.

## Profile settings
Expand **Profile settings** above the bindings list.

![Profile settings expanded](https://raw.githubusercontent.com/wiki/QROACHATHOME/UCR-Next/images/profile-settings.png)

| Setting | What it does |
|---|---|
| **Game type** | A tag in the list; used by *Group by game type*. Pick one or type your own. |
| **Sound when active** | Played each time the profile becomes active — handy to hear that the right game profile switched on. |
| **Only active while these programs are in front** | e.g. `mame.exe, supermodel.exe`. Empty = active everywhere. *Add running program* picks one. |
| **Games that use this profile** | One per line. A launcher can run `ucrnext game "Daytona USA" --start` to switch to the right profile. |
| **Skip this profile while connected** | e.g. a "pad as steering wheel" profile stays off while your real wheel is plugged in. |
| **Wait until its controllers are connected** | The profile stays off until every controller it reads is plugged in, so a virtual pad never takes player 1 ahead of a real pad that is still missing. |

## Save, Revert, Undo
Edits take effect immediately so you can test them, but are written to disk only when you **Save** (Ctrl+S).
**Revert** returns to the saved profiles. **Undo / Redo** (Ctrl+Z / Ctrl+Y) step through edits, including a
Revert or a deleted profile. Deleted profiles are moved to the `deleted` subfolder of the profiles folder.

## Virtual controllers
Virtual Xbox 360 and DualShock 4 pads are plugged in only while an active profile uses them, in player order,
and unplugged when nothing needs them — even if UCR-Next crashes. No "ghost" controllers are left behind.
