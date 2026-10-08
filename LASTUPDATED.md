# Wiki last-updated marker

This records how far the wiki documentation has been brought up to date, so the next
review can start exactly where this one stopped.

- **Last updated:** 2026-10-08
- **Repository:** PlayTazUO/TazUO
- **Branch reviewed:** `dev` (where PRs merge)
- **Latest commit reviewed:** `5a8486f99beb9984d4c9426c111a36f66b8fe75c`
  - `Stale cleanup (#1134)` — 2026-10-08
- **Highest PR number included:** #1134

## How to resume next time

Tell the assistant to review everything merged **after** the commit above, e.g.:

> "Update the wiki for PRs merged after `5a8486f99` (the commit in wiki/LASTUPDATED.md)."

The assistant should look at commits on `dev` newer than `5a8486f99` (or PRs merged after
2026-10-08), decide which introduce user-facing features/options, and update or create
the matching wiki pages. **After finishing, update this file** with the new latest
commit SHA, date, and highest PR number.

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

## Notes from the 2026-08-16 pass

Pages touched this round: Visual-Effects.mdx (new), Auto-Bandage.md,
Notable-Options.mdx, Login-And-Character-Select.mdx, Account-Selector.md,
Legion-Scripting.md, Grid-Containers.mdx, Auto-Loot.mdx, Ingame-tools.mdx,
Nameplate-Healthbars.mdx, Circle-of-transparency.mdx, Data-Folder-Guide.mdx,
TazUO.Treasure-Maps-&-SOS.md, FAQ.mdx, Home.md.

Notable features covered: the new Visual Effects & Overlays system (#958), the Bandage
Agent tab redesign with configurable bandage distance / auto-target type / self-heal
server command (#934, #939, #942, #948), pet health bar heal/cure buttons (#951),
auto-close doors + block walking into closed doors (#919, #951), modern color picker
for dye tubs (#920), the new Global/Server/Account scoped settings and migrations of
WASD movement, single-click-cast, turn delay, circle of transparency, and sound/music
settings (#918, #926, #943), corpse changes (settings moved to Mobiles > Misc, skip
empty corpses removed, loot priority) (#955), corpse grid container position memory
(#945), per-account saved passwords (#924), login music toggle (#956), auto-skinning
knife presets removed (#961), map gump pin coordinates printed (#937), and Legion API
additions (justice virtue, OpenQuestLog, OpenHelp, Pathfind run param, IsParalyzed,
cooldown update/restart/delete/exists, CreateGumpTextBox fontSize) (#898, #912, #938,
#947, #949).

Skipped as pure bugfixes/perf/internal with no user-facing behavior change (still worth
a glance next time): the item-packet burst processing optimization (#960), screenshot
PNG encoding off the main thread (#959), UltimaLive chunk write/save/load improvements,
async cliloc loading (#899), the zlib native fallback and its revert (#902/#904), the
setting-migration bug fix (#957), numpad movement fix (#950), and the various crash-only
fixes (nameplate gump art #901, audio disposal #916, modifier state #915, entity
highlight #914, global-scaled target aura #911, Gump.OnMouseWheel #910, auto-reconnect
buffer #892, "deque is empty" #897, candle flicker #953, and more).

## Notes from the 2026-08-17 pass (batch 1 of 8, through #970)

Pages touched: Notable-Options.mdx, TazUO.Journal.md, Tooltip-Override.mdx.

Covered: door-movement blocking now blocks *all* doors (open or closed) when enabled
(#962/#964), the Journal tab on the top bar got a right-click **Open original journal**
context menu (#963), and the tooltip override config window was rebuilt as a list/detail
Myra window with Add/Delete Selected/move up-down/Delete All (#965).

Skipped as internal/bugfix: named artifact name lists data file (#895/ec01a0839, unused
in code so far), audio crash fix (#967), and version bumps/merges.

## Notes from the 2026-08-31 pass (batch 8 of 8, through #1039)

Pages touched: World-Map.mdx, Grid-Highlighting.mdx, TazUO.Status-Gump.md.

Covered: the World Map gained an **Always show markers at any zoom** context-menu option
(global setting) that renders markers at full visibility on every zoom level (#1033); grid
containers gained **Disable Highlights for This Container** via the container's
right-click context menu (#1032); and two more **status gump styles** were added —
**Modern with progress bars** and **Compact Horizontal** (#1038).

Skipped as internal/bugfix/perf: flaky test fix (#1034), Mobile.Draw step-direction
crash (#1031), extended-stats packet crash (#1036), and mouse events limited to Update()
speed (#1039).

---

This completes the full catch-up pass from `bfa030182` (through `f39bf5585`, 77 commits
in 8 batches). All wiki pages touched across the whole pass:
Notable-Options.mdx, TazUO.Journal.md, Tooltip-Override.mdx, Visual-Effects.mdx,
Tinkerer.mdx, Auto-Loot.mdx, Circle-of-transparency.mdx, Login-And-Character-Select.mdx,
TazUO.Status-Gump.md, Global-Scaling.mdx, TazUO.Scavenger.md (rewritten),
Legion-Scripting.md, World-Map.mdx, Grid-Highlighting.mdx.