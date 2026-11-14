# Getting Started

Build your first small house in about fifteen minutes: walls, a door, windows, rooms, a floor, a roof, then a section, a
3D view and a sheet. Each step says what to click and why. At the end, the same house is built again with a script, the way
an agent would do it.

You need BIMCraft installed: see [[Installing]].

> **Where are the tools?** BIMCraft starts in its own look, with the tools in a **Tools palette** on the left (pick the
> **Architecture** icon on its rail for the tools below). If you prefer Revit's ribbon, switch to the **Rev** profile in
> **File > Settings > User Interface**. Either way, **Ctrl+K** finds any tool by name. See [[Desktop Tour]].

**On this page:** [1. A new project](#1-start-a-new-project) · [2. Walls](#2-draw-the-outside-walls) ·
[3. An inside wall](#3-add-an-inside-wall) · [4. Door and windows](#4-add-a-door-and-windows) · [5. Rooms](#5-add-rooms) ·
[6. Floor](#6-add-a-floor) · [7. Roof](#7-add-a-roof) · [8. Look at it](#8-look-at-it-in-3d-and-in-section) ·
[9. A sheet](#9-put-it-on-a-sheet) · [10. Save](#10-save-and-export) · [The same with a script](#the-same-house-with-a-script) ·
[For agents](#for-agents)

---

## 1. Start a new project

1. Start BIMCraft. The start page opens.
2. Click **New Project**.

You get an empty project with two levels: **Level 1** at 0 mm and **Level 2** at 3000 mm. The **Level 1** floor plan is open.

> **Tip:** to look around a finished model first, click the **sample house** on the start page.

## 2. Draw the outside walls

We'll draw an 8 m × 6 m rectangle of 300 mm walls.

1. On the **Architecture** tab, click **Wall** (or hold Ctrl and type **W A**).
2. In **Properties**, open the **Type Selector** at the top and choose **Exterior - 300mm**.
3. Click a point near the bottom left of the view. That's the first corner.
4. Move the mouse **up**. Type `6000` and press **Enter**. A 6 m wall appears.
5. Move the mouse **right**, type `8000`, Enter.
6. Move **down**, type `6000`, Enter.
7. Click back on the **first corner** to close the rectangle.
8. Press **Esc** to finish.

**Why clockwise?** A wall's outside face is on the **left** as you draw. Going round clockwise (up, right, down, left) puts
the outside face outwards: the brick ends up outside, the plaster inside.

## 3. Add an inside wall

1. Click **Wall** again and pick **Interior - 100mm** in the Type Selector.
2. Click the **middle** of the bottom wall (a small triangle shows when you're on the middle).
3. Click the middle of the top wall (hold **Shift** to keep the line straight).
4. Press **Esc**.

The new wall joins the outside walls by itself.

## 4. Add a door and windows

1. Click **Door** (Ctrl+**D R**). Move over the bottom wall, left of the inside wall. The door shows where it will go, with
   its distance to each end of the wall.
2. Click to place it. Press **Space** before clicking to flip which way it opens.
3. Click **Window** (Ctrl+**W N**) and click the right-hand wall, and the left-hand wall.
4. Press **Esc**.

Doors and windows number themselves and cut their own holes. If you move a wall, they go with it.

## 5. Add rooms

1. Click **Room** (Ctrl+**R M**).
2. Click inside the left half. The room's outline and area show before you click.
3. Click inside the right half.
4. Press **Esc**.
5. Select a room tag's room, and in **Properties** type a **Name**: *Living*, then *Bedroom*.

The area follows the walls: move a wall, and the areas change.

## 6. Add a floor

1. Click **Floor**.
2. Click inside the walls. A floor slab goes under the whole outline.

## 7. Add a roof

1. Click **Roof**.
2. In the **Options Bar**, check the **slope** (30° is a common choice) and the **overhang**.
3. Click inside the walls. A hipped roof goes on **Level 2**, over the walls and past them by the overhang.

For a gable end, select the roof, click **Gable Edge** on the green tab, and click a short edge.

## 8. Look at it in 3D and in section

- Click the **cube** on the Quick Access Toolbar for the **3D view**. Hold **Shift + middle mouse button** and drag to orbit.
- Go back to the Level 1 plan. On the **View** tab click **Section** (Ctrl+**C R**), click left of the house, then right of
  it. The section looks to the left of the line you drew, so drawn left to right it looks north. Double-click its mark to open it.

## 9. Put it on a sheet

1. **View > Sheet** makes a new sheet (A101).
2. On it, **Place View** and pick the **Level 1** plan; click where it goes. Do the same for the 3D view.
3. **File > Export** writes the sheets as a **PDF**.

## 10. Save and export

- **Ctrl+S** saves the project as a `.bimc` file.
- **File > Export** writes **IFC** (for other BIM programs), **PDF** (the sheets), and **PNG** or **SVG** (the view on screen).

That's a whole BIM workflow. Next, read the tool pages in the sidebar for each tool's options, or the [[Desktop Tour]].

---

## The same house with a script

Everything above is a command. This script builds the same house. Save it as `house.txt`:

```text
# Outside walls, clockwise so they face out
wall {"points": [[0,0],[0,6000],[8000,6000],[8000,0]], "closed": true, "type": "Exterior - 300mm"}
# Inside wall
wall {"points": [[4000,0],[4000,6000]], "type": "Interior - 100mm"}
# Door in the bottom wall, windows in the side walls
door {"at": [2000, 0]}
window {"at": [8000, 3000]}
window {"at": [0, 3000]}
# Rooms
room {"point": [2000, 3000], "name": "Living"}
room {"point": [6000, 3000], "name": "Bedroom"}
# Floor and roof
floor {}
roof {}
```

Run it, and save the project, an IFC file and a picture of the plan:

```sh
bimcraft-cli run --script house.txt --save house.bimc --save house.ifc --save plan.png
```

Open `house.bimc` in the desktop app to see it. This is what it makes:

![The tutorial house in plan](images/getting-started-plan.png)

![The tutorial house in 3D](images/getting-started-3d.png)

### In pictures

![The start page: New Project, Open, the Sample Project](images/start-page.png)

*The start page: New Project, Open, the Sample Project.*

![The same house on a sheet](images/sheet.png)

---

## For agents

The tutorial maps onto these commands, in order. Each link goes to the command's full reference.

| Step | Command | Page |
|---|---|---|
| New project | `new {name?, language?}` (MCP: `new_model`) | [[Projects and Files]] |
| Walls | `wall {points, closed?, type?, …}` | [[Walls]] |
| Door, windows | `door {at}`, `window {at, sill?}` | [[Doors and Windows]] |
| Rooms | `room {point, name?}` | [[Rooms]] |
| Floor | `floor {}` (from the walls on the level) | [[Floors]] |
| Roof | `roof {}` (on the level above, over the walls) | [[Roofs and Dormers]] |
| Section | `section {start, end, …}` | [[Sections and Elevations]] |
| Sheet | `sheet {…}`, `place {…}` | [[Sheets]] |
| Look | `render {view?, …}` | [[Inspecting the Model]] |
| Save, export | `save {path}` | [[Projects and Files]] |

Notes:

- The script above is checked with `bimcraft-cli run --script` against the current release. Each line prints its result as
  JSON (`{"ids": [...]}` for walls, `{"id": …, "host": …, "mark": …}` for a door).
- `door {"at": [x, y]}` finds the wall under the point; `at` must lie on a wall's line within its thickness.
- `floor {}` and `roof {}` with no outline take the outline of the walls on the level (a roof goes on the level above it).
- After building, `inspect` returns `warnings` (rooms not enclosed, overlaps); render the plan and 3D view to check.
