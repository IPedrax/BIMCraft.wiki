# Wiki Plan

This page explains how the wiki is organised, how each page is written, and which pages are finished. Read it before you
add or change a page.

## Who the wiki is for

The wiki has two kinds of readers, and every tool page serves both:

1. **People** who design buildings with BIMCraft. They get plain, simple English: what a tool is for, how to use it
   step by step in the desktop app, what each option does, and what to do when something goes wrong. No programming is
   needed to follow it.
2. **Agents** (AI assistants, scripts and programs) that drive BIMCraft through its commands, over MCP or the command line.
   They get the exact command name, every parameter with its type and default, examples that run as they are, what the
   command returns, and the rules it is checked against. This part always comes **at the bottom of the page**, under
   **For agents**, so people can stop reading before it.

## How the wiki is organised

The sidebar follows this order. Every page below is written (✅). Pages still to be improved with pictures are noted in the list of work at the end.

### 1. Start here

| Page | What it holds | Status |
|---|---|---|
| [[Home]] | Welcome, what BIMCraft is in two lines, where to go next | ✅ |
| [[Introduction]] | What BIM is, what BIMCraft is, the ideas you need (model, elements, levels, types, views, commands) | ✅ |
| [[Features]] | Everything BIMCraft can do, grouped, each linking to its tool page | ✅ |
| [[Installing]] | Downloads for Windows, Linux and macOS, and building from source | ✅ |
| [[Getting Started]] | Your first house, step by step, in the window and with a script | ✅ |
| [[Desktop Tour]] | The window: ribbon, Properties, Project Browser, views, shortcuts, settings | ✅ |
| [[Working with Agents]] | How agents drive BIMCraft: commands, scripts, the CLI, the MCP server, the control port | ✅ |
| [[Glossary]] | Every BIM word the wiki uses, in plain English | ✅ |
| [[Project Browser and Navigator]] | The Project Browser, the minimap, the Inspector's pictures, moving palettes | ✅ |
| [[Customizing the Desktop]] | Settings, the two looks, themes and colours, scale, Edit Tools, presets, shortcuts, Find, the start page | ✅ |
| [[Tool Icons]] | Every icon by tab, with its tool and page | ✅ |
| [[Contributing]] | How anyone can help: issues, pull requests, and contributing with an AI agent, step by step | ✅ |

### 2. Tools

One page per tool or per small family of tools. Grouped as the ribbon groups them.

**Model the building**

| Page | Tools (commands) | Status |
|---|---|---|
| [[Levels and Grids]] | Level, Grid | ✅ |
| [[Walls]] | Wall, Flip, Attach Top/Base | ✅ |
| [[Curtain Walls]] | Curtain Wall, Edit Pattern, panel and mullion types, Curtain Grid, Add/Remove Segments, Replace Panel with Wall | ✅ |
| [[Doors and Windows]] | Door, Window | ✅ |
| [[Floors]] | Floor, slope arrow | ✅ |
| [[Ceilings]] | Ceiling | ✅ |
| [[Shafts]] | Shaft Opening | ✅ |
| [[Sketch Mode]] | Sketch, Edit Boundary | ✅ |
| [[Shape Editing]] | Modify Sub Elements, Add Point, Add Split Line, Reset Shape, Falls | ✅ |
| [[Roofs and Dormers]] | Roof by Footprint, Roof by Extrusion, Gable Edge, Dormer | ✅ |
| [[Stairs Ramps and Railings]] | Stair (flights, landings, winders, spirals, by risers, multistorey), stair types, Building Codes, Code Check, Ramp, Railing | ✅ |
| [[Rooms]] | Room, Room Separator, Room Finish, Area and Volume Computations | ✅ |
| [[Columns]] | Column | ✅ |
| [[Reference and Work Planes]] | Reference Plane, Work Plane, Edit Work Plane | ✅ |
| [[Adaptive Components]] | Capture Adaptive Context, Place Adaptive Instances, Move Adaptive Point, Evaluate Adaptive Placement | ✅ |
| [[Components and Families]] | Component, Load Family, Family Editor, Symbol Sets, Flip, Favorites | ✅ |
| [[Massing]] | Mass, Mass Floors, Wall/Floor/Roof by Face, Update to Face, Show Mass | ✅ |
| [[Property Lines]] | Property Line | ✅ |

**Disciplines**

