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

You can also drive a script from an [Action Bar](https://tazuo.org/?q=action+bars) **Script** slot, which toggles the script and highlights green while it runs.

A macro button created from the Script Manager targets the script's **folder path**, so
same-named scripts in different folders no longer run the wrong one. The `playlscript`,
`stoplscript` and `togglelscript` commands accept the same path (or a bare file name for
older macros).

The **Script Manager window** remembers its size and position and restores them when reopened.
Its menu bar (Menu, Add and the search box) stays pinned at the top; only the script and group
list scrolls.

## Recent API additions

- `API.GetWindowTitle()` and `API.SetWindowTitle(title)` — read and set the game window's title
  bar text. The getter omits the TazUO name/version suffix; passing `None`/`""` restores the
  default title, and the suffix is still appended automatically. If title bar stats are enabled,
  they overwrite a custom title on the next stat update.
- Gump controls now expose `Bounds`, a settable `ApiRect` with `X`, `Y`, `Width` and `Height`,
  plus a matching `GetBounds()`. Reading it takes one main-thread call and assigning it applies
  all four values in a single non-blocking task, instead of four separate property accesses.
- Gump controls also expose `X`, `Y`, `Width`, `Height`, `Alpha`, `Tooltip`, `EntityTooltip`
  and `AcceptMouseInput` as **directly settable properties** (e.g. `label.X = 55`), avoiding the
  returned wrapper on every assignment when building or laying out controls.
- `API.Gumps.AddControlOnDoubleClick(control, callback, leftOnly=True)` — run a callback when a
  control is double-clicked. `leftOnly` restricts it to left-mouse double-clicks.
- `API.Gumps.AddGumpOnMoved(gump, callback)` — run a callback after a gump is dragged to a new
  position. It is debounced, so it fires once the gump settles rather than on every pixel.
- `API.Gumps.CreateGumpExternalImage(...)` — display an image downloaded from a URL
  (`ApiUiExternalUrlImage`). `LoadImageFromUrl(url)` swaps the image after creation. The URL may
  also be an inline `data:` URI (base64 or percent-encoded), so an image can be supplied without
  a web host. The image is cached per source string and the control keeps its configured size
  while loading.
- Modern (NineSlice) gumps expose `GetMinWidth`/`SetMinWidth` and
  `GetMinHeight`/`SetMinHeight`, so the minimum resize size can be read or changed after
  creation. `ApiUiTextBox.MeasuredSize` returns
  the renderer-measured text width (`MeasuredSize.X`) and height (`MeasuredSize.Y`) in pixels.
- `API.RelativeScriptPath` — the running script's path relative to the `LegionScripts` folder,
  including the file name (e.g. `mygroup/MyScript.py`). It uses `/` separators and the same form
  as `ListRunningScripts`, so it can be passed to `PlayScript`, `StopScript`, `ToggleScript` and
  `IsScriptRunning`.
- `API.Profile.SavedMountSerial` — the serial saved by `API.SetMount` and the **Set mount**
  macro, or `0` when none is set. This is a property; it replaces the short-lived
  `GetSavedMountSerial()` method.
- `API.Events.OnMapChanged(callback)` — fires when the current map changes, such as when moving
  to another facet.
- `API.IsKeyPressed` now recognizes **modifier-only** inputs such as `"CTRL"` or `"CTRL+SHIFT"`,
  not just modifier+key combinations.
- `API.VisualEffects` — drive the client's full-screen [Visual Effects](https://tazuo.org/?q=visual+effects)
  system and screen shake from a script: list/read profiles, start a shipped profile by its
  stable `Ids` value, build custom tint/blur/distortion layers, and start/stop shakes. This
  is an advanced API and the whole system ships **off**; scripts cannot turn it on, so
  `Start`/`StartShake` return `0` until the user enables it under Options > Video > Visual
  Effects. Effects are dropped when the script stops or you leave the world, and slots are
  shared across all scripts (`SlotsFree`). It can also start the shipped **Desaturate** look by
  its id, build **saturation** layers with `NewSaturationLayer()` (raise `Saturation` toward 1
  for a partial drain, past 1 to push colour beyond its real value), and set `Swirl` on radial
  blur layers. See the generated `ApiVisualEffects` docs for the full layer/shake API.
- `API.CreateEffect(graphic, type, source, target, hue, ..., duration, speed, fixedDirection, doesExplode, blendMode)`
  — create and display a purely local graphic effect (spell animation, projectile,
  explosion, lightning) in the world. No packet is sent and only you see it. Positions come
  from the source/target serials when given, otherwise from coordinates that default to the
  player's position. `EffectType` selects `Moving`, `Lightning`, `FixedXYZ` or `FixedFrom`,
  and `EffectBlendMode` controls how it is blended.
- `API.Gumps.CreateSlider(width, min, max, value, x, y, showText)` — create a horizontal
  slider control (`ApiUiSlider`) with readable/settable `Value`, `MinValue`/`MaxValue`, and
  an `OnValueChanged(callback)` hook.
- `API.Pathfind`, `API.PathfindEntity` and `API.GetPath` now try the **local pathfinder
  first** and fall back to the **world-map pathfinder** when it cannot find a path, so
  scripts can route long distances like world-map click-to-walk instead of failing.
- `API.RequestTarget` and `API.RequestAnyTarget` can now select a **world map location** when
  positional targeting is enabled on the map. The returned serial is `0` for a location, and
  the chosen coordinates are available through `API.LastTargetPos`.
- `API.Mount` and `API.SetMount` accept a **mount item** serial as well as a creature serial,
  for servers that mount by double-clicking a mount item.
- `API.MoveItemOffset()` and `API.QueueMoveItemOffset()` — an explicit `z` is now a Z offset
  from the player; leaving `z` blank uses the ground/static Z of the destination tile.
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
  which toggle spells/moves are currently active (the same ones action bars highlight).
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
  lowest first), or `"MaxHits"`. It also accepts optional filters, each ignored unless
  supplied: `name` (case-insensitive partial match), `graphics`, `hues`, `minDistance`,
  `isHuman`, `isFemale`, `isGhost` (dead mobiles), `isFriend` (friends list), `poisoned`,
  `paralyzed`, and `hasLineOfSight`; the boolean ones accept `True`/`False` to include or
  exclude.
