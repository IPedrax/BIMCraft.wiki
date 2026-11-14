# Troubleshooting

When something doesn't work, start here.

**On this page:** [It won't start](#it-wont-start) · [A command is refused](#a-command-is-refused) · [A file won't open](#a-file-wont-open) · [Drawing problems](#drawing-problems) · [Getting help](#getting-help)

---

## It won't start

- Look at **`bimcraft.log`** in your settings folder (`%APPDATA%\BIMCraft`, `~/Library/Application Support/BIMCraft`, `~/.config/bimcraft`).
  It says the version, the graphics it started on, and what stopped it.
- If the window never shows (often a graphics driver), **start again**: BIMCraft tries another way of drawing and keeps the first
  that stays up. Or set `WGPU_BACKEND` to `vulkan`, `dx12` or `opengl`.
- No graphics card? `WGPU_BACKEND=gl` uses a software renderer.
- macOS says it can't verify the app: **System Settings > Privacy & Security > Open Anyway** ([[Installing]]).
- Windows SmartScreen warns: **More info > Run anyway**.

## A command is refused

BIMCraft checks the whole model after each command and **undoes** a change that breaks a rule. The message says what to fix:

| Message | Meaning |
|---|---|
| *door: no wall at [x, y] on Level 1* | The click isn't on a wall of that level. |
| *the wall's top does not come out above its base* | A top level or offset is too low ([[Walls]]). |
| *floor: no walls enclose an area* | Close the walls, or give a `boundary` ([[Floors]]). |
| *the sketch isn't one outline* | Lines cross, don't meet, or overlap ([[Sketch Mode]]). |
| *the walls are parallel: they never meet* | Trim/Extend to Corner needs walls that meet. |
| *dormer: it runs back over the ridge* | Move it down the slope ([[Roofs and Dormers]]). |
| *`X` is a type parameter of …* | Change it in the family's type ([[Components and Families]]). |
| *another level is already named …* | Names must be unique. |
| *a key is unknown* | A misspelled key in a command: commands are read strictly. |

A refused command changes **nothing**.

## A file won't open

- **A newer BIMCraft saved it:** BIMCraft refuses a file of a newer `format` and says so. Update BIMCraft.
- **Too big:** a project over 256 MiB or an IFC over 512 MiB is refused. A file that can't fit in memory is refused before it's read.
- **Left out:** BIMCraft opens what it knows and lists what it left out (`left_out`).
- **IFC or Revit:** see the import report for what came in and what didn't ([[IFC]], [[Revit Files]]).
- **Unsaved work after a crash:** open the project and choose **Recover** ([[Projects and Files]]).

## Drawing problems

- **Lines too thin or thick:** check the view's scale and the Line Weights ([[Line Weights and Object Styles]]); **TL** toggles thin lines.
- **Something is missing in a view:** check Visibility/Graphics, the view range, phase filter and design option ([[Visibility and Graphics]], [[Floor Plans]]).
- **A room says NOT ENCLOSED:** close the walls or draw a room separator ([[Rooms]]).

## Getting help

- Search the [issues](https://github.com/IPedrax/BIMCraft/issues). If yours isn't there, [open a bug report](https://github.com/IPedrax/BIMCraft/issues/new/choose) with
  the steps from the sample house (`bimcraft --sample`) and **bimcraft.log**.
- Ask or suggest in [Discussions](https://github.com/IPedrax/BIMCraft/discussions).
- Don't attach Autodesk files (`.rvt`, `.rfa`) to an issue.

---

## For agents

Errors come back as tool errors saying what to fix, and change nothing. After an error: re-read the model with `inspect` and
`elements`, read the command's params with `list_commands`, and try again. Use `script {atomic: true, dry_run: true}` to try a
multi-step change without keeping it. See [[Working with Agents]] and [[Inspecting the Model]].
