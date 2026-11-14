# Publisher and Print Sets

A **print set** is a saved list of views and sheets that go out together, in order: "the planning drawings", "the structural
set". The **Publisher** writes whole packages of print sets in one click: the PDFs for the client, the DWGs for the engineer
and the IFC for the coordinator, each into its own folder, with names you choose. Set it up once and publish again after
every change.

**On this page:** [Print sets](#print-sets) · [The Publisher](#the-publisher) · [File names](#file-names) ·
[Publishing](#publishing) · [Sharing a setup](#sharing-a-setup) · [For agents](#for-agents)

---

## Print sets

A print set is Revit's **View/Sheet Set**: a name and a list of views and sheets of any kind (plans, sections, elevations, 3D
views, schedules, sheets) in the order they print.

### Make one in the Print Sets window

1. **File > Export > Print Set…** (or **Print Sets…** in the Export window, or in the Publisher).
2. Type a **Name**, or pick an existing set.
3. Tick the views and sheets it holds. **Show** narrows the list to **Sheets** or **Views**; the search box finds by name;
   **Check All** and **Check None** do what they say.
4. **Save**. **Save As…** makes a copy under a new name; **Revert** drops your changes; **Rename…** and **Delete** do what
   they say.

![The Print Sets window](images/dlg-print-sets.png)

### Make one from the Project Browser

1. In the Project Browser, **Ctrl+click** views one by one, or **Shift+click** to take a run of them.
2. Right-click: **Create Print Set of N…**, and type its name.

Right-clicking a group (such as *Sheets*) offers a print set of all its views. With several views picked, Properties shows the
parameters they share (blank where they differ; a change goes to all).

### Good to know

- A view you **delete** leaves every set it was in.
- In the **Export** window, **Of: print set** writes a set: one PDF of them all, or a file each for formats that don't combine.

## The Publisher

Open it from **File > Export > Publisher…**, the **View** tab, or the Project Browser's right-click menu.

![The Publisher: publishing sets on the left, the one picked on the right](images/dlg-publisher.png)

**On the left**: the project's **publishing sets**, with **New…**, **Duplicate…**, **Rename…**, **Delete**, **Revert changes**,
**Import…** and **Export…**.

**On the right**: the set you picked.

- **Destination**: the folder it writes into. Type it or **Browse…**. Left empty, Publish asks. A relative folder is beside
  the project's file.
- **Overwrite existing files**: on, it writes over what it wrote last time; off, new files get a number.
- **Folders**, each a card (the **×** in its corner deletes it):
  - a **name**: the subfolder it writes into (`PDF`, `For the engineer/DWG`; a `/` nests; empty is the destination itself);
  - **Add Print Set** adds a row. Each row has:
    - the **print set** (or **New Print Set…**, which opens Print Sets and takes the set you make);
    - the **format**, grouped by kind. A format the set has nothing for, or that the folder already writes for it, is greyed;
    - **File Names…**: the name template (below);
    - **Settings…**: the format's own settings, the same form as the Export window's (paper, scale, PDF/A…);
    - **Remove**.
  - Under each row, a sample of the file name it will write (hover for the whole name).

A print set may be in a folder **once for each format**: the same set as PDF and as DWG.

### A typical setup

| Folder | Print set | Format | File names |
|---|---|---|---|
| `Client` | Planning drawings | PDF, one file | `{Project Number} - Planning set` |
| `Engineer/DWG` | Structural set | DWG | `{SheetNumber} - {SheetName}` |
| `Coordination` | 3D views | IFC4 | `{ProjectName}` |

## File names

**File Names…** puts a template together:

1. Click tokens to add them. They come in three groups: **views and sheets** (`{SheetNumber}`, `{SheetName}`, `{ViewName}`,
   `{Level}`, `{Scale}`, `{Date}`…), **Project Information** (`{Project Number}`, `{Client Name}`, `{Project Status}`…) and
   **project parameters** (by their names). Each click adds the separator you chose between them.
2. Or type the template yourself.
3. A **sample** shows what it makes.
4. For a format that combines (PDF), choose **one file** with a name of its own, or a file per view.

`{PrintSet}` and `{PublishSet}` name the set being written.

## Publishing

Click **Publish**. It saves what changed in the set, then writes every folder's print sets in order, in the background. The
status bar shows a progress bar with **Cancel Export**. If one entry can't be written (nothing its format can take, a token
the project doesn't have), the message says so and the rest go on.

The Publisher remembers how long each entry took, and shows an **estimate** of the next publish beside the counts of print
sets and files.

Until you **Save** or **Publish**, your changes to a set are a draft.

## Sharing a setup

**Export…** writes the publishing sets to an XML file, with the print sets they use; **Import…** reads them into another
project. Views are matched by GUID, or in another project by their title.

### Still to come

Nested folder trees (today a `/` in the name), sending a set to a printer, folder names from tokens, and picking sheets by a
parameter's value.

---

## For agents

### `print_set` — View/Sheet Set

`{name?, views?, add?, remove?, rename?, delete?}`. `views` (ids, GUIDs, view names or sheet numbers) gives the whole list,
in order; `add` and `remove` change it. Without `name`, lists the sets with each view's id and title.

### `publish_set` — Publisher

`{name?, folder?, folders?: [{name, entries: [{print_set, format, name?, combine?, options?}]}], overwrite?, rename?, duplicate?, delete?}`.
`options` is `{page?, pdf?, quality?, ifc_origin?}`, as `export` takes them. Without `name`, lists the sets.

### `publish`

`{name, folder?}` writes a publishing set. Returns `published` (each entry's folder, format, print set and time), `failed` and `cancelled`.
A relative destination is beside the project's file, so an unsaved project needs `folder` (or an absolute one): *the project isn't
saved yet: save it, or give `folder`*.

```text
wall {"points": [[0,0],[0,6000],[8000,6000],[8000,0]], "closed": true, "type": "Exterior - 300mm"}
sheet {"name": "Ground Floor"}
sheet {"name": "Roof"}
print_set {"name": "Drawings", "views": ["A101", "A102"]}
print_set {"name": "Drawings", "add": ["Level 1"]}
print_set {}
publish_set {"name": "Issue", "folder": "out/issue", "folders": [{"name": "PDF", "entries": [{"print_set": "Drawings", "format": "pdf", "combine": "Drawings"}]}, {"name": "DXF", "entries": [{"print_set": "Drawings", "format": "dxf", "name": "{SheetNumber} - {SheetName}"}]}]}
publish {"name": "Issue", "folder": "out/issue"}
```

Print sets and publishing sets are library entries with ids and GUIDs; a rename is followed, and a deleted print set or view
leaves every set it was in.

Related: [[Export]], [[Sheets]], [[Project Information]] (tokens), [[Project Parameters]].
