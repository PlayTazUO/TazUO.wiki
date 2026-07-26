# Wiki last-updated marker

This records how far the wiki documentation has been brought up to date, so the next
review can start exactly where this one stopped.

- **Last updated:** 2026-07-26
- **Repository:** PlayTazUO/TazUO
- **Branch reviewed:** `dev` (where PRs merge)
- **Latest commit reviewed:** `75a9f4c3973bf7a846692b96cff8a2de17673594`
  - `Add private say macro option` — 2026-07-26 (#803)
- **Highest PR number included:** #803 (note: PR numbers aren't strictly chronological —
  e.g. #802, a cooldown-bar bugfix, merged before #801, a feature commit; both are
  included since both are ancestors of the commit above)

## How to resume next time

Tell the assistant to review everything merged **after** the commit above, e.g.:

> "Update the wiki for PRs merged after `75a9f4c3` (the commit in wiki/LASTUPDATED.md)."

The assistant should look at commits on `dev` newer than `75a9f4c3` (or PRs merged after
2026-07-26), decide which introduce user-facing features/options, and update or create
the matching wiki pages. **After finishing, update this file** with the new latest
commit SHA, date, and highest PR number.

## Notes from the 2026-07-26 pass

Pages touched this round: Tooltip-Override.md, Grid-Containers.mdx, Notable-Options.mdx,
Auto-Loot.mdx, Custom-Macros.mdx, Circle-of-transparency.mdx, TazUO.PNG-Replacer.md,
Language-Translations.mdx, Commandline-Arguments.md, TazUO.TTF-Fonts.md, FAQ.mdx,
World-Map.mdx, TazUO.Hotkeys.mdx.

PR #803 (Private Say macro option, landed after the rest of this pass) was folded into
Custom-Macros.mdx directly by hand rather than via the research pass above.

Skipped as pure bugfixes/internal refactors with no user-facing behavior change (still
worth a glance next time in case a fix's description reveals a related option worth
documenting): Ninjitsu spell-bar highlight fix, cooldown bar border flash fix, mouse
hotkey binding fix for the Assistant Macro tab, SQL/JSON settings migrations, pathfinding
house-avoidance tweak, new Myra window reskin (774), MAX_ACTIONS revert, and the various
crash-only fixes already summarized in FAQ.mdx's corruption-recovery note.
