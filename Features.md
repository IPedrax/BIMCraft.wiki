# Features

Everything BIMCraft can do, grouped the way the ribbon groups it. Each line links to the page that explains the tool. This
list follows version 0.12. BIMCraft is in early development, so a few things are simpler than in Revit; the
[ROADMAP](https://github.com/IPedrax/BIMCraft/blob/main/ROADMAP.md) says what comes next.

**On this page:** [Model](#model-the-building) · [Disciplines](#disciplines) · [Modify](#modify-and-select) ·
[Annotate](#annotate) · [Views](#views) · [Documents](#documents) · [Project data](#project-data) ·
[Files](#files-and-exchange) · [Working together](#working-together-and-ai) · [The app](#the-app) · [For agents](#for-agents)

---

## Model the building

| Feature | What you can do | Page |
|---|---|---|
| **Levels** | Add floor heights. Each level gets its own floor plan and ceiling plan. Levels show in sections, elevations and 3D. | [[Levels and Grids]] |
| **Grids** | Draw column grid lines that name themselves 1, 2, 3… or A, B, C…, with bubbles at both ends. | [[Levels and Grids]] |
| **Walls** | Draw straight or curved walls in chains. Walls are built of layers (brick, insulation, block, plaster…). Corners join cleanly at any angle. A wall's top can stop at a level, at a height, or follow the roof or floor above it. | [[Walls]] |
| **Doors and windows** | Click a wall to put a door or window in it. They cut their own hole, number themselves (1, 2, 3…), and move with their wall. Single, double and sliding doors; fixed, casement and sliding windows; or your own families. | [[Doors and Windows]] |
| **Floors** | Make a floor from the walls around it with one click, or draw its outline. Floors can have holes, slope along a slope arrow, or be shaped with points and creases (for falls to a drain). | [[Floors]], [[Shape Editing]] |
| **Ceilings** | Click inside a room for a ceiling that fills it, at 2600 mm unless you say otherwise. Tiled ceilings show their grid in the ceiling plan. | [[Ceilings]] |
| **Shafts** | Cut a vertical hole through every floor, ceiling and roof it passes (for a lift or a stair). | [[Shafts]] |
| **Roofs** | Click inside the walls for a hipped roof over any shape of building, with valleys, gable ends and courtyards worked out for you. Or draw a roof by extrusion (gable or shed). Each edge can have its own slope. | [[Roofs and Dormers]] |
| **Dormers** | Click a roof slope to add a dormer with its own small roof and walls; the main roof opens under it. | [[Roofs and Dormers]] |
| **Curtain walls** | Glazed façades and shopfronts: a wall whose type holds a grid pattern of panels and mullions, edited in a visual pattern editor. Fit the grid to any length, change one panel or mullion, add grid lines, merge panels, put a door in a panel. | [[Curtain Walls]] |
| **Stairs** | Draw a stair along a line, flight by flight and landing by landing, straight or curved: L, U, winders, spirals, multistorey, or riser by riser. Its type says how it is built (cast concrete, stringers, a centre stringer, treads in a wall), and it is checked live against a building code (NBR 9050, NBR 9077, IBC, DIN 18065, Japan). | [[Stairs Ramps and Railings]] |
| **Ramps** | Like stairs, at a slope (1 in 12 by default). | [[Stairs Ramps and Railings]] |
| **Railings** | Click a stair or ramp for a railing down each side, or draw one along a path. | [[Stairs Ramps and Railings]] |
| **Rooms** | Click inside walls to make a room. It finds its own boundary, area, perimeter and volume, and follows the walls when they move. | [[Rooms]] |
| **Columns** | Place rectangular or round architectural columns, at any angle. | [[Columns]] |
| **Components and families** | Place furniture, fixtures and equipment from families: tables, chairs, beds, sofas, desks, wardrobes, cabinets, WCs, basins, bathtubs and more. Make your own in the Family Editor. | [[Components and Families]] |
| **Reference planes** | Draw reference planes (upright or sloped) and place components on them, a level or a face. | [[Reference and Work Planes]] |
| **Adaptive components** | Families whose points are placed on and follow project references. | [[Adaptive Components]] |
| **Massing** | Sketch a building's volume as a mass, then make floors, walls and a roof from its faces. | [[Massing]] |
| **Property lines** | Draw the plot's outline with survey bearings, its area and perimeter. | [[Property Lines]] |

## Disciplines

| Feature | What you can do | Page |
|---|---|---|
| **Structure** | Structural columns, beams (concrete, or steel I, H, U, L, T, RHS and CHS sections from an IPE/HEA/HEB catalogue), isolated footings, wall footings and structural floors. | [[Structure]] |
| **Reinforcement** | Reinforcing bars and hoops in beams, columns, footings and floors, by hand or by rules; bar schedules with weights. | [[Reinforcement]] |
| **Plumbing and HVAC** | Pipes and ducts that slope and rise, plumbing fixtures, fittings and valves, in named systems. | [[Plumbing and HVAC]] |
| **Electrical** | Conduits, cable trays and wires; distribution boards, outlets, switches and luminaires; the project's voltages, distribution systems and wire types. | [[Electrical]] |
| **Lightning protection** | Air terminals, down conductors, earthing electrodes, inspection boxes and earthing conductors (NBR 5419 vocabulary). | [[Lightning Protection]] |
| **Data cabling** | Data and voice outlets, racks, patch panels and structured cabling (NBR 14565 vocabulary). | [[Data Cabling]] |
| **Engineering checks** | Size a circuit, a conduit's fill, sanitary drains and vents, cold-water pipes and reservoirs, storm drains, hydrants; count a dwelling's load points; check residual-current and surge protection; find an installation's demand. Mostly by Brazilian standards (NBR). | [[Engineering Checks]] |

## Modify and select

| Feature | What you can do | Page |
|---|---|---|
| **Selection** | Click, Ctrl to add, Shift to remove, Tab to reach what's underneath, boxes left-to-right or right-to-left. The selection stays as you change views. Filter it by category or by a parameter. | [[Selecting]] |
| **Properties** | Change any value of one element, or of many at once, in one step. | [[Desktop Tour]] |
| **Modify tools** | Move, Copy, Rotate, Mirror, Align, Offset, Split, Trim/Extend to Corner, Delete, Match Properties. Joined walls stretch to stay joined. | [[Modify Tools]] |
| **Lines and curves** | Join into Polyline, Fillet Arc, Add/Delete Vertex, Convert Spline, Explode. | [[Lines and Curves]] |
| **Snaps** | Ends, middles, centres, crossings, perpendiculars, nearest; angle guides and a ruler while you draw. Type a length while drawing to go exactly that far. | [[Desktop Tour]] |
| **Undo and redo** | Up to the last 200 steps, each named for what it did. | [[Undo and Redo]] |

## Annotate

| Feature | What you can do | Page |
|---|---|---|
| **Dimensions** | Aligned, linear, angular, radial, diameter and arc length dimensions; chains; locked and equal (EQ) dimensions that hold the model in place; dimensions in 3D. | [[Dimensions]] |
| **Text** | Notes on plans, sections and sheets, with text types and your choice of font. | [[Text]] |
| **Tags and spots** | Tag any element; spot elevations and spot slopes that read heights and falls. | [[Tags and Spot Elevations]] |
| **Detail lines** | 2D lines, arcs, circles, splines and polylines in line styles of your own. | [[Detail Lines and Line Styles]] |
| **Filled regions** | Hatched and masking regions with fill patterns, including patterns you draw yourself or load from PAT files. | [[Filled Regions and Fill Patterns]] |
| **Groups** | Model groups and detail groups: place them again and again, Edit Group changes every copy, Exclude one member, flexible groups that stretch with the levels; repeating details. | [[Groups]] |
| **Measure** | A ruler between two points with its length, angle and x/y parts. | [[Measure]] |

## Views

| Feature | What you can do | Page |
|---|---|---|
| **Floor and ceiling plans** | A plan and a reflected ceiling plan per level, with Revit's view range (cut plane, bottom, view depth), crop regions, duplicates and dependent views. Show any plan, section or elevation faintly under a view to trace from (underlay). | [[Floor Plans]] |
| **Sections and elevations** | Cut a section anywhere; place elevations looking at any side. | [[Sections and Elevations]] |
| **3D view** | Orbit, pan and zoom; perspective cameras; section box; work planes; shaded, hidden line or wireframe; edges, silhouettes and ambient shadows; paint faces; fly through it with W A S D and the mouse. Drawn on the graphics card where one is available. | [[3D View]] |
| **Scale, detail and style** | Each view's scale (metric or imperial), detail level (coarse, medium, fine) and visual style. | [[View Settings]] |
| **Visibility and graphics** | Hide or override categories, elements and filters per view; temporary hide and isolate; view filters; view templates. | [[Visibility and Graphics]] |
| **Line weights and styles** | Pens 0 to 16, true line weights on paper, object styles per category, by technical standard (ISO, NBR, ANSI, EU, JIS). | [[Line Weights and Object Styles]] |

## Documents

| Feature | What you can do | Page |
|---|---|---|
| **Sheets** | ISO A0–A4, B1–B4, ARCH, ANSI or custom sizes; built-in or your own title blocks with fields; place plans, sections, elevations, 3D views and schedules; print to PDF. | [[Sheets]] |
| **Schedules** | Tables of rooms, doors, windows, walls and every other category: choose fields, add formulas, filter, sort, group and total; export to a spreadsheet. Click a row to select its element. | [[Schedules]] |

## Project data

| Feature | What you can do | Page |
|---|---|---|
| **Types** | Edit, duplicate, rename and delete types; layers of walls, floors, roofs and ceilings. | [[Types and Materials]] |
| **Materials** | A material library with colours, cut and surface patterns, and textures (drawn in code or from your own pictures). | [[Types and Materials]] |
| **Project parameters** | Your own values on elements (text, numbers, lengths, areas, yes/no…), in schedules, tags and IFC; dictionaries, import and export, merge and purge. | [[Project Parameters]] |
| **Project information** | The project's name, number, client, address and more, used by title blocks. | [[Project Information]] |
| **Phasing** | Existing, demolished, new and temporary work, shown by phase filters. | [[Phasing and Design Options]] |
| **Design options** | Keep alternative designs side by side and pick one. | [[Phasing and Design Options]] |
| **Units and language** | Metric or imperial units; the project's drawings in English, Portuguese, Spanish, Swedish, Czech, French, German, Dutch, Italian, Polish or Vietnamese. | [[Project Settings]] |
| **Classification** | Give elements Uniclass, OmniClass, UniFormat, MasterFormat, NBR 15965, CoClass, CCI, NL-SfB or COBie codes from the tables you hold, by hand or with the AI assistant; written to IFC. | [[Classification]] |
| **Coordinates** | Project Base Point, Survey Point, named sites and shared coordinates, written to IFC as a georeference. | [[Coordinates and Location]] |

## Files and exchange

| Feature | What you can do | Page |
|---|---|---|
| **Projects** | Save `.bimc` projects (optionally compressed), templates (`.bimt`) and backups. New starts from your templates. Background autosave and recovery. | [[Projects and Files]], [[Project Templates]] |
| **IFC** | Open IFC2x3 and IFC4 files from Revit and other tools; export IFC4, IFC4.3 and IFC2x3. | [[IFC]] |
| **Revit files** | Read `.rvt` and `.rfa` files (2015–2027): levels, walls, floors, ceilings, doors, windows, columns, rooms, roofs and more. Read only. | [[Revit Files]] |
| **Linked models** | Show another project or IFC as a reference to draw over. | [[Linked Models]] |
| **CAD** | Import or link DXF and DWG drawings. | [[CAD Import]] |
| **3D models** | Import OBJ and glTF models as components. | [[3D Model Import]] |
| **Point clouds** | Bring in PTS, XYZ, PLY, LAS and E57 scans. | [[Point Clouds]] |
| **Export** | Views and sheets as PDF, SVG, PNG, JPEG, DXF and DWG (experimental); the 3D scene as glTF, OBJ and STL; schedules as CSV, XLSX and ODS; issues as BCF. | [[Export]], [[Publisher and Print Sets]] |
| **Insert from File** | Bring elements from another project into this one. | [[Projects and Files]] |

## Working together and AI

| Feature | What you can do | Page |
|---|---|---|
| **Agents** | Every command can be run by an AI agent over MCP, by a script, or from the command line, on a project of its own or on the one open in your window. | [[Working with Agents]] |
| **Assistant** | A chat inside BIMCraft with Claude, OpenAI's models or Gemini, on your own key, that changes the open project for you. Each message is one undo step. | [[Assistant]] |
| **Co-Work** | Work on one project with others at the same time, on the same network or over the internet, encrypted. | [[Co-Work]] |
| **PyAddins** | Your own tools in Python: run them from the Player with a form, or as buttons on the PyAddins tab. An AI agent can write them for you. | [[PyAddins]] |
| **Plugins** | Add your own tools as WebAssembly plugins that run in a sandbox. | [[Plugins]] |

## The app

| Feature | What you can do | Page |
|---|---|---|
| **Familiar layout** | Ribbon, contextual Modify tab, Options Bar, Properties, Project Browser, tabs, floating views and docking palettes. | [[Desktop Tour]] |
| **Shortcuts** | Revit's two-letter shortcuts, and your own (KS). | [[Keyboard Shortcuts]] |
| **Themes** | Light, dark, dark interface with a light canvas, or as the system. | [[Desktop Tour]] |
| **Interface languages** | English, Português (Brasil), Español, Čeština, Français, Deutsch, Nederlands, Italiano, Polski, Tiếng Việt, 简体中文, 繁體中文. | [[Desktop Tour]] |
| **Updates** | BIMCraft tells you when a new version is out and can install it itself. | [[Updates]] |
| **Platforms** | Windows, Linux (AppImage, Flatpak, deb, rpm, Arch, tarball; x86_64, Arm and RISC-V) and macOS. | [[Installing]] |

### In pictures

![The sample house in the BIMCraft look](images/window-sample.png)

*The sample house in the BIMCraft look.*

---

## For agents

- The full list of commands is printed by `bimcraft-cli commands` (JSON: `id`, `label`, `aliases` (shortcuts), `menu`,
  `files`, `params`), and over MCP by `list_commands {filter?}`. [[All Commands]] lists them by page.
- Each feature above is one or more commands; the page linked in the row has a **For agents** section with the command's
  parameters, examples and checks.
- What the engine has in a given project (levels, types, families, materials, phases, view templates, warnings) is
  returned by `inspect` (MCP: `inspect_model`). Ask it rather than assuming a type or family exists: names follow the
  project's language.
- The authoritative, detailed status of every area is the README's *What works today* table and `docs/areas/*.md` in the
  repository.
