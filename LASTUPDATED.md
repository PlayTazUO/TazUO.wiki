# Wiki last-updated marker

This records how far the wiki documentation has been brought up to date, so the next
review can start exactly where this one stopped.

- **Last updated:** 2026-11-28
- **Repository:** PlayTazUO/TazUO
- **Branch reviewed:** `dev` (where PRs merge)
- **Latest commit reviewed:** `fedd4c4401e2a76f0824bb84ba64f69504b47ff7`
  - `Add AddControlOnDoubleClick to Legion Gumps API (#1250)` — 2026-11-26
- **Highest PR number included:** #1250

## How to resume next time

Tell the assistant to review everything merged **after** the commit above, e.g.:

> "Update the wiki for PRs merged after `fedd4c440` (the commit in wiki/LASTUPDATED.md)."

The assistant should look at commits on `dev` newer than `fedd4c440` (or PRs merged after
2026-11-26), decide which introduce user-facing features/options, and update or create
the matching wiki pages. **After finishing, update this file** with the new latest
commit SHA, date, and highest PR number.

## Notes from the 2026-11-28 pass (through #1250, 51 commits)

Pages touched: **Options-Window.mdx**, **Tinkerer.mdx**, **Grid-Containers.mdx**,
**Custom-Macros.mdx**, **Journal.md**, **Login-And-Character-Select.mdx**, **Sound-Filter.mdx**,
**Weather.mdx**, **World-Map.mdx**, **Map-Files.mdx**, **Nameplate-options.mdx**,
**Nameplate-Healthbars.mdx**, **Notable-Options.mdx**, **FAQ.mdx**, **Auto-Loot.mdx**,
**Scavenger.md**, **Visual-Effects.mdx**, **Legion-Scripting.md**.

