# Background, tray and command line

## Start with Windows
*Settings → Start with Windows (hidden)*, or `ucrnext autostart …`:

- **At logon** — adds `UCR-Next.exe --background --start` to your user's Run key. No admin needed.
- **At logon, as administrator** — a Task Scheduler task with one UAC prompt. Choose this if your games run as
  administrator: Windows doesn't let a normal program send input to an elevated one.

Why not a Windows service? Services run in session 0, which has no access to your keyboard, mouse or desktop, so
they can't read your input or send keys to games.

## Tray
Under *Settings → Tray icon*: show the tray icon, keep running in the tray when the window is closed, and
minimize to the tray instead of the taskbar. *Settings → Start mapping when UCR-Next starts* turns mapping on at
launch.

## Startup options
| Option | Effect |
|---|---|
| `--silent` | Start straight in the tray, never showing the window (also `--background`, `--tray`, `--hidden`) |
| `--start` | Turn mapping on immediately |
| `--no-tray` | No tray icon |
| `--profiles DIR` | Use another profile folder |
| `--settings FILE` | Use another settings file |

Only one instance runs per user; launching it again shows the existing window.

## `ucrnext.exe` — for launchers and scripts
`ucrnext.exe` sits next to `UCR-Next.exe` and talks to the running instance.

```
ucrnext status                 mapping state, active profiles, drivers, devices
ucrnext start | stop | toggle  turn mapping on / off
ucrnext enable <profile>       enable a profile (a unique prefix is enough)
ucrnext disable <profile>      disable a profile
ucrnext solo <profile>         enable only this profile
ucrnext disable-all            switch every profile off
ucrnext game <game> [--start]  enable only the profile(s) listing this game
ucrnext ucr "Parent,Child"     like UCR.exe --profile
ucrnext launch [--silent] [--start]   start UCR-Next if it isn't running
ucrnext quit [--save|--discard]
```

Exit code 0 = OK, 1 = error or UCR-Next not running, 2 = usage error.

**Example — a front end's pre-launch command** (HyperSpin/RocketLauncher, LaunchBox, Playnite…):

```
ucrnext game "Daytona USA" --start
```

This switches on exactly the profile that lists *Daytona USA* under *Games that use this profile*.
