# Wiki last-updated marker

This records how far the wiki documentation has been brought up to date, so the next
review can start exactly where this one stopped.

- **Last updated:** 2026-12-24
- **Repository:** PlayTazUO/TazUO
- **Branch reviewed:** `dev` (where PRs merge)
- **Latest commit reviewed:** `7214b3a6339daee6f10e5fc1ea207859e9915432`
  - `Add global scale slider to login settings and reset launch arg (#1334)` — 2026-12-24
- **Highest PR number included:** #1334

## How to resume next time

Tell the assistant to review everything merged **after** the commit above, e.g.:

> "Update the wiki for PRs merged after `7214b3a63` (the commit in wiki/LASTUPDATED.md)."

The assistant should look at commits on `dev` newer than `7214b3a63` (or PRs merged after
2026-12-24), decide which introduce user-facing features/options, and update or create
the matching wiki pages. **After finishing, update this file** with the new latest
commit SHA, date, and highest PR number.

## Notes from the 2026-12-24 pass (through #1334, 63 commits)

Pages touched: **House-Customization.mdx (new)**, **Bulletin-Board.mdx (new)**, Home.md,
Grid-Highlighting.mdx, Scavenger.md, Auto-Loot.mdx, Legion-Scripting.md, Grid-Containers.mdx,
Notable-Options.mdx, Options-Window.mdx, Alternate-Paperdoll.mdx, Status-Gump.md,
World-Map.mdx, Map-Files.mdx, Web-Map.mdx, Enhanced-Map.mdx, Custom-Macros.mdx, Hotkeys.mdx,
Custom-Server-Gump-Controls.mdx, Login-And-Character-Select.mdx, Global-Scaling.mdx,
Commandline-Arguments.mdx, Season-Filter.mdx, Tinkerer.mdx, PNG-Replacer.md, FAQ.mdx,
Data-Folder-Guide.mdx.

Covered: **House customization** gained an alternative Myra window (#1304, #1305) with
scrollable category lists, full-size art previews, story/floor visibility controls, roof
placement level, erase/eyedropper tools and a live status bar; both views switch in place, the
choice is remembered per server (#1319), and placement/support fixes from ClassicUO #1957
landed (#1326, plus front-steps persistence #1300, #1303). **Bulletin boards** gained an
alternative Myra window (#1319) with a scrollable message list, read/reply/compose/remove
message windows and per-server view memory. **Grid highlights** gained `$` case-insensitive
regex matching for item names, properties, disqualifying properties and required rarities
(#1252), skill lines as recognized properties, searchable property suggestions, and
`Gargoyles Only` as a default property (#1309); strict matching with extra properties off now
checks minimum values (#1262). **Scavenger** lists are per character with legacy server-wide
lists copied to each character (#1253), and both Scavenger and Auto Loot moved manual entry
into its own dialog, confirm entries that match every item, and made Import from Character a
searchable action-row dropdown (#1259). **Legion** gained graceful script shutdown and
cleanup semantics (#1251, #1264), `NameAndProps` abort on stop (#1263), serial-based entity
wrapper equality (#1257), optional `kr` parameters on equip/clear-hand actions (#1276),
`GetClientGumps` and `GetGumpType` (#1311), and a rebuilt Script Constants Editor with C#
support (#1265). **Options** gained orange `[G]`/`[S]`/`[A]` scope badges (#1313), live reload
of global/server/account settings across running clients (#1307), **Item click padding**
sliders (#1285), a status gump **Stat Locks** button (#1266), and an **Auto Close** column in
the Gump Position Manager (#1273). **World map** gained `Only show players on the same map as
you` and `Hide names outside the map view` (#1308); marker files gained a `.map` legacy-format
conversion button (#1268). **Web map** gained multi-client hosting/joining with takeover and
per-client browser views (#1272, #1278). **EnhancedMap** gained a chat window (#1277), live
connection status in settings plus `[E.M]` on the map (#1287), and panic-mode flash/line plus
`Toggle Self Panic` (#1329). **Macros** gained `Pretarget` / `Clear Pretarget` (#1279) and
`Toggle Self Panic`. **Hotkeys** gained a Screenshots category (`PrintScreen`,
`Ctrl+PrintScreen`) plus mouse-wheel binding support (#1270). **Server gumps** gained
`{hitbox ...}` and `{onclick ...}` commands (#1271), and `textentrylimited` `longtext` /
`longtextlines` up to 4096 characters with no packet-writer 239-char truncation (#1325).
**Status bars** got stat lock buttons and an `Open Buff Gump` tooltip (#1266). **Low contrast
highlighting** now works in original containers and moved to general container options
(#1269); grid containers gained **Sort by Weight** (#1316). **Login/global scaling** gained a
Global scale slider and `-resetglobalscale` / `-reset_global_scale` launch arg (#1334).
**Seasons** support New Legacy seasonal tree art (#1324). **Books** got editing safeguards and
UTF-8 fixes (#1281, #1282, #1325). **Rendering fixes** cover equipment during death animations
and Equipconv corpses (#1274, #1275), whole-corpse hitboxes (#1284), modern paperdoll context
menu (#1317), hues above 3000 (#1312), and gump IDs above `0xFFFF` up to `0x12000` (#1219).

Skipped as internal/bugfix/perf with no dedicated doc change: Myra/FontStashSharp alignment
(#1294), off-main-thread worker queue (#1318), OPL storage refactor (#1320), audio `IsPlaying`
fix for streamed/looped music (#1321), profile folder trailing space/dot crash (#1323), screen
shake light alignment (#1332), and crash/bugfix hardening (#1258 party-chat sender, #1267
spell name formatting, #1280 short gump background clicks, #1283 dragged map pin resend, #1291
SOS gump ID validation, #1299 large container gump sounds, #1302 standard skills group
deletion, and #1317 auto-resync/UltimaLive/SQLite/skills.mul/character-creation fixes).
