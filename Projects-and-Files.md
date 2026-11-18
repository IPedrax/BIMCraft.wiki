# Projects and Files

Create, open, save and export projects, and bring elements in from another one.

**On this page:** [File types](#file-types) · [New, Open, Save](#new-open-save) · [Export](#export) · [Insert from File](#insert-from-file) · [Autosave and recovery](#autosave-and-recovery) · [For agents](#for-agents)

---

## File types

| Extension | What it is |
|---|---|
| `.bimc` | A BIMCraft **project** (compact JSON; optionally compressed). |
| `.bimt` | A project **template**: opens as a new, unsaved project ([[Project Templates]]). |
| `.bimb` | A **backup** or autosave. |
| `.bimf` | A **family**. |
| `.bimparams` | A parameter **dictionary** ([[Project Parameters]]). |
| `.bimcraft`, `.json` | What earlier versions used. They still open and are never renamed. |

A file saved by a newer BIMCraft is **refused**, saying so. A field this version doesn't know is **left out** and listed, and the
rest opens ("a file is read kindly").

## New, Open, Save

- **Ctrl+N** new, **Ctrl+O** open, **Ctrl+S** save. **File > New** offers Project or Family; a new project starts from one of
  your templates or empty ([[Project Templates]]).
- **File > Save As** saves the project under a new name (**Project…**, Ctrl+Shift+S) or as a template (**Template…**).
- **Open** takes `.bimc`, `.ifc` ([[IFC]]) and Revit `.rvt`/`.rfa` ([[Revit Files]]). A note says what came in and what was left out.
- **Compressed save** (File > Settings > Files): the same JSON in a zip. The 100-storey reference tower is 316 MB plain and 44 MB
  compressed; compressed files are slower to save and open. The File menu and `save {compress: true}` choose it too, and Open
  reads either kind.
- **Large projects** open off the window's thread, with a progress box and **Cancel**: the window stays at full speed while a
  big file is read, on every core. A file is held to the memory the machine has free; one that can't fit is refused before it
  is read. See [[Troubleshooting]] for a slow window.

## Export

**File > Export:** the project, a view, a sheet or a schedule as:

| Kind | Formats |
|---|---|
| Model | **IFC4**, **IFC4.3**, **IFC2x3**, **glTF/.glb**, **OBJ**, **STL** (U3D is planned) |
| Drawings | **PDF** (pages), **SVG**, **PNG**, **JPEG**, **JPEG XL**, **DXF** (stable), **DWG** (experimental) |
| Schedules | **CSV**, **XLSX**, **ODS** |
| Coordination | **BCF** (issue zip) |
 **Export…** takes a **View/Sheet Set**; **Publisher** writes saved sets. See [[Export]] and [[Publisher and Print Sets]].
See [[Sheets]].

## Insert from File

**Insert > Insert from File:** bring elements of another project (`.bimc` or `.ifc`) into this one: all, or those you name. What
they point at that this project hasn't comes too; levels of the same name are shared. Each keeps its id unless this project has
that id, and its GUID unless this project has that GUID (then it's a **copy**, with a GUID of its own). A taken name or number gets
` 2`, ` 3`…

## Autosave and recovery

Every **two minutes** while there are unsaved changes, BIMCraft writes `<name>.bimb` beside the project (untitled projects: the
system temporary folder). Next time you open it, it offers **Recover**, **Discard** or **Postpone**. Change the interval in
**File > Settings > Files**.

---

## For agents

```text
new {"name": "Wiki House"}
wall {"points": [[0,0],[0,6000],[8000,6000],[8000,0]], "closed": true, "type": "Exterior - 300mm"}
save {"path": "house.bimc"}
save {"path": "house.ifc"}
save {"path": "house.glb"}
save {"path": "house.svg"}
open {"path": "house.bimc"}
insert {"path": "house.bimc"}
autosave {"path": "house.bimb"}
recover {"path": "house.bimb"}
```

| Command | Params |
|---|---|
| `new` | `{name?, language?}`: Level 1 at 0 and Level 2 at 3000, named in its language. |
| `open` | `{path, as_template?}`: `.bimc` (under 256 MiB; a `.bimt`, or `as_template: true`, opens as a new project with no file), `.ifc` (under 512 MiB, read into a new project: `elements`, `generic`, `skipped`), `.rvt`. |
| `save` | `{path?, compress?}`: by extension: `.bimc` (Save As with a path), `.bimt` (a template; the project keeps its file), `.ifc` (IFC4), `.glb` (glTF 2.0, metres, y up; returns `elements`, `triangles`), `.svg`/`.png` (lowest level's plan), `.pdf` (every sheet). |
| `insert` | `{path, ids?, same_parameters?}` → `ids {there: here}`, `copies`, `library`, `left_out`. |
| `autosave` | `{path}` writes a snapshot atomically. |
| `recover` | `{path, project?}` opens and validates a snapshot. |
| `export`, `export_formats` | See [[Sheets]]. |

Commands that read or write files are refused in a Co-Work guest's session ([[Co-Work]]). Related: [[IFC]], [[Linked Models]].
