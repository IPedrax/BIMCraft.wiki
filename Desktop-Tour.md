# Desktop Tour

A walk around the BIMCraft window: what each part is called, what it does, and how to move around. If you have used
Revit, switch to the **Rev** profile and the layout will feel familiar.

**On this page:** [Starting BIMCraft](#starting-bimcraft) · [Two looks](#two-looks-bimcraft-and-rev) · [The window](#the-window) · [The tools](#the-tools) ·
[Properties](#properties) · [The Project Browser](#the-project-browser) · [Views and tabs](#views-and-tabs) ·
[Moving around](#moving-around) · [Selecting](#selecting) · [Drawing precisely](#drawing-precisely) ·
[Shortcuts](#shortcuts) · [Settings and looks](#settings-and-looks) · [Saving and autosave](#saving-and-autosave) ·
[For agents](#for-agents)

<img alt="image" src="https://github.com/user-attachments/assets/b63f8d58-e17e-4898-b7df-fb3e73f8e42b" />

---

## Starting BIMCraft

Start BIMCraft from your applications menu, or double-click a project file. With no file, it opens on the **start page**:

- **Models:** New Project, Open, and the sample house (a good place to look around).
- **Families:** New Family and Open Family.
- Your **last ten files**, each with a small picture of its 3D view. Right-click one to take it off the list.
- At the bottom: the version, and whether an update is out.

The **Home** button on the Quick Access Toolbar (or **Ctrl+D**) brings the start page back at any time; press it again to
go back to your project.

From a terminal you can also run `bimcraft myhouse.bimc` to open a file, or `bimcraft --sample` to open the sample house.

## Two looks: BIMCraft and Rev

BIMCraft has two **profiles**, two ways of laying out the same tools. Everything works the same in both; only the look
differs. Switch in **File > Settings > User Interface > Profile**.

| Profile | Layout |
|---|---|
| **BIMCraft** (the default) | BIMCraft's own: the tools in a **Tools palette** on the left, with a rail of tab icons down its side. **Properties** (called the **Inspector**) over the **Project Browser** (called the **Navigator**) on the right. A wide **Find** button on the title bar. |
| **Rev** | Revit's layout: the **ribbon** of tabs over the view, **Properties** over the **Project Browser** on the left. |

This wiki uses Revit's names (ribbon tab, Properties, Project Browser). In the BIMCraft profile, a ribbon tab is the
matching icon on the Tools palette's rail, Properties is the Inspector, and the Project Browser is the Navigator.

**Project scale.** A chip on the title bar sets how many tools you see: **Sketch** (the fewest), **Studio**, or **Team**
(everything, the default). Smaller scales hide what a small project doesn't need yet (design options, links, inquiry; in
Sketch also sheets, phasing and view templates). Nothing is lost: **Find** (Ctrl+K) still finds every tool. The same chip
offers **Edit Tools**, to tick which tools you want shown, and **presets** that remember your layout.

![BIMCraft's own look: the Tools palette on the left, the Inspector and Navigator on the right](images/window-bimcraft.png)

![Rev, Revit's layout: the ribbon on top, Properties and the Project Browser on the left](images/window-rev.png)

## The window

| Part | What it's for |
|---|---|
| **Title bar** | The project's name, and small buttons for Home, Open, Save, Undo, Redo, the 3D view, Find and Settings. The arrow beside Undo lists the steps you can take back. |
| **Tools palette** or **ribbon** | The tools, grouped by tab. See [The tools](#the-tools). |
| **Options Bar** | A thin bar with the current tool's options: a wall's height and location line, a stair's width, a roof's slope… It changes with the tool. |
| **Properties** (Inspector) | The values of what's selected, or of the view when nothing is. See [Properties](#properties). |
| **Project Browser** (Navigator) | Every view, schedule, sheet and family in the project, with a minimap at the top. See [The Project Browser](#the-project-browser). |
| **Views** (middle) | The drawing area, one tab per open view. |
| **View control bar** (under each view) | The view's scale, detail level, visual style, temporary hide/isolate, and whether agents are connected. |
| **Status bar** (bottom) | What the tool wants next ("Click the wall's start"), and messages. |

## The tools

The tools are grouped on tabs (ribbon tabs in Rev, the rail of icons in BIMCraft):

| Tab | What's on it |
|---|---|
| **File** | New, Open, Save, Export (IFC, PDF, images), Settings. |
| **Architecture** | Wall, Door, Window, Column, Component, Roof, Floor, Ceiling, Stair, Ramp, Railing, Room, openings (Shaft, Dormer), Level, Grid. |
| **Structure** | Structural columns, beams, structural floors, footings, reinforcement. |
| **Plumbing, Electrical, Lightning Protection, Data** | The tools of each discipline: pipes, conduits, devices, conductors, cabling. |
| **Insert** | Link Model, Import CAD, Point Cloud, Import 3D Model, Insert from File. |
| **Annotate** | Dimensions, text, tags, spot elevations, detail lines, filled regions, groups, Measure. |
| **Massing** | Mass, and floors, walls and roofs made from a mass. |
| **Collaborate** | Co-Work, to work on a project with others. |
| **View** | Sections, elevations, 3D, sheets, schedules, Visibility/Graphics, filters, view templates, duplicate view, the user interface. |
| **Manage** | Materials, Project Parameters, Project Information, Units, Language, Phasing, Design Options, Line Weights, Object Styles, Snaps, Purge Unused, Inquiry. |
| **Modify** | The editing tools: Move, Copy, Rotate, Mirror, Align, Trim, Split, Offset, Delete, Paint. |
| *Plugin tabs* | Tabs that installed [[Plugins]] add. |

**The contextual tab.** When you pick a tool, or select something, a **contextual tab** appears (green in Rev; rows named for the tool at the top of the Tools palette in BIMCraft) (for example
*Modify | Place Wall* or *Modify | Walls*). It holds the options and actions for that tool or for what's selected, such as
Flip or Attach Top for walls. It goes away when you finish.

**More room (Rev):** double-click a ribbon tab to fold the ribbon to its tab names. Click a tab to see its tools for a moment;
double-click again to keep it open.

## Properties

<img src="images/icons/properties.png" width="32" height="32" alt="Properties icon">

The **Properties** palette shows the values of what's selected:

- At the top is the **Type Selector**: it shows the selected element's type, and lets you pick another (change a wall from
  *Generic - 200mm* to *Exterior - 300mm*).
- **Edit Type** opens **Type Properties**: the values every element of that type shares. Change them there and every
  element of the type changes. Use **Duplicate** to make a new type first, so the others stay as they were.
- Below are the **instance** values, grouped (Constraints, Dimensions, Identity Data, Phasing…). Type a new value and press
  Enter. If many elements are selected, the change goes to all of them at once.
- With nothing selected, Properties shows the **view's** values: its scale, view range, crop, phase and so on.

Lengths are shown and typed in the project's units. You can always type another unit: `3 m`, `10' 6"`.

## The Project Browser

The **Project Browser** lists everything in the project in a tree:

- **Views:** floor plans, ceiling plans, elevations, sections and 3D views. Double-click one to open it.
- **Schedules**, **Sheets** and **Families**.

Its tabs at the top show only Views, Schedules, Sheets or Families. The search box narrows the list as you type: every word
must match (`ceiling 2` finds the ceiling plan of Level 2), `*` stands for any letters, `?` for one.

Right-click an entry for more: duplicate a plan, delete a view, delete a type nobody uses.

**Moving palettes:** drag Properties or the Project Browser by its title. Strips show where it will dock: left, right or
bottom, or onto another palette as a tab, or anywhere else to float. If you close one, **PP** or **View > User Interface**
brings it back.

## Views and tabs

Each open view is a tab. You can:

- open a view by double-clicking it in the Project Browser, or a section or elevation mark in a plan;
- **float** a view in its own window: drag its tab out, or right-click the tab and choose **Float**. Drag it back to dock it;
- close every other view with **View > Close Inactive**.

The 3D view opens from the cube on the Quick Access Toolbar, or **View > 3D View**.

## Moving around

| To | Do |
|---|---|
| Zoom | Roll the mouse wheel. It zooms where the cursor is. |
| Pan | Hold the middle mouse button and drag. |
| Zoom to fit everything | **ZF** (or ZE, ZA), or the navigation bar. |
| Orbit in 3D | Hold **Shift** and the middle button, and drag. |
| Go back to the default 3D view | **Home** on the 3D view's navigation bar. |
| Thin lines on or off | **TL**. |

A 3D mouse (SpaceMouse) also works in the 3D view.

## Selecting

| To | Do |
|---|---|
| Select one element | Click it. |
| Add to the selection | **Ctrl** + click. |
| Remove from the selection | **Shift** + click. |
| Reach what's underneath (the wall under a door) | Hover, press **Tab** until it highlights, then click. |
| Select everything inside a box | Drag from **left to right**. |
| Select everything the box touches | Drag from **right to left**. |
| Select everything of the same type | Select one, then **SA**. |
| Start the same tool with the same type | Select one, then **CS** (Create Similar). |
| Clear the selection | **Esc**. |

The selection belongs to the model, not to the view: open another view, a schedule or the 3D view, and the same elements
stay selected. See [[Selecting]] for filtering and selecting by ID.

**Right-click** in any view for a menu of what you can do with the selection: Edit Type, Select All Instances, Delete,
Hide, Override Graphics, Zoom to Fit.

## Drawing precisely

**Snaps.** While a tool asks for a point, BIMCraft shows what the click would stick to, with a symbol and its name:

| Symbol | Snaps to |
|---|---|
| Square | an end |
| Triangle | a middle |
| Cross | where two lines cross |
| Circle | a centre |
| Right angle | the perpendicular from the last point |
| Diamond | the nearest point on a wall |
| Dot on a dashed line | an angle guide |

Turn snaps on and off in **Manage > Snaps**. For the next point only, type **SE** (endpoints), **SM** (midpoints), **SI**
(intersections), **SC** (centres), **SP** (perpendicular), **SN** (nearest), **SO** (no snap). **SS** brings them all back.

**The ruler.** While drawing, the new line shows its length and angle, and at a corner the angle between the two lines.
Hold **Shift** to keep a line square (horizontal or vertical).

**Typed lengths.** While a tool waits for the next point, type a length and press **Enter**: the line goes exactly that
far toward the cursor.

**Temporary dimensions.** Select a wall and its length shows; select a door and its distances to the walls beside it show.
Click a number and type a new one to move the element there.

<img alt="image" src="https://github.com/user-attachments/assets/068666cb-0021-46a9-a894-d7a8fae963a4" />

## Shortcuts

<img src="images/icons/keyboard.png" width="32" height="32" alt="Shortcuts icon">

BIMCraft uses Revit's two-letter shortcuts. **Hold Ctrl (Cmd on a Mac) and type the two letters** over a view: **Ctrl+W A**
starts Wall. A few you'll use all the time:

| Keys | Tool | Keys | Tool |
|---|---|---|---|
| WA | Wall | MV | Move |
| DR | Door | CO | Copy |
| WN | Window | RO | Rotate |
| RM | Room | MM | Mirror (pick axis) |
| CL | Column | AL | Align |
| CM | Component | TR | Trim/Extend to Corner |
| LL | Level | SL | Split |
| GR | Grid | OF | Offset |
| DI | Dimension | DE | Delete |
| TG | Tag | ME | Measure |
| TX | Text | VV | Visibility/Graphics |
| CR | Section | KS | Keyboard Shortcuts |

Plain keys: **Ctrl+Z** undo, **Ctrl+Y** redo, **Ctrl+S** save, **Ctrl+N** new, **Ctrl+O** open, **Ctrl+K** find any tool or
view by typing its name, **Esc** cancel, **Enter** finish a chain, **Space** flip or turn what you're placing.

**KS** opens the list of every shortcut. You can add your own, change one, or load a file of them (including Revit's own
shortcut file format). The full list: [[Keyboard Shortcuts]]. Your own looks, presets and shortcuts: [[Customizing the Desktop]].

## Settings and looks

**File > Settings** (or **Ctrl+,**, or the cog) holds:

- **User Interface:** theme, interface language, ribbon and palettes, and two on-screen aids for plans (the origin marker
  and the view's name). These never print.
- **Files:** background autosave and how often it runs; compressed save.
- **Updates:** whether to check for a new version at start.
- **Agents:** open the control port so an AI agent can work on the open project (see [[Working with Agents]]).
- **Assistant:** the AI chat's provider, model and key (see [[Assistant]]).
- **Co-Work:** network settings for working together (see [[Co-Work]]).
- **Performance:** draw the 3D view on the graphics card (on by default where there is one).

**Theme:** View > Dark Mode: Light, Dark, Dark UI (dark interface, light canvas), Light Canvas, or As the System. Sheets
always stay white paper.

**Language:** View > User Interface > Language: English, Português (Brasil), Español, Čeština, Français, Deutsch, Nederlands,
Italiano, Polski, Tiếng Việt, 简体中文 or 繁體中文. The window starts in your system's language. This is the interface's
language; what the **drawings** print is the project's own language (see [[Project Settings]]).

Settings are kept in `settings.json` in your settings folder, so they are there next time.

**File > Settings** (shown here in the BIMCraft look):

![File > Settings](images/window-settings.png)

## Saving and autosave

- **Ctrl+S** saves the project as a `.bimc` file. **File > Export** (Ctrl+P) writes PDF, DWG, DXF, IFC, pictures and spreadsheets, or prints: see [[Export]] and [[Publisher and Print Sets]].
- **Autosave** saves a recovery copy every two minutes while there are unsaved changes, beside the project as
  `<name>.bimb` (or in a temporary folder for an unsaved project). It's not your project file: it's only for recovery.
- If BIMCraft closed without saving, the next time you open the project it offers **Recover** (open the unsaved work),
  **Discard** (delete the copy) or **Postpone** (keep it for later, under **File > Recover Autosave**).

See [[Projects and Files]].

### In pictures

![The sample house in the BIMCraft look](images/window-sample.png)

*The sample house in the BIMCraft look.*

![The sample house in the Rev look](images/window-sample-rev.png)

*The sample house in the Rev look.*

![Find (Ctrl+K)](images/dlg-find.png)

*Find (Ctrl+K).*

---

## For agents

- **The desktop is a thin shell.** Every tool, button, field and dialog runs a command through `Session::execute`; the
  window never edits the model directly. Whatever a user does here, an agent can do with the same command. The command
  each tool runs is on that tool's wiki page.
- **One action, one undo step.** A dialog's OK/Apply sends its changes as one command; the undo list names each step.
- **The selection is the model's**, not a view's: it persists across views. The `elements` and `schedule` commands report
  ids; `select_by_id` and `ids_of` work with ids, GUIDs and IFC GlobalIds.
- **Working on the open window's project:** start the app with `bimcraft --control 0` (or File > Settings > Agents), then
  `bimcraft-cli mcp --connect`. See [[Working with Agents]].
- **Looking at the window without a display:** the repository's `docs/areas/looking-at-results.md` describes rendering
  screenshots of the desktop headlessly (egui_kittest) for checking UI changes.
- **Desktop settings** (`settings.json`, shortcuts, palette layout, recent files, favorites) live in the user's config
  folder (`%APPDATA%\BIMCraft`, `~/Library/Application Support/BIMCraft`, `$XDG_CONFIG_HOME/bimcraft` or
  `~/.config/bimcraft`), never in the project.