- `API.TargetRel(xOffset, yOffset, tilesOnly=True)` — targets the topmost visible object
  (entity, static/multi, or land) at a tile offset from the player, resolved the same way
  a click would. With `tilesOnly` true (the default) entities are ignored.
- `Target()` and `TargetRel(xOffset, yOffset, tilesOnly=True)` on entity objects — target
  the entity itself, or a tile relative to its position.
- `API.SetLastTarget(serial=None, x=None, y=None, z=None, graphic=None)` — overrides the
  client's last target. Pass an entity `serial`, or a location (`x`, `y`, `z`) for a land
  tile; include `graphic` to set it as a static instead.
- `API.TargetTileRel(xOffset, yOffset, graphic, tilesOnly=True)` — now targets the highest
  non-land object at the location (instead of the base land tile) and accepts `tilesOnly`
  (default true) to ignore entities.
- `API.GetSpellsInSpellbook(serial)` — returns the names of all spells in a spellbook,
  given the spellbook's serial.
- `API.Gumps.CreateGumpRenderedMapArea(...)` — builds a rendered area of the world map
  inside a gump (`ApiUiRenderedMapArea`).
- `API.Pause()` — the previous hard 30-second pause limit was removed.
- `API.IsKeyPressed("CTRL+SHIFT+F1")` — returns whether the given key or key combination
  (modifiers + key) is currently held down.
- `API.RequestHotkey(prompt, timeout)` — pops up the in-game hotkey capture window and
  returns the chosen key combination as a string (e.g. `"CTRL+SHIFT+F1"`), ready to pass
  straight to `API.OnHotKey()` or `API.IsKeyPressed()`. Only keyboard bindings are
  accepted, and it returns an empty string if the window is cancelled or the timeout
  elapses.
- `ApiItem.GetContainerGump()` — now reliably finds the container window for a **ground**
  item whose overhead name is also showing (previously the name-overhead gump could be
  returned instead of the container window).

## Script warnings

TazUO prints warnings to the journal/chat when a script is likely to misbehave:

- **Unbounded `while` loop** — starting a script that contains `while True`, `while (true)`
  or `while(true)` warns you, because a pure CPU loop never blocks and cannot be
  interrupted by `API.StopScript`. Use `while API.StopRequested:` (Python) or
  `while (API.StopRequested)` (C#) instead.
- **Script did not stop** — if a script ignores the stop request (e.g. it is stuck in a
  loop), it is detached after a short grace period and keeps running in the background.
  It is inert (its API is disposed) and exits when the client closes, but it **cannot be
  restarted** until that background thread exits.
- **Deprecated gump helpers** — the legacy top-level gump methods (`API.CreateGump`,
  `API.CreateGumpButton`, `API.CreateGumpLabel`, `API.AddGump`, `API.AddControlOnClick`,
  and the rest of the `API.Create*` family) are deprecated and will be **removed after
  11-1-26**. Using them now prints a warning. Move to the equivalent `API.Gumps.*`
  methods (e.g. `API.Gumps.CreateGumpButton`).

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

Recorded walking steps now derive their direction from the actual position change, so recording
no longer falls back to north; multi-tile jumps are ignored, and run/walk is recorded from your
character's real movement state.

You can choose to copy script or save it directly. Saved scripts will be displayed at Script manager:

<img width="308" height="405" alt="image" src="https://github.com/user-attachments/assets/96e0acd0-b92c-45c4-875b-44385a603199" />