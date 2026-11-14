# Export

**Export** writes your views, sheets, schedules or the whole model out as other files: PDF for the client, DWG or DXF for
the engineer, IFC for other BIM programs, PNG for a report, Excel for the quantity surveyor. It can also send sheets
straight to a **printer**. One window does it all, with a live preview of the pages.

To write many files in one go, the same way every time, use the [[Publisher and Print Sets]].

**On this page:** [Open Export](#open-export) · [What you can export](#what-you-can-export) · [The Export window](#the-export-window) ·
[Pages and paper](#pages-and-paper) · [A region of a view](#export-only-a-region) · [PDF settings](#pdf-settings) ·
[Printing](#printing) · [File names](#file-names) · [For agents](#for-agents)

---

## Open Export

- **File > Export > Export…**, or press **Ctrl+P**.

It opens on **what the window shows**: the plan, section, sheet, schedule or 3D view in front of you. **File > Export** also
holds **Publisher…** and **Print Set…**.

![The Export window: the form on the left, the page preview on the right](images/dlg-export.png)

## What you can export

| Kind | Formats | Good for |
|---|---|---|
| **Document** | **PDF** | Sheets and views on paper. Many sheets in one file. PDF/A for archives. |
| **Vector** | **SVG** | A drawing for a web page or a graphics program. |
| **Picture** | **PNG**, **JPEG**, **JPEG XL** | A picture of a view or a sheet for a report. |
| **Lines** | **DXF**, **DWG** *(experimental)* | CAD drawings, in model millimetres. |
| **Model** | **IFC4**, **IFC4.3**, **IFC2x3**, **glTF** (.glb), **OBJ**, **STL** | The whole building, for other BIM programs, viewers, 3D printing. See [[IFC]]. |
| **Table** | **CSV**, **XLSX** (Excel), **ODS** (LibreOffice) | A schedule as a spreadsheet. |
| **Coordination** | **BCF 2.1** | A 3D view as an issue: its camera, a snapshot, the selected and hidden elements. |

The format list is grouped by kind. A format that **can't** take what you're exporting is greyed out: a schedule can't be a
DXF, a plan can't be a spreadsheet. Formats still to come (U3D, 3D PDF) are listed greyed with *planned*.

A **model format** (IFC, glTF, OBJ, STL) from a view that isn't 3D writes the **whole project**.

## The Export window

From top to bottom:

1. **Destination**: a **file**, or a **printer** (see [Printing](#printing)).
2. **Of**: what to write:
   - **the current view** (what the window shows);
   - **every sheet** (as one PDF);
   - **a print set**: a saved list of views and sheets, picked by name. **Print Sets…** beside it makes or edits one (see
     [[Publisher and Print Sets]]).
3. **Format**, from the grouped list.
4. **Extents**: all the view shows, or a **custom region** (see below).
5. **The page**: paper, orientation, margin, scale, where it sits, colours. See [Pages and paper](#pages-and-paper).
6. **Pages**: all, a range, or a list you type (`1, 3, 5-7`).

The **preview** on the right draws every page exactly as the file will have it, in the colours and line weights you chose.
With several pages each is numbered; pages outside the range are greyed. Under the form, a line says how many pages it makes,
their size and the scale.

Click **Export…**, choose where to save, and it's written **in the background**: you can keep working. The status bar shows a
progress bar with **Cancel Export**. When it's done, the status box says what was written, what wasn't, and why.

Each format remembers its settings for the next export while the window is open.

![Exporting a plan as DXF](images/dlg-export-dxf.png)

## Pages and paper

| Setting | What it does |
|---|---|
| **Paper** | A named size (A0–A4, ARCH, Letter…), a size of your own, or the drawing's own size. |
| **Orientation** | Landscape, portrait, or automatic. |
| **Margin** | 5 mm to start with. |
| **Scale** | The view's own scale, **fit to page**, or **1 : n**. |
| **Placement** | Where the drawing sits on the page: nine ways (centre, top left…). |
| **Colours** | Colour, greys, or black and white. |
| **Hairlines** | Thin lines drawn as the thinnest the printer can. |
| **DPI** | For pictures, and for raster PDF pages (150 by default). |

A drawing **bigger than the paper** is laid over as many pages as it needs (tiling). A drawing that fits is **one page**,
whatever the margin: an A3 sheet on A3 paper is one page, not four.

## Export only a region

Under **Extents**, choose **Custom** and click **Draw region…**. The window steps aside; drag two corners in the view (a plan,
a section or a sheet), and the window comes back with them. **Esc** brings it back unchanged.

Only what's inside the region is written: lines are cut at its edge, fills clipped, pictures cropped. A DXF of a region is
still in model millimetres, in the right place.

## PDF settings

PDF has more choices, under the preview's **PDF Settings…**, and in the form:

- **Content**: **vector** (sharp lines, small file) or **raster** (each page a picture at the DPI).
- **Draw cut marks**: hairlines in the margin where tiled pages meet, so you can trim and tape them.
- **Archive**: none, or **PDF/A-1b, 2b, 2u, 3b or 4**, for long-term storage. BIMCraft checks the file as it writes: if it
  couldn't be valid PDF/A it isn't written, and the message says why.
- **Version**: PDF 1.4 to 2.0 (1.7 by default).
- **Title, author, subject**: the document's properties.

## Printing

Set **Destination** to a printer from the list. BIMCraft writes the PDF, hands it to the system's printing (CUPS on Linux and
macOS, the PDF reader on Windows), with the copies and the paper, and removes the file afterwards.

## File names

When you export a print set to a format that writes **a file per view** (PNG, DXF…), each file is named after the file you
asked for and the view. In the [[Publisher and Print Sets|Publisher]] you set the names with a template, such as
`{SheetNumber} - {SheetName}`.

### Good to know

- **Saving as `.ifc` or `.pdf`** (File > Save As, or `save` for agents) goes through the same export, so the files are the
  same.
- **IFC2x3** is for programs that only read the older IFC. It's written from the same model as IFC4, with each element turned
  into its nearest IFC2x3 class.
- **IFC location.** IFC files carry where the building is on the map: see [[Coordinates and Location]].
- **DWG** export is *experimental*: it is the DXF written through a DWG library. Layers, colours and hatch patterns as Revit
  sets them up are still to come.

### If something goes wrong

| Message or problem | What to do |
|---|---|
| The format is greyed out | That format can't take what you're exporting (a schedule as DXF). Pick another, or another view. |
| *wouldn't be PDF/A* | Something on the page isn't allowed in that PDF/A level (often see-through colours in PDF/A-1). Pick 2b or none. |
| Too many pages | The drawing is bigger than the paper at that scale. Use **fit to page**, a bigger paper, or a region. |
| Nothing was written for a view | The status box says why; the other views were still written. |

---

## For agents

### `export`

| Param | Type | Meaning |
|---|---|---|
| `format` | string | An id or extension from `export_formats`: `pdf`, `svg`, `png`, `jpg`, `jxl`, `dxf`, `dwg`, `ifc4`, `ifc4x3`, `ifc2x3`, `glb`, `obj`, `stl`, `csv`, `xlsx`, `ods`, `bcf`. |
| `view` / `views` | id, GUID, view name or sheet number (or a list) | What to write. None, or `project`: the whole project (model formats). |
| `print_set` | name | The views and sheets of a print set. |
| `path` | file | One file. Several views to a PDF become its pages. |
| `folder`, `name` | folder, template | A file each, named by the template (tokens below). `/` in the template makes folders. |
| `folders` | `flat` \| `by_format` | |
| `combine` | name | The one file a paged format puts every source in. |
| `overwrite` | bool | `false`: a file already there gets a number. |
| `page` | object | `{paper?, size?: [w,h], orientation?, margin?, scale?: original\|fit\|{custom: n}, anchor?, colour?: colour\|grey\|black, hairlines?, dpi?, region?: [x1,y1,x2,y2], pages?: [first,last] \| "1, 3, 5-7"}` |
| `pdf` | object | `{archive?: none\|a1b\|a2b\|a2u\|a3b\|a4, version?, raster?, cut_marks?, title?, author?, subject?, keywords?}` |
| `ifc_origin` | `internal\|base\|survey\|shared` | As `save` takes it ([[Coordinates and Location]]). |
| `selected` | ids | The elements a BCF topic is about. |

```text
wall {"points": [[0,0],[0,6000],[8000,6000],[8000,0]], "closed": true, "type": "Exterior - 300mm"}
door {"at": [2000, 0]}
schedule {"category": "doors", "name": "Doors"}
sheet {"name": "Plan"}
export_formats {}
export {"format": "pdf", "view": "Level 1", "path": "out/level-1.pdf", "page": {"paper": "A3", "scale": "fit"}}
export {"format": "dxf", "view": "Level 1", "path": "out/level-1.dxf", "page": {"region": [-500, -500, 4500, 3000]}}
export {"format": "png", "view": "Level 1", "path": "out/level-1.png", "page": {"dpi": 100}}
export {"format": "xlsx", "view": "Doors", "path": "out/doors.xlsx"}
export {"format": "ifc2x3", "path": "out/house-2x3.ifc"}
export {"format": "glb", "path": "out/house.glb"}
export {"format": "pdf", "view": "A101", "path": "out/a101.pdf", "pdf": {"archive": "a2b", "title": "House"}}
```

**Returns** `{"written": [{path, format, of}], "failed": [{of, format, error}], "cancelled": false}`. A source that fails is
listed in `failed` and the rest go on.

### `export_formats`

`{}` lists every format: `id`, `label`, `extension`, `family`, `status` (`stable`, `experimental`, `planned`), what it
`takes` (`drawing`, `table`, `model`), whether it `combines` and is `paged`; and every file name `tokens`.

### File name tokens

`{SheetNumber}`, `{SheetName}`, `{ViewName}`, `{ViewType}`, `{ProjectName}`, `{Level}`, `{Scale}`, `{Format}`, `{Date}`,
`{Time}`; Project Information's fields by Revit's names (`{Project Number}`, `{Client Name}`, `{Project Status}`…); any
project parameter by its name; and in the Publisher `{PrintSet}` and `{PublishSet}`. Names are made safe on every system.

Related: [[Publisher and Print Sets]], [[Sheets]], [[Schedules]], [[IFC]], [[Projects and Files]] (`save`).
