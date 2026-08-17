# Wiki last-updated marker

This records how far the wiki documentation has been brought up to date, so the next
review can start exactly where this one stopped.

- **Last updated:** 2026-08-16
- **Repository:** PlayTazUO/TazUO
- **Branch reviewed:** `dev` (where PRs merge)
- **Latest commit reviewed:** `bfa030182252bad87da98a9b00b8a94519648b93`
  - `Remove presets for auto skinnig knife id's... (#961)` — 2026-08-16
- **Highest PR number included:** #961

## How to resume next time

Tell the assistant to review everything merged **after** the commit above, e.g.:

> "Update the wiki for PRs merged after `bfa030182` (the commit in wiki/LASTUPDATED.md)."

The assistant should look at commits on `dev` newer than `bfa030182` (or PRs merged after
2026-08-16), decide which introduce user-facing features/options, and update or create
the matching wiki pages. **After finishing, update this file** with the new latest
commit SHA, date, and highest PR number.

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
