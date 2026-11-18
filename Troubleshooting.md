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
- **Too big:** a file is held to the memory the machine has free: one that can't fit is refused before it's read, saying so. Where
  the free memory can't be measured, a project over 1 GiB (of JSON, unzipped) or an IFC over 512 MiB is refused.
- **Left out:** BIMCraft opens what it knows and lists what it left out (`left_out`).
- **IFC or Revit:** see the import report for what came in and what didn't ([[IFC]], [[Revit Files]]).
- **Unsaved work after a crash:** open the project and choose **Recover** ([[Projects and Files]]).

## Drawing problems

- **Lines too thin or thick:** check the view's scale and the Line Weights ([[Line Weights and Object Styles]]); **TL** toggles thin lines.
- **Something is missing in a view:** check Visibility/Graphics, the view range, phase filter and design option ([[Visibility and Graphics]], [[Floor Plans]]).
- **A room says NOT ENCLOSED:** close the walls or draw a room separator ([[Rooms]]).

## Slow or stuttering window

- **A large project:** opening one runs off the window's thread, with a progress box and **Cancel**, so the window keeps answering.
  Plans redraw only what changed, zooming stays sharp, and the 3D view of a very large model is **streamed**: it holds the
  building's shell and the storeys round where you look, and brings in the rest as the camera moves.
- **A banner says the machine is swapping:** BIMCraft (or something else) needs more memory than is free, and everything slows
  down. Close other programs, or save and reopen the project.
- **Windows, low frame rate:** the window paces its own frames to the monitor's refresh instead of the graphics driver's vsync,
  which held it to a fraction of the screen's rate. To compare with the driver's vsync, start BIMCraft with the environment
  variable `BIMCRAFT_VSYNC=1`.
- **Big files on disk:** turn on **Compressed save** (File > Settings > Files): the 100-storey reference tower is 316 MB plain and
  44 MB compressed ([[Projects and Files]]).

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