| Page | Tools (commands) | Status |
|---|---|---|
| [[Structure]] | Structural Column, Beam, Isolated Footing, Wall Footing, structural floors, steel sections, Timber Wall Framing | ✅ |
| [[Reinforcement]] | Rebar, Reinforce, Reinforcement Presets | ✅ |
| [[Plumbing and HVAC]] | Pipe, Duct, fixtures, fittings, accessories, Pipe Network | ✅ |
| [[Electrical]] | Conduit, Cable Tray, Wire, devices, Voltages, Distribution Systems, Wire Types, Panel, Panel Schedule, Demand Factors | ✅ |
| [[Lightning Protection]] | Down Conductor, Earthing Conductor, air terminals, electrodes | ✅ |
| [[Data Cabling]] | Cabling, outlets, racks, patch panels | ✅ |
| [[Engineering Checks]] | Circuit, Conduit Fill, Drain and Vent Size, Water, Reservoir, Storm, Hydrants, Load Points, DR, DPS, Demand, Bathroom Volumes | ✅ |

**Modify**

| Page | Tools (commands) | Status |
|---|---|---|
| [[Selecting]] | Click, box, Tab, Filter, Select by ID, IDs of Selection | ✅ |
| [[Modify Tools]] | Modify, Move, Copy, Rotate, Mirror, Align, Trim/Extend, Offset, Split, Delete, Match Properties, Pin, Unpin, Wall Length | ✅ |
| [[Lines and Curves]] | Join into Polyline, Fillet Arc, Add/Delete Vertex, Convert Spline, Explode | ✅ |
| [[Undo and Redo]] | Undo, Redo | ✅ |

**Annotate**

| Page | Tools (commands) | Status |
|---|---|---|
| [[Dimensions]] | Aligned, Linear, Angular, Radial, Arc Length, 3D dimensions, locks and EQ, Dimension Types, Delete Dimension Segment | ✅ |
| [[Text]] | Text, Text Types | ✅ |
| [[Tags and Spot Elevations]] | Tag by Category, Spot Elevation, Spot Slope, Spot Coordinate, Spot Coordinate Types | ✅ |
| [[Detail Lines and Line Styles]] | Detail Line, Linework, Line Styles, Line Patterns | ✅ |
| [[Filled Regions and Fill Patterns]] | Filled Region, Filled Region Types, Fill Patterns, Make Fill Pattern | ✅ |
| [[Groups]] | Create Group, Model Group, Detail Group, Edit Group, Exclude, Restore All Excluded, flexible groups, Repeating Detail, Ungroup | ✅ |
| [[Measure]] | Measure | ✅ |

**Views**

| Page | Tools (commands) | Status |
|---|---|---|
| [[Floor Plans]] | Plans, ceiling plans, view range, crop, duplicate view, Underlay | ✅ |
| [[Sections and Elevations]] | Section, Elevation | ✅ |
| [[3D View]] | 3D view, Fly Mode, Section Box, Perspective, Camera, Work Plane, Graphic Display Options, Paint | ✅ |
| [[View Settings]] | Scale, Detail Level, Visual Style | ✅ |
| [[Visibility and Graphics]] | Visibility/Graphics, hide and isolate, View Filters, View Templates | ✅ |
| [[Line Weights and Object Styles]] | Line Weights, Object Styles, Technical Standards | ✅ |

**Documents**

| Page | Tools (commands) | Status |
|---|---|---|
| [[Sheets]] | Sheet, Place View, Title Blocks, Title Block Values, View/Sheet Sets, Publisher, PDF | ✅ |
| [[Schedules]] | Schedule, fields, filters, sorting, formulas, export | ✅ |

**Project data and settings**

| Page | Tools (commands) | Status |
|---|---|---|
| [[Types and Materials]] | Edit Type, Delete/Rename Type, Materials, Paint, Purge Unused | ✅ |
| [[Project Parameters]] | Parameters, Shared Parameters, dictionaries, import, export, batch, merge, purge, family parameters | ✅ |
| [[Classification]] | Classification Manager: systems, tables, parameters, by hand and with the AI, IFC | ✅ |
| [[Project Information]] | Project Information | ✅ |
| [[Phasing and Design Options]] | Phases, Phase Filters, Demolish, Design Options | ✅ |
| [[Project Settings]] | Units, Language, Technical Standards | ✅ |
| [[Coordinates and Location]] | The three points, the Location window, map systems (EPSG), Specify Coordinates, Rotate Project North, Convert, spot coordinates, IFC | ✅ |
| [[Purge and Inquiry]] | Purge Unused, Select by ID, IDs of Selection | ✅ |

