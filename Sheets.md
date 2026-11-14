# Sheets

A **sheet** is a page to print: a title block and the views you place on it.

**On this page:** [Make a sheet](#make-a-sheet) · [Place views](#place-views) · [Title blocks](#title-blocks) · [Print and publish](#print-and-publish) · [For agents](#for-agents)

---

## Make a sheet

**View > Sheet** makes one (A101, A102…). Pick the paper: **ISO A0 to A4** and **B1 to B4**, **ARCH A to E**, **ANSI A to E**,
**Super B**, or a custom size in mm (100 to 1219.2 mm a side). Sheets are landscape.

## Place views

On the sheet, **Place View** puts a view that is on no sheet yet: a plan, section or elevation at its **own scale** (1 : 100 with
none), the **3D view** as turned on screen, or a **schedule**. A view goes on one sheet. Drag a view or a note to move it; set
its scale in Properties; double-click it to open it. **Text notes** work on a sheet too, in paper millimetres.

![A sheet](https://raw.githubusercontent.com/IPedrax/BIMCraft/main/docs/images/sample-sheet.png)

If a view and its title reach past the paper, you get a warning: choose a coarser scale.

## Title blocks

The built-in title block holds the project, the sheet's name and number, and the scale. For your own, use **View > Title Blocks
(TB)**: lines, fills and text, typed or read from a **DXF or DWG** drawn at full size, with **fields** `{KEY}` that the project
fills in once for every sheet (or each sheet for itself in Properties), and automatic ones (project, sheet name, number, scale,
date, the sheet's place among them). **None** gives a bare sheet.

## Print and publish

- **File > Export > Export…** writes the sheets (or a **View/Sheet Set**) as one **PDF**, SVG or PNG files.
- **Publisher** ([[Publisher and Print Sets]]) writes saved sets of them: folders of print sets, each as a format, with a naming template.

### In pictures

![A sheet in the window](images/view-sheet.png)

*A sheet in the window.*

![Title Blocks: edit what a sheet's title block holds](images/dlg-title-blocks.png)

*Title Blocks: edit what a sheet's title block holds.*

![A sheet: a plan, a section and two schedules, with a title block](images/sheet.png)

---

## For agents

```text
wall {"points": [[0,0],[0,6000],[8000,6000],[8000,0]], "closed": true, "type": "Exterior - 300mm"}
section {"start": [-2000, 3000], "end": [10000, 3000], "name": "Section A"}
@sh = sheet {"number": "A101", "name": "Ground floor", "size": "ISO A3"}
place {"sheet": "A101", "view": "Level 1", "scale": 100}
place {"sheet": "A101", "view": "Section A", "scale": 200}
text {"text": "General note", "at": [30, 30], "view": "A101"}
print_set {"name": "Issue 1", "views": ["A101", "Level 1"]}
export {"format": "pdf", "print_set": "Issue 1", "path": "issue1.pdf"}
title_values {"values": {"CLIENT": "Acme"}}
```

| Command | Params |
|---|---|
| `sheet` | `{number?, name?, size?, title_block?, fields?}`. Default A3. `title_block: "none"` for none. |
| `place` | `{sheet, view, at?, scale?, azimuth?, elevation?}`: `at` is the view's middle in paper mm from the bottom left. |
| `title_block` | `{name?, like?, rename?, delete?, path?, units?, width?, height?, font?, drawing_area?, template_border?, lines?, fills?, texts?, fields?}` |
| `title_values` | `{values: {KEY: text\|null}}` |
| `print_set` | `{name?, views?, add?, remove?, rename?, delete?}` (ids, GUIDs, view names or sheet numbers). |
| `export` | `{format, view?, views?, print_set?, path?, folder?, name?, folders?, combine?, overwrite?, …}`. |
| `export_formats` | `{}` lists formats with status (stable, experimental…). |
| `publish_set`, `publish` | A Publisher preset, and writing it out. |
| `render` | `{"view": "A101"}` renders a sheet as PNG. `save` to `.pdf` prints every sheet. |

Related: [[Schedules]], [[Floor Plans]], [[Text]].