Covered: the **Options window search results** were rewritten (#1216) — results are grouped by
breadcrumb, can host a setting's own control inline (**Inline search results**: Never /
Conservative / Balanced / Aggressive), show which keyword matched when the name doesn't
(**Explain non-obvious matches**), and use Back/Forward plus Clear search. The Tinkerer's Art,
Land and Texture tabs gained **Target** buttons (#1213). The grid container loot icon now opens
the item-selection menu on single click, Alt+Click selects everything and Ctrl+Click toggles
single-click looting (#1211). **UseSkill** macros show skill names from the client data files
(#1212); running macros stop on logout/disconnect and login popups accept Enter (#1204); the
server chat window is a resizable modern Myra window (#1204). The sound filter's recently played
list keeps 30 sounds, newest first, in a scroll pane (#1227). Weather start messages no longer
repeat on server resend, and weather ending on its timer or with a zero-intensity packet counts
as stopped (#1167, #1214). Map markers were made fault-tolerant and format-correct (#1222,
#1223) — UOAM facets, shared Britannia facet, multi-word icons, blank CSV lines, preserved color
columns, uppercase extensions on Linux/macOS, malformed-record and single-file failures; marker
icons sort alphabetically on all platforms (#1208). Servers' maps past the stock map count now
load on first login, and UltimaLive block/static update fixes landed (#1218, #1238).
Nameplates gained **Hovered nameplates follow their mobile** (#1220), the options gump reopens
via hotkey with Stay active (#1158), overheads stack without overlap at any zoom (#1205, #1221),
and the quick heal/cure action gained **Cleanse By Fire** (#1242). Config save conflicts now
summarize the diff, offer **View diff** as an HTML report and keep the disk copy in backups
(#1228); caught crashes return to the login screen (max 3 recoveries per 10 minutes) (#1244);
modern windows no longer resize while dragging an item (#1193). Auto loot/scavenger invalid
regexes are safe and the "Any" graphic sentinel works (#1224, #1225); corpse opens no longer
waste delay (#1247). VFX gained a **Saturation** technique, a **Desaturate** built-in profile,
radial-blur **Swirl**, Reach guidance and `OnMapChanged` (#1195). Legion gained window title
get/set (#1249), settable `Bounds`/`ApiRect` (#1248), direct property setters (#1243),
`AddControlOnDoubleClick` (#1250), `AddGumpOnMoved` (#1229), external URL/data-URI images
(#1236, #1239), gump min-size setters and text box `MeasuredSize` (#1235), `RelativeScriptPath`
(#1240), `Profile.SavedMountSerial` (#1194), modifier-only `IsKeyPressed` (#1207) and the
script recorder direction fix (#1202).

Skipped as internal/bugfix/perf with no documentation change: FNA 26.10 update (#1198), crash
hardening (#1209, #1246), plugin packet-injection data race (#1200), duplicate marker
icon GPU leak (#1199), main-thread queue servicing/API latency (#1241), autoloot performance
(#1230), denied queued move cleanup (#1215), scaled scrollbar position (#1232), effects under
roofs (#1165), scaled mobs packet (#1210), chat message thread safety (#1206), and the
custom-house component press fix (#1245).

## Notes from the 2026-10-26 pass (through #1192, 56 commits)

Pages touched: **Enhanced-Map.mdx (new)**, Action-Bars.mdx, Grid-Containers.mdx,
Macro-Button-Editor.md, XML-Gumps.md, Durability-Gump.md, Graphics-Filter.mdx,
Spell-Indicators.md, Custom-Macros.mdx, Legion-Scripting.md, Visual-Effects.mdx,
World-Map.mdx, Journal.md, Follow-mode.md, Trade-Gump.mdx, Weather.mdx, Ingame-tools.mdx,
Notable-Options.mdx, Options-Window.mdx, Data-Folder-Guide.mdx, Home.md.

Covered: new **EnhancedMap** integration (#1148) — per-profile connection settings
(Options > Misc > EnhancedMap settings), shared player positions on the world map with
optional HP/stamina/mana bars, in-world alert overlay, right-click **Send Alert** presets
and custom labels, chat/server messages prefixed `[EnhancedMap]`. The **Macro Button
Editor** was rewritten as a Myra window (#1131): separate Inactive/Active labels, label
hue/opacity, button hue, graphics (number or gump-name search), scale, live preview,
Reset/Save/Close semantics; the old Hide-label flag migrates. The new in-game **XML Gump
Editor** (#1155) — opened with `xmleditor`, Top bar > More > Tools, or the Xml Gumps menu —
adds element list/add/copy/delete/reorder, draggable preview canvas with arrow-key nudge,
property panel with hue/graphic pickers, clipboard import/export, save/save-as, and a help
button for text placeholders. XML gump HP bars gained **paralyzed** support (`hue_paralyzed`,
`image_foreground_paralyzed`, default hue 49) (#1176). Myra windows gained per-window
**help buttons** (#1149). The **durability tracker** now works for any mobile whose paperdoll is open, with
the tooltip pattern customizable through `durability_regex` (#1145). **NetStats** shows
average `(last)` ping and total packets, falls back to ICMP when the protocol ping goes
unanswered, disables pinging as `Ping: N/A` if ICMP also fails, and climbs during a stall
rather than freezing (#1135, #1141, #1150); the **Profiler** gained sortable columns
(#1141). Action bars gained a per-bar **Hide label** toggle that collapses the header
(#1135). **Begin spell indicator on cast** (off by default) starts indicators on the cast
packet instead of power words (#1186). Graphic replacement filters gained a per-entry
**Enabled** checkbox (#1185). Grid containers: `$`-prefixed **regex search** (#1187),
classic-style **second art for stacks** (#1174), and closing another mobile's container
closes its inner containers (#1175). Mount/Toggle mount/Set mount accept **mount items**
(#1188). Script manager macro buttons target the script's **relative path** (#1182).
Legion: **`API.VisualEffects`** VFX/shake API (#1179); `API.CreateEffect`, `API.Gumps.CreateSlider`,
and corrected `MoveItemOffset`/`QueueMoveItemOffset` z handling (#1151); local-first
**world-map pathfinding fallback** for `Pathfind`/`PathfindEntity`/`GetPath` (#1181, #1189);
world-map locations for `RequestTarget`/`RequestAnyTarget` via `API.LastTargetPos` (#1190).
Trade gold/platinum offers are capped by **combined wealth** (#1166). Journal no longer
steals keyboard focus and only auto-scrolls at the bottom (#1180, #1153). Keyboard
movement cancels auto follow (#1154). **Lightning flash** option under Video > Lighting
(#1177), with weather surviving a denied step (#1178). Non-movable server gumps always
open at the server's position and are no longer pinned by the position manager (#1173).
Data-Folder-Guide now notes the XML editor produces normal `Data/XmlGumps/*.xml` files.

Skipped as internal/bugfix/perf with no documentation change: crash/hardening fixes
(#1137, #1142, #1183, #1184, #1191), Myra wheel-scroll replay fix (#1192), server-cadence
movement smoothing (#1136), health-bar layout refresh (#1152), sitting-weapon art (#1162),
death/attack/fly/ghost animation and light-cap fixes (#1159, #1168, #1170, #1171, #1172),
the ghost always-run fix (#1169), season-packet and background music-volume fixes
(#1160, #1161), statics/tiledata fixes (#1163, #1164), and the double-click pathfinding
fix (#1140).

## Notes from the 2026-10-08 pass (through #1134, 46 commits in 5 batches)

Pages touched: **Action-Bars.mdx (new)**, SpellBar.md (now a removal stub),
Counter-bar.mdx, Hotkeys.mdx, Home.md, Journal.md, Login-And-Character-Select.mdx,
Status-Gump.md, Buff-Bars.mdx, Grid-Highlighting.mdx, Grid-Containers.mdx,
Nameplate-options.mdx, Scavenger.md, Custom-Macros.mdx, Commandline-Arguments.mdx,
World-Map.mdx, Tooltip-Override.mdx (no direct edit; behavior noted in Notable-Options),
PNG-Replacer.md, Data-Folder-Guide.mdx, Packet-Logger.md, Spell-Indicators.md,
Health-Bar-Collector.mdx, Auto-Bandage.md, Notable-Options.mdx, Options-Window.mdx.

Covered: the new **Action Bars** replacing spell bars and improving counter bars — any
number of named bars, each with rows/columns, cells (spell/macro/ability/skill/script/
dress agent or item counter), and per-cell hotkeys; **Set Rows / Set Columns** in the Size
submenu and cells keeping their position on column changes (#1086, #1102); convert a
counter bar via `Options -> Counters -> Convert to Action Bar`; the **spell bar system was
removed entirely** (gump, manager, presets, Assistant tab, row macros, `SpellBar.json`)
(#1134). Chat: **Show server prompts in a popup window** and **System chat message width**
under Chat > Speech (#1083, #1110). Login screen options menu gained **Log History**
(#1084). **Swap equipped items on paperdoll drop** (global, on) + per-server **Use KR
equip packet for swaps** (0xEC) (#1095, #1097). Quick heal/cure buttons gained a **Quick
heal action / Quick cure action** selector that can use **Bandage** (#1096). **Auto unequip
for spells / potions** split (#1112). Grid highlights now support **multiple matching
rules** with a colored **Matched Rules:** tooltip legend (#1098); list rows show full item
names; select-by-name renders HTML; custom container names show in tooltips (#1099, #1100,
#1119). Improved buff bar uses TrueType fonts (Options > Chat > Fonts > Buff bar) (#1103). Spell
cursor indicator persists through the cursor round-trip and no longer needs
Show Range During Cast (#1104). **Toggle Scavenging** macro + state messages on Toggle
Auto Loot/Scavenging (#1105). `-debug` shows a cursor-following debug overlay (#1106).
Save-conflict prompt lists differing settings (#1108). Last-attack health bars gained
**Stack health bars** + **Anchor health bars** (#1111). Tooltips flip near screen edges
(#1118). **Warmode** nameplate filter (#1129). `API.RequestHotkey`, `GetContainerGump`
ground-item fix (#1088, #1127). Loose `Art/Statics`, `Art/Land`, `Gumps`, `Sounds` and
`Clilocs.txt` overrides; external image loader gained `ExternalImages/land/` (#1107,
#1132). Doc/status updates: compact horizontal status bar restyle (#1089), tooltip
override malformed-format safety is internal-only. World Map **Show resurrection
waypoints** (#1133). Relative `-uopath` resolves against the install dir (#1124).
`old-options-window`/`optlink` and the legacy options gump removed; profiler per-packet
timing and richer packet-log headers (#1112, #1134). Stale `SpellBar.json` references
removed from Data-Folder-Guide (replaced with `hotkeys.json`).

Skipped as internal/bugfix/perf: crash fixes (#1090, #1101, #1092, #1113), Chivalry spell
overhead formatting fix (#1094), custom house load freeze (#1117), statics popping
(#1120), land season regression (#1121), light culling (#1125), malformed server gumps
(#1126), server gump handling/instant outbound sends/animation BWT + art budget
(#1114, #1115, #1116, #1128), macOS Dock icon (#1109), relative exe-path and
UO-inside-install warning fixes (#1130 + unnumbered exe-path fix), and the CUO upstream
rider-height/verdata/map-patch pieces of #1107.

## Notes from the 2026-09-15 pass (through #1082, 39 commits in 4 batches)

Pages touched: Item-Database.mdx, Journal.md, Legion-Scripting.md,
Notable-Options.mdx, World-Map.mdx, Nameplate-options.mdx, Visual-Effects.mdx,
Multi-Move.md, Commandline-Arguments.mdx, Scavenger.md, Anonymous-Metrics.mdx,
Counter-bar.mdx, Health-Bar-Collector.mdx, FAQ.mdx, Managed-Zlib.md.

Covered: Item Database auto-prune at startup (120 days, #1042); own messages now
classified into Global Chat tabs (#1035); Legion warnings for unbounded `while` loops and
scripts that fail to stop (run as inert "zombies" and can't be restarted until they exit)
(#1041), plus deprecation warnings on the legacy top-level `API.CreateGump*`/`API.AddGump`
family (removed after 11-1-26; use `API.Gumps.*`) (#1043); auto-close doors close flanking
diagonal doors before stepping (#1037); a per-server **Don't reopen corpses that have
already been opened** option (#1049); world map always-show-markers now shows name labels
at all zooms (#1059); nameplate modifier-only profile hotkeys + keyboard-only validation
(#1060); world map always-show, saved/built-in nameplate presets (#1062); Legion
`API.GetAllMobiles` filters and `API.TargetRel`/entity `Target`/`TargetRel`/`TargetTileRel`
tilesOnly (#1063, #1072); Visual Effects **Object used** trigger and multi-value Sound
played / Buff changed triggers (#1051); grid container **Multi Move** context sub-menu
(Select all / by layer / by graphic / by name) (#1065); mount-not-found now prompts to set
a new mount (#1068); `ForceDriver = 4` for DirectX 11 (#1067); `API.SetLastTarget` (#1076);
world map max zoom raised to 10x (#1077); Scavenger **Skip locked-down items** option and
the **Send crash reports** opt-out under Options > Misc with anonymous `Data/installid`
(#1079); counter bar hotkey shown atop cell tooltips (#1081); healthbar collector is
resizable (width+height) and anchorable (#1080); a prompt to choose which copy to keep
when a shared config file changes on disk (#1078); and native zlib removed entirely —
managed zlib is always used, and the **Use a managed zLib** option + `-zlib` arg are gone
(#1074).

Skipped as internal/bugfix/perf: PR build action version handling (#1040), mouse handling
perf (#1044), crash fixes and Legion null hardening (#1045, #1053, #1058, #1059 code),
plugin keyup key codes (#1046), settings migrations of season filters / web map / last
equipment / auto stat lock to JSON (#1048), launch-arg exception catching (#1050), health
indicator threshold percent fix (#1052), cooldown message target filter (#1057),
city-selection gump clilocs (#1061), nameplate crash fix (#1064), autoloot queue refactor
(#1047), iscasting clearing (#1073), Legion help message wording (#1071), grid locked-slot
double-stack fix (#1082), and the blank `-zlib`-adjacent help changes.

---

This completes the full catch-up pass from `bfa030182` (through `f39bf5585`, 77 commits
in 8 batches). All wiki pages touched across the whole pass:
Notable-Options.mdx, TazUO.Journal.md, Tooltip-Override.mdx, Visual-Effects.mdx,
Tinkerer.mdx, Auto-Loot.mdx, Circle-of-transparency.mdx, Login-And-Character-Select.mdx,
TazUO.Status-Gump.md, Global-Scaling.mdx, TazUO.Scavenger.md (rewritten),
Legion-Scripting.md, World-Map.mdx, Grid-Highlighting.mdx.