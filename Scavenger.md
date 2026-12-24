# Scavenger agent

The scavenger is a **separate agent tab** in the Assistant window (`Top bar -> Assistant ->
Scavenger`), independent of Auto Loot. It automatically picks up items on the ground that
match your configured entries and moves them to a grab bag.

## Getting started

- **Enable Scavenger** — the master switch for the feature.
- **Set Grab Bag** — target a container for items to be moved into. Each entry can also
  override this with its own **Destination**.
- **Skip locked-down items** — on by default. Prevents the scavenger from picking up
  locked-down or secured house decorations. An item is only skipped once its property
  list has arrived and proves it is locked down; items without a known property list are
  left until the server answers.

## Scavenger lists

Like Auto Loot, you can keep several scavenger lists and switch between them with the
list selector. Use **New**, **Rename**, and **Delete List** to manage them — at least one
list must remain. The selected list is remembered per profile.

Scavenger lists are **per character**. Existing server-wide lists from older versions are
copied to every character on that server the first time the client loads them, so nothing
is lost; afterwards each character has its own independent list.

**Import from Character** in the action row is a searchable dropdown listing the other
characters on the server that have scavenger entries, with their entry counts. Picking a
character imports all of their entries into the selected list (duplicates are skipped).

## Entries

Each entry matches by:

- **Graphic** (set `-1` to match any graphic) and **Hue** (`-1`/any)
- Optional **Regex** (matches against the item's name and properties, via an Edit Regex dialog).
  A pattern that does not compile is logged and treated as never matching, and the editor warns
  you in-game and clears the field instead of letting the invalid pattern crash the client.
- **Priority** (Low / Normal / High) — determines the order items are processed
- **Max** — maximum number of matching items to keep in the destination container
  (counts items already in the destination; `0` = no limit)
- **Destination** — an optional per-entry container serial (hex), or leave empty to use
  the grab bag

Use **Add Manual Entry** (opens its own dialog with name, graphic, hue, regex, max) or
**Add from Target** (target an item in-game) to add entries. If a new manual entry has no
graphic, hue, or regex filter — so it would match every item — TazUO asks for confirmation
first; cancelling leaves the dialog filled in so you can narrow the filters. The
**up/down** buttons reorder entries.

**Import** / **Export** round-trip the current list through the clipboard as JSON.

## Macros

- **Toggle Scavenging** — enable/disable the scavenger from a macro or hotkey. Like
  **Toggle Auto Loot**, it now reports whether it just enabled or disabled the agent.
