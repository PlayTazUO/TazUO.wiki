# Auto Bandage

📦4.3.16

TazUO has an Auto Bandage feature to help keep you healed!  

To open your Bandage agent go to Top bar, Assistant > Auto Bandage:
<img width="971" height="33" alt="image" src="https://github.com/user-attachments/assets/d2ff31f3-c5d5-4fbf-9737-b1f3af81fe03" />

<img width="896" height="523" alt="image" src="https://github.com/user-attachments/assets/d9f9d8ea-714c-4e53-b178-e6b3aa658e0f" />

## Bandage agent tab

The Bandage Agent tab (Assistant > Auto Bandage) was redesigned into a single scrolling
panel. It includes:

- **Enable bandage agent** — master toggle.
- **Bandage friends / allies / pets** — who gets bandaged (friends list, party/allies,
  pets).
- **Disable self heal** — only heal others, never yourself.

### Self-heal via server command

Instead of double-clicking bandages to heal yourself, the agent can send a **server
command** (e.g. `.bandage`) — useful on servers that provide a bandage command:

- **Use bandage command for self** — send the command instead of using a bandage item.
- **Self command** — the command sent (default `.bandage`).
- **Expect target?** — if the command opens a target cursor, the client auto-targets
  yourself after sending it.

### Timing & conditions

- **Delay (ms)** — time between bandage attempts (50-30000).
- **HP percentage threshold** — only bandage when HP drops below this percentage.
- **Journal message triggers** — journal messages that reset the bandage timer, so a
  bandage is re-applied when those messages appear (separate multiple with `;`).
- **Use dex formula / use bandaging buff / use journal trigger** — timing-mode toggles.
- **Bandage if poisoned**, **skip bandage if hidden**, **skip bandage if yellow hits** — condition toggles.

### Bandage distance

A **Bandage distance (tiles)** slider (1–15 tiles, default **3**) controls how far friends
and allies must be to be bandaged, replacing the previously hardcoded 3-tile range. It is
stored per account. The distance limit is applied to all heal targets.

### Target type

An **Auto-target type** dropdown (**Neutral / Harmful / Beneficial**, default
Beneficial) controls the target cursor type the client expects when auto-targeting the
bandage, replacing the previously hardcoded beneficial type.

### Other settings

- **Use new bandage packet** — use the newer double-click-target packet.
- **Bandage graphic ID** — the graphic ID of the bandage item used (default 0x0E21,
  accepts hex or decimal).

## Quick heal/cure buttons

The quick heal/cure buttons on health bars can now use **bandaging** as their action. The
button behavior is set with the **Quick heal action** / **Quick cure action** dropdowns
under `Options -> Health Bars` (also in the Assistant -> General tab), choosing between
**Bandage**, Heal, Greater Heal, Cure, Arch Cure, Remove Curse, Close Wounds, and
Cleansing Winds.

## Macros
- **Toggle Bandage Agent** macro — enable/disable the agent from a hotkey. See
  [Custom Macros](https://tazuo.org/?q=custom+macros).

