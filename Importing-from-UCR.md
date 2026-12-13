# Importing from UCR

UCR keeps everything in `context.xml`, in the folder where `UCR.exe` is. Use *File → Import → UCR profiles…*,
or `ucrnext import path\to\context.xml`.

- Every UCR profile becomes a UCR-Next profile. Child profiles become "Parent › Child", with the parent's
  mappings.
- Imported profiles start **switched off** (UCR ran one at a time) — turn on the ones you want, or use
  `ucrnext solo` / `ucrnext game`.
- Re-importing the same file updates the bindings and keeps the games, programs and device rules you added.
- An **import report** lists anything that was approximated or skipped.
- All standard plugins and the HidWizards plugins are converted to [binding modes](Binding-modes) with the same
  maths as UCR. Shadow devices become [extra players](Device-slots-and-identical-devices#extra-players-ucrs-shadow-devices).

## Install in place of UCR
Front ends that start `UCR.exe --profile "Parent,Child"` keep working: UCR-Next ships a `UCR.exe` that
understands this, enables only that profile, turns mapping on and stays in the tray.

1. Close UCR.
2. Rename UCR's folder, e.g. `C:\UCR` → `C:\UCR-original`. Nothing in it is changed.
3. Unzip the portable UCR-Next zip into a new folder with the old name (`C:\UCR`). (Setup also works: choose
   `C:\UCR` as the install folder.)
4. Copy `context.xml` from `C:\UCR-original` into `C:\UCR`. The first time a profile is asked for that
   UCR-Next doesn't have, it imports this file once.
5. Test with `C:\UCR\UCR.exe -p "Your profile"`, then `ucrnext status`.

**Roll back:** exit UCR-Next (tray → Exit, or `ucrnext quit`), rename `C:\UCR` away and `C:\UCR-original` back.
UCR-Next's own profiles live in `%APPDATA%\UCR-Next`, so both stay as they were.
