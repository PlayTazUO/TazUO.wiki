# Legion Scripting  

TazUO has implemented a scripting engine directly into the client.
 
You can access Legion Scripting by going to `Top menu -> Legion Script` 
<img width="973" height="32" alt="image" src="https://github.com/user-attachments/assets/1c119e9d-d8f7-4b11-ba4c-aa3661adbece" />


## Introduction  

[Legion Scripting setup guide](https://tazuo.org/?q=legion+scripting+setup)

[Legion API](https://tazuo.org/legion/legionapi/)  

[Legion Script Recording](https://tazuo.org/?q=legion+scripting)

[Legion Script Documentation](https://tazuo.org/?q=legion+scripting).  

[Public Script Library](https://github.com/bittiez/PublicLegionScripts) set up here for people to contribute to.  

[ZIP Script Packages](https://tazuo.org/?q=legion+scripting+zip+packages) — bundle a script and its assets into a single `.zip`.

## Running scripts from a hotkey
You can bind a Legion script directly to a hotkey. Right-click the script and choose **Set Hotkey**, then press the key combination you want. The binding is saved per script path and persists globally (across characters), and pressing the key **toggles** that script on and off. See [Hotkeys](https://tazuo.org/?q=tazuo.hotkeys).

You can also drive a script from a [Spell Bar](https://tazuo.org/?q=tazuo.spellbar) **Script** slot, which toggles the script and highlights green while it runs.

The **Script Manager window** remembers its size and position and restores them when reopened.

## Recent API additions

- `API.Virtue("justice")` — the virtue API now supports **justice** in addition to
  honor, sacrifice, and valor.
- `API.OpenQuestLog()` — opens the quest log gump.
- `API.OpenHelp()` — opens the help menu.
- `API.Pathfind(x, y, z, distance, wait, timeout, run)` and
  `API.PathfindEntity(entity, distance, wait, timeout, run)` — a new **run** parameter
  controls whether the character runs (default true) or walks along the path.
- `.IsParalyzed` — a boolean property on mobile objects.
- `API.UpdateCooldown(name, maxValue, currentValue)`, `API.RestartCooldown(name)`,
  `API.DeleteCooldown(name)` and `API.CooldownExists(name)` — manage cooldown bars
  created with `API.CreateCooldownBar`.
- `API.Gumps.CreateGumpTextBox(text, width, height, multiline, fontSize)` — a new
  **fontSize** parameter (default 20) sizes the TTF font of the text input field, and
  `ApiUiTtfTextInputField.FontSize` exposes it as a property.
- `API.ActiveSpells()`, `API.ActiveSpellNames()` and `API.IsSpellActive(spell)` — see
  which toggle spells/moves are currently active (the same ones the spell bar highlights).
- `API.ListRunningScripts()` and `API.IsScriptRunning(path)`. `API.PlayScript`,
  `API.StopScript` and `API.ToggleScript` now match scripts by their path relative to the
  `LegionScripts` folder, so scripts that share a file name are no longer ambiguous.
- `API.ContextMenu(serial, entry)` — a string-based overload that selects a context menu
  entry by its text.
- `SetTooltip(text)`, `SetEntityTooltip(serial)` and `ClearTooltip()` on the base UI
  control, so scripts can attach plain-text or entity-property tooltips to any control.
  Setting a tooltip enables mouse input automatically, and a dedicated
  `SetAcceptMouseInput(enabled)` is also available.
- `Highlight(hue)` on game objects and mobiles — sets a highlight hue (remembering the
  original so it can be restored with `Highlight(None)`); on mobiles it also recolors all
  equipped items.
- `API.GetAllMobiles(graphic, distance, notoriety, sortby)` — a new **sortby** parameter
  (case-insensitive) orders the result by `"Distance"` (default), `"Hits"` (current hits,
  lowest first), or `"MaxHits"`.
- `API.GetSpellsInSpellbook(serial)` — returns the names of all spells in a spellbook,
  given the spellbook's serial.
- `API.Gumps.CreateGumpRenderedMapArea(...)` — builds a rendered area of the world map
  inside a gump (`ApiUiRenderedMapArea`).
- `API.Pause()` — the previous hard 30-second pause limit was removed.
- `API.IsKeyPressed("CTRL+SHIFT+F1")` — returns whether the given key or key combination
  (modifiers + key) is currently held down.

## Screenshots
<img width="449" height="422" alt="image" src="https://github.com/user-attachments/assets/5210a81a-6e15-4c18-bda8-6eebc6c5844c" />

<img width="405" height="606" alt="image" src="https://github.com/user-attachments/assets/0669f261-1d32-4249-8121-6ab3ce973d66" />

<img width="405" height="503" alt="image" src="https://github.com/user-attachments/assets/e7228920-a02b-49b5-a880-b3fc7eaa0632" />

<img width="305" height="405" alt="image" src="https://github.com/user-attachments/assets/b9fd8015-0956-4981-943d-c51e17cb27f3" />


# Bonus, Github Copilot can create scripts for you
1. Head over to the documentation you want to use(Links above)

2. Login to Github  

3. Click this little copilot icon on the file:  
![image](https://github.com/user-attachments/assets/0d40b21f-88ae-41b2-aee0-ffd682db6d98)

4. Ask it to create a script:  
![image](https://github.com/user-attachments/assets/4cb74f1e-3870-4187-89e2-f32a307c0d8d)

# Script Recording:

<img width="404" height="504" alt="image" src="https://github.com/user-attachments/assets/dddaffa1-0def-4723-998b-323909420e6d" />

To start recording a script just hit `Record` Button, once you're recording you will see each action under `Recorded actions`

<img width="346" height="197" alt="image" src="https://github.com/user-attachments/assets/2a194ed0-52ab-4435-b67c-46aa6745eb63" />

You can pause and resume recording under your needs, move up/down or delete actions.

To finish script recording click `Stop` button.

You can choose to copy script or save it directly. Saved scripts will be displayed at Script manager:

<img width="308" height="405" alt="image" src="https://github.com/user-attachments/assets/96e0acd0-b92c-45c4-875b-44385a603199" />