**Files and exchange**

| Page | Tools (commands) | Status |
|---|---|---|
| [[Projects and Files]] | New, Open, Save, Insert from File, Autosave, Recover | ✅ |
| [[Export]] | File > Export: every format, the page, regions, PDF/A, printing | ✅ |
| [[Publisher and Print Sets]] | Print sets (View/Sheet Sets), the Publisher, file name templates | ✅ |
| [[IFC]] | IFC import and export | ✅ |
| [[Revit Files]] | Reading `.rvt` and `.rfa` | ✅ |
| [[Linked Models]] | Link Model, Reload Links | ✅ |
| [[CAD Import]] | Import CAD, Link CAD, CAD Layers, Reload CAD, Query | ✅ |
| [[Point Clouds]] | Point Cloud | ✅ |
| [[3D Model Import]] | Import 3D Model (OBJ, glTF) | ✅ |

**Working together and AI**

| Page | Tools (commands) | Status |
|---|---|---|
| [[Assistant]] | The AI chat inside the app | ✅ |
| [[Co-Work]] | Host and join shared sessions | ✅ |

**Extend and look up**

| Page | Tools (commands) | Status |
|---|---|---|
| [[PyAddins]] | PyAddins tab, Script Automation (Player), buttons, the form, the agent skill | ✅ |
| [[Plugins]] | WebAssembly plugins | ✅ |
| [[Updates]] | Update check and install | ✅ |
| [[Inspecting the Model]] | Inspect, Elements, Library, Render | ✅ |

### 3. Reference

| Page | What it holds | Status |
|---|---|---|
| [[All Commands]] | Every command in one table: id, label, shortcut, menu, page | ✅ |
| [[Keyboard Shortcuts]] | Every two-letter shortcut and key | ✅ |
| [[Troubleshooting]] | When BIMCraft won't start, a command is refused, a file won't open | ✅ |

## How a tool page is written

Every tool page has the same shape, so readers always know where to look.

```markdown
# <Page title>

One or two sentences: what these tools are for.

**On this page:** links to each tool's section, then "For agents".

## <Tool name>

### What it is
### When to use it
### How to use it        (numbered steps in the desktop app, with the ribbon path and the shortcut)
### Options              (the Options Bar and Properties, one row per option, in plain words)
### Good to know         (how it behaves with other elements, tips)
### If something goes wrong   (the messages you may see and what to do)

(repeat for each tool on the page)

---

## For agents

### `<command>`  (shortcut, menu)
- Parameters: a table of name, type, default, meaning.
- Examples: script lines that run as they are (checked with `bimcraft-cli run --script`).
- Returns: what comes back.
- Checks and errors: the rules `Model::check` holds it to, and the messages.
- Related commands.
```

## Writing rules

- **Plain English for people.** Short sentences. One idea per sentence. Say "click", "type", "press". Explain a word the
  first time it is used, or link it to the [[Glossary]].
- **Exact for agents.** Parameter names, types and defaults come from the command catalog (`bimcraft-cli commands`), never
  from memory. Every example is run with `bimcraft-cli run --script` before it goes in.
- **Millimetres.** Every length in a command is in millimetres, whatever units the project shows.
- **Show it.** Where a picture helps, render it with `bimcraft-cli` and put it in `images/`. Pictures of the window (dialogs, palettes, the ribbon) are taken with an egui_kittest test that drives the app and
  saves `Harness::render()`, as `docs/areas/looking-at-results.md` describes; icons are in `images/icons/`, one per icon.
- **One home per fact.** A tool is explained on its own page; other pages link to it.
- **Clean-room.** Nothing copied from Autodesk's help, icons or files. Revit is named only to say "it works as Revit's does".
- **Keep it true.** When a command changes, its page changes in the same pull request.

## How to publish the wiki

The wiki is its own git repository: `https://github.com/IPedrax/BIMCraft.wiki.git`. GitHub creates it when the first page
is saved in the browser. After that:

```sh
git clone https://github.com/IPedrax/BIMCraft.wiki.git
# copy or edit the pages, then
git add -A && git commit -m "Wiki: <what changed>" && git push
```

Page names come from file names: `Getting-Started.md` is the page **Getting Started**. `_Sidebar.md` and `_Footer.md` show
on every page.
