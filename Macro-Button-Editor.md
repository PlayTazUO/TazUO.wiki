# Macro Button Editor

TazUO's macro button editor has been rebuilt as a modern Myra window. It controls how a
macro button looks at rest and while its macro is running.

## Opening the editor
- Open the **Legion Assistant** → **Macros** tab, select a macro, and click **Button Editor**.
- The legacy macro gump's **Button Editor** button opens the same window.

The editor edits the selected macro's appearance; **Save** writes the changes and closes,
while **Close** discards changes made since the last save. **Reset** returns every setting
to its default.

## Features
* **Inactive** and **Active** appearances — set the look separately for when the macro is
  at rest and while it is running. Any Active value left unticked inherits the Inactive one.
* **Custom label** — unticked, the button follows the macro's name; ticked with an empty
  box, the label is hidden. The Active label's tick works the same way, except that
  unticked it inherits the Inactive label rather than the macro name.
* **Label hue** and **label opacity** — per state.
* **Button hue** — per state (0 is unhued).
* **Graphic** — choose a gump graphic per state, by number (`1234` or `0x4D2`) or by
  searching gump art by name. A graphic picker with a live preview is built in.
  The Inactive graphic sets the button's size; the Active graphic is stretched to fit, so
  the button never resizes while the macro runs. "Default" draws no graphic (a bare plate).
* **Scale** — scales the whole button.
* **Live preview** — click the preview to toggle between the Inactive and Active look.
* **Hue picker** — pick a hue with the built-in hue selector, or type a hue index.

To hide the label, tick **Custom label** and leave the box empty; leaving Custom label
unticked keeps following the macro name. For the Active graphic, unticking its gate
inherits the Inactive graphic; ticking it and choosing **Default** explicitly draws no
graphic while the macro runs.

![image](https://user-images.githubusercontent.com/127065794/229312941-3d757a9a-fd55-4b95-aadc-9ab063a1e46c.png)

![image](https://user-images.githubusercontent.com/127065794/229313074-ef6cd7f5-37c2-477f-a199-53d5119eb4ad.png)

## Settings
GumpPic Texture ranges are 0 - 65000. Recommend using a tool like UOFiddler to available art.  
*Optionally* You can override Gump art with png files stored in `/Data/ExternalImages/gumps` [More info](https://tazuo.org/?q=png+replacer)

The **macro button editor** is no longer a saved gump: it is a normal window, so an old
saved editor entry from a previous client version is dropped at login rather than restored
empty.
