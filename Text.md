# Text

Text notes in plans, sections, elevations and on sheets, lettered by **text types**.

**On this page:** [Text note](#text-note) · [Text types](#text-types) · [For agents](#for-agents)

---

## Text note

1. **Annotate > Text (TX)**.
2. Type the note in the Options Bar (`\n` breaks a line).
3. Click its **top left corner**: in a plan, a section, or on a sheet.

Properties sets its **size** and **angle**. Pick a **text type** in the Type Selector. A note can have a **leader** (a line to a
point) and **bold, italic or underlined** runs. Notes live in their view's terms: plan millimetres in a plan, paper
millimetres on a sheet.

## Text types

**Edit Type** opens **Text Type Properties**: the **font**, **size** (capital height in mm on paper), bold, italic, underline,
width factor, colour, and a **border**. Fonts: any your system has, or the ones BIMCraft carries (IBM Plex Sans, IBM Plex Mono, BIMCraft
Lettering: single-stroke capitals). Arial is the default; where it isn't installed, a stand-in letters it. A font a file names that
your system hasn't is stood in for likewise. A project starts with **2.5mm**, **3.5mm** and **5mm**.

### In pictures

![A text note in the 3.5 mm type under the plan](images/plan-annotated.png)

---

## For agents

`text {text, at: [x,y], view?, type?, angle?, leader?, override_format?, runs?}`:

- `view`: a level's plan (default the lowest; plan mm), a section or elevation (`at` along its line and up), or a sheet number (paper mm).
- `type`: a text type (default `2.5mm`).
- `runs: [{from, to, bold?, italic?, underline?}]` format characters `from` up to `to`.

`text_type {name?, font?, size?, bold?, italic?, underline?, width_factor?, color?, border?, border_offset?, border_pen?, like?, rename?, delete?}`;
without `name` it lists them, with the fonts and which font draws each.

```text
text {"text": "Entrance\nhall", "at": [1000, -800]}
text_type {"name": "Title", "font": "IBM Plex Sans", "size": 5, "bold": true}
text {"text": "FLOOR PLAN", "at": [0, 7000], "type": "Title"}
text {"text": "Note", "at": [0, 8000], "runs": [{"from": 0, "to": 2, "bold": true}]}
```

Related: [[Dimensions]], [[Sheets]].
