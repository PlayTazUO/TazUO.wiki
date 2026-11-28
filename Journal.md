# TazUO Journal
## Features
* Easier to read
* Resizable
* Has customizable(v3.11+) tabs for different message types
* Customize background color and opacity
* Can be anchored to world map or grid containers
* Can adjust max journal entries from 200-2000 as desired.
* Supports global chat used on OSI and some private servers

![image](https://user-images.githubusercontent.com/3859393/227384051-1c1aafef-791b-4f21-9eb2-dd9a67ba4c72.png)

![image](https://user-images.githubusercontent.com/3859393/226334207-e1feba52-7426-4993-ba59-e17da1584988.png)

![image](https://github.com/bittiez/ClassicUO/assets/3859393/c2c4ee71-6701-4ca6-b9f2-03b87f66dfe9)

## Chat window
The server chat window (top bar **Chat** button, or the **Chat** macro action) is now a
resizable modern Myra window matching the rest of the client UI. It lists the channels the
server has joined you to, and channel selection, double-click to join, leave, and create all
work as before.

## Selectable text
You can select and copy text out of the journal:
* **Drag** to highlight text.
* **Ctrl + C** copies the selection.
* **Ctrl + A** selects all visible entries.
* **Esc** clears the selection.

Selection respects your active filters, auto-scrolls, and preserves timestamps.

The journal no longer takes keyboard focus from the game just because you clicked it:
arrow-key/WASD movement, Enter to open chat, and hotkeys keep working. It only claims the
keyboard while you are selecting text, and releases it again as soon as you press a key it
doesn't use. A plain click clears any finished selection, so it no longer blocks the next
key press.

The journal auto-scrolls to new messages only when it is already scrolled to the bottom.
If you have scrolled up or are selecting text, incoming messages no longer move the view.

## Settings
You can adjust the journal opacity, background color, and choice of gump style under `Options->TazUO->Journal`

Additional options:
* **Journal transparency** — make the journal transparent when it isn't the active/idle window.
* **Disable system chat while Resizable Journal is open** — suppresses incoming system chat whenever the Resizable Journal is open (separate from the general "Disable System Chat" toggle).
* **Hide journal timestamps** — hides timestamps in the journal. The classic/original journal gump now respects this setting too.
* **Classify matching system messages as Global Chat** — under `Options -> Chat -> Journal`, when enabled, server-sent system messages that match the configured **Global Chat system message regex** (a .NET regular expression) are reclassified as Global Chat, so they show up in the Global Chat tab and filters. Invalid or blank patterns simply match nothing. Timestamped messages sent by your own character are also classified, so they appear in the Global Chat tabs too.

Under `Options -> Chat -> Speech`:
* **Show server prompts in a popup window** — when enabled (default), server prompts (like naming a rune) appear in a popup window; when disabled they are only handled through the chat input. This is the same checkbox that appears inside the popup itself, now also available in the options.
* **System chat message width** — controls how wide system chat messages get before wrapping (defaults to the previous 320px).

## Original journal
Right-click the **Journal** tab on the top bar and choose **Open original journal** to open the classic/legacy journal gump alongside the resizable one.