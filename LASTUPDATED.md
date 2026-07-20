# Wiki last-updated marker

This records how far the wiki documentation has been brought up to date, so the next
review can start exactly where this one stopped.

- **Last updated:** 2026-07-20
- **Repository:** PlayTazUO/TazUO
- **Branch reviewed:** `dev` (where PRs merge)
- **Latest commit reviewed:** `9bc94e9617a8781d10eea9ec806b372f540745b5`
  - `Update CHANGELOG.md` — 2026-07-20 (housekeeping; last real feature PR is #741)
- **Highest PR number included:** #741

## How to resume next time

Tell the assistant to review everything merged **after** the commit above, e.g.:

> "Update the wiki for PRs merged after `9bc94e9` (the commit in wiki/LASTUPDATED.md)."

The assistant should look at commits on `dev` newer than `9bc94e9` (or PRs merged after
2026-07-20), decide which introduce user-facing features/options, and update or create
the matching wiki pages. **After finishing, update this file** with the new latest
commit SHA, date, and highest PR number.
