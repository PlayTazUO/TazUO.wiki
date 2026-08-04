# Wiki last-updated marker

This records how far the wiki documentation has been brought up to date, so the next
review can start exactly where this one stopped.

- **Last updated:** 2026-08-04
- **Repository:** PlayTazUO/TazUO
- **Branch reviewed:** `dev` (where PRs merge)
- **Latest commit reviewed:** `e0619c3fbbbbe6e2257829e4f274e73a49b8e583`
  - `Update some documentation (#890)` — 2026-08-04
- **Highest PR number included:** #890

## How to resume next time

Tell the assistant to review everything merged **after** the commit above, e.g.:

> "Update the wiki for PRs merged after `e0619c3f` (the commit in wiki/LASTUPDATED.md)."

The assistant should look at commits on `dev` newer than `e0619c3f` (or PRs merged after
2026-08-04), decide which introduce user-facing features/options, and update or create
the matching wiki pages. **After finishing, update this file** with the new latest
commit SHA, date, and highest PR number.

## Notes from the 2026-08-04 pass

Pages touched this round: Post-Processing.mdx, Counter-bar.mdx, Grid-Containers.mdx,
Grid-Highlighting.mdx, Custom-Macros.mdx, Notable-Options.mdx, Alternate-Paperdoll.mdx,
Language-Translations.mdx, Login-And-Character-Select.mdx, DressAgent.mdx,
Legion-Scripting.md, FAQ.mdx, TTF-Fonts.mdx, Auto-Loot.mdx.

Notable features covered: FSR 1.0 post-processing shader (#821), counter bar spell-bar
action parity + per-cell hotkeys + keybind labels + dress-agent actions + scaling toggles
(#812, #844), grid container band system (#795), "Full" low-contrast highlight style
(#850), clipboard grid-highlight import/export (#806), Friend option for Select Nearest
macros (#883), searchable comboboxes/font selectors (#823, #847), screenshot-on-death
(#857), candle flicker lighting (#824), character-creation randomizer (#856), paperdoll
layer tooltips (#882), cliloc-based spell/reagent/circle names (#885), new Legion API
methods (#808-#811, #881), and the Camera Smoothing option removal (#830).

Skipped as pure bugfixes/internal refactors with no user-facing behavior change (still
worth a glance next time in case a fix's description reveals a related option worth
documenting): the many JsonSave/SqliteDatabase save-system conversions, FNA update, plugin
packet drain fix (#887), journal scroll fix (#858), screenshot opacity fix (#870), bandage
agent queue/retry reworks (#826-829), crash-only fixes for chunk/party/undo/etc., and the
ResGump/ResGeneral TazLang conversions (folded into Language-Translations.mdx).
