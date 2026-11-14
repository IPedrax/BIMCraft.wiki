# Introduction

This page explains what BIMCraft is and the few ideas you need before you use it. If you already know Revit, skim it: the
ideas are the same.

**On this page:** [What is BIM?](#what-is-bim) · [What is BIMCraft?](#what-is-bimcraft) ·
[The ideas you need](#the-ideas-you-need) · [What BIMCraft is not (yet)](#what-bimcraft-is-not-yet) · [For agents](#for-agents)

---

## What is BIM?

**BIM** stands for **Building Information Modeling**.

With an ordinary drawing program you draw *lines*. A wall is two lines on a plan, two more on a section and two more on an
elevation, and if the wall moves you redraw all six.

With BIM you build a **model** of the building out of real parts: a wall, a door, a floor. Each part knows what it is,
how thick it is, what it is made of and what it touches. The drawings are not drawn by hand; they are **views** of the
model. Move a wall once, and the plan, the section, the elevation, the 3D view, the room areas and the door schedule all
change with it.

## What is BIMCraft?

BIMCraft is a BIM program that is:

- **Free and open-source.** MIT OR Apache-2.0. No account, no subscription, no licence server.
- **Familiar.** It follows the way Autodesk Revit works: the ribbon, Properties, the Project Browser, the two-letter
  shortcuts (WA for Wall, DR for Door). BIMCraft is its own program, written from scratch; it copies nothing from Autodesk.
- **Open.** It reads and writes **IFC**, the open standard for exchanging building models (ISO 16739), so it works with
  Revit, ArchiCAD, BlenderBIM and other tools. It can also read Revit's own `.rvt` files.
- **Built for agents.** Every button is also a **command** that an AI agent or a script can run. An agent can build a
  building, check its work and look at the drawings, just as you do.
- **Fast and native.** Written in Rust. It runs on Windows, Linux and macOS without a browser inside it.

BIMCraft comes in two programs:

| Program | What it is |
|---|---|
| `bimcraft` | The **desktop app**: the window you draw in. |
| `bimcraft-cli` | The **command line**: runs scripts, converts files, and serves the **MCP** connection that AI agents use. No window. |

## The ideas you need

### The model and its elements

The **model** is the whole building, saved in one `.bimc` file (older versions used `.bimcraft`, which still opens). Everything in it is an **element**: a wall, a door, a
room, a level, a dimension, even a view or a sheet.

Every element has:

- an **ID**, six digits from 100000 up, for people (you can type it in *Select by ID*);
- a **GUID**, a long code that never changes, which other elements use to point at it (a door holds its wall's GUID).

### Levels

A **level** is a floor height: *Level 1* at 0 mm, *Level 2* at 3000 mm. Walls, floors and rooms stand on a level. Each
level has its own **floor plan**. See [[Levels and Grids]].

### Categories, types and instances

- A **category** is the kind of element: Walls, Doors, Windows, Floors, Rooms.
- A **type** is a reusable recipe within a category: *Exterior - 300mm* is a wall type, *Single 900 x 2100* a door type.
  It sets the size and the materials.
- An **instance** is one placed element of a type: *this* wall, *that* door.

Change a type, and **every** instance of it changes. Change one instance (its height, its position), and only it changes.
That's the difference between *type properties* and *instance properties*. See [[Types and Materials]].

### Families

A **family** is a parametric object you can place many times: a table, a chair, a door, a luminaire. It has parameters
(width, height, material) and types that set them. BIMCraft has its own families, made in its own Family Editor. See
[[Components and Families]].

### Hosts

Some elements live inside others. A door or a window is **hosted** by its wall: it cuts a hole in it and moves with it.
Delete the wall and its doors go too.

### Views

A **view** shows the model in one way: a **floor plan** (cut horizontally, looking down), a **ceiling plan** (looking up),
a **section** (cut vertically), an **elevation** (looking at one side), a **3D view**, a **schedule** (a table) or a
**sheet** (a page to print). Views don't hold drawings of their own; they are drawn from the model every time.

Each view has its own **scale**, **detail level** and **visibility** settings. See [[Floor Plans]], [[Sections and Elevations]],
[[3D View]], [[Schedules]], [[Sheets]].

### Model and annotation

- **Model elements** are the real building: walls, floors, doors. They show in every view.
- **Annotation** is what you add to explain a drawing: dimensions, tags, text, detail lines. It belongs to one view only.

### Commands

Everything you do in BIMCraft runs a **command**. Clicking the Wall tool and drawing runs the `wall` command; changing a
height in Properties runs `modify`. That has three good consequences:

1. **Every step can be undone** (Ctrl+Z).
2. **Every step is checked.** After each command BIMCraft checks the whole model against its rules (a door must fit in
   its wall, a wall's top must be above its base…). If the change breaks a rule, it is taken back and a message tells
   you what to fix. The model can never be left broken.
3. **Agents and scripts can do everything you can**, with the same commands. See [[Working with Agents]].

### Units

You can work in millimetres, centimetres, metres, inches or feet and inches (Manage > Project Units). This only changes
what you **see and type**. Inside, BIMCraft keeps everything in **millimetres**, and so do files and commands. Directions:
**x** points east, **y** north, **z** up.

## What BIMCraft is not (yet)

BIMCraft is in early, fast development. It is honest about what's missing:

- It reads Revit files, but it doesn't write them. To send a model to Revit, export IFC.
- It doesn't open Autodesk families (`.rfa` content is never used); it has its own.
- Some Revit tools are missing or simpler. The [ROADMAP](https://github.com/IPedrax/BIMCraft/blob/main/ROADMAP.md) lists
  what comes next.
- The macOS app hasn't been tried by hand yet.

---

## For agents

The concepts above map onto the engine as follows:

| Concept | In the engine |
|---|---|
| Model | `Model` (`crates/core/src/model.rs`), held by a `Session` (`engine.rs`) that runs commands, keeps undo and rolls back on failure. |
| Element | An entry of `Model::elements`, tagged by `category`; `inspect` and `elements` list them. |
| ID / GUID | `ids.rs`. Commands accept an element's six-digit id; files and references hold GUIDs. Library entries (types, materials, families, phases…) have ids counting down from 999999. |
| Command | An entry of `ALL` in `crates/core/src/commands.rs`: an `id`, a label, a Revit-style shortcut, a params doc and a JSON `run`. `bimcraft-cli commands` prints the catalog. |
| Validation | `Model::check` runs after every command; failure rolls the model back and the command returns an error saying what to fix. |
| Units | Every command parameter and file value is in millimetres; angles in degrees; x east, y north, z up. `units` changes display only. |
| Strict input | Command params are `deny_unknown_fields`: a misspelled key is an error. Files are read leniently: unknown fields are left out and listed as `left_out` by `open`. |

Start with [[Working with Agents]] for how to connect, then each tool page's **For agents** section for its command.
