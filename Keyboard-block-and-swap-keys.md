# Keyboard: block and swap keys

*View → Keyboard: block and swap keys…*, **F5**, or *Profile settings → Block or swap keys on a keyboard…*

For games and emulators whose keys can't be changed, when your arcade panel sends other keys. Pick a profile
at the top, then click a key — or press it on your keyboard or panel, which also shows you which key a panel
button sends — and choose what games get.

![Keyboard view: 5 blocked, 1 swapped for Enter](https://raw.githubusercontent.com/wiki/QROACHATHOME/UCR-Next/images/keyboard.png)

| Choice | What happens | Example |
|---|---|---|
| **Let it through** | The game gets the key (the default) | — |
| **Block it** | The game never gets the key | A panel button sends Tab, which opens MAME's menu |
| **Block it and send this key instead** | The game gets another key; click or press it, or pick it from the list | The panel's 1 should be Enter in a game that only knows Enter |

A swap is a normal binding (*key → key*, with *Block* on), so it also appears in the bindings list.

## Colours
- **Red** — blocked. **Blue** — swapped; the small text shows the key it sends.
- **Green outline** — this profile sends that key (it always gets through, even if the key is blocked).
- **Amber outline** — another binding reads the key (e.g. a key → Xbox button); blocking it doesn't stop that binding.

## Good to know
- Only while the profile is active (its program in front) and mapping is on.
- Applies to keys from any keyboard. To block one keyboard only, use a binding with an Interception input.
- Pause can't be blocked; **Ctrl+Alt+Pause** always stops mapping, even when Ctrl or Alt is blocked.
- Keys aren't blocked while a UCR-Next window is in front — try it in the game or Notepad.
- **Save** keeps the changes; **Undo** in the main window works as for any edit.
