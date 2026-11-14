# Project Browser and Navigator

The **Project Browser** is the project's table of contents: every view, schedule, sheet, family and link, in a tree. In the
BIMCraft look it sits on the right as the **Navigator**, with a **minimap** of the view at its top. Beside it, **Properties**
(the **Inspector** in the BIMCraft look) shows and edits what's selected, with pictures of the type's layers and of how a door
opens.

**On this page:** [The tree](#the-tree) · [Searching](#searching) · [The right-click menu](#the-right-click-menu) ·
[Picking several](#picking-several-views) · [The minimap](#the-minimap) · [The Inspector's pictures](#the-inspectors-pictures) ·
[Moving palettes](#moving-palettes) · [For agents](#for-agents)

---

![The BIMCraft look: the Tools palette on the left, the Inspector over the Navigator on the right](images/window-sample.png)

## The tree

| Group | What's in it |
|---|---|
| **Views** | Floor Plans, Ceiling Plans, 3D Views, Elevations (Building Elevation), Sections (Building Section). |
| **Schedules/Quantities** | Every schedule, and **Panel Schedules** for electrical panels. |
| **Sheets** | Every sheet, by number and name, with the views placed on it under it. |
| **Families** | Every family by category, with its types. |
| **Linked Models** | The projects linked in ([[Linked Models]]). |

**Double-click** (or click) a view to open it. The tabs along the top show **All**, **Views**, **Schedules**, **Sheets**,
**Families** (**Legends** are coming in a later version).

## Searching

Type in **Search…** at the top. Every word must match, in any order: `ceiling 2` finds *Level 2 (Ceiling Plan)*. `*` stands for
any letters and `?` for one. **Clear the Search** (the × in the box) shows everything again.

## The right-click menu

On a **view**:

- **Duplicate**, **Duplicate with Detailing** (with its dimensions, tags and text), **Duplicate as Dependent**;
- **Rename**, **Delete**;
- **Create Print Set…** and **Publisher…** ([[Publisher and Print Sets]]).

On a **group**: **Expand All**, **Collapse All**, and a print set of all its views.

On a **family** or **type**: place it, edit it, or delete a type nobody uses. On a **link**: **Reload**, **Reload All**.

## Picking several views

**Ctrl+click** picks views one at a time, **Shift+click** a run of them. Properties then shows:

- for views of one kind: the parameters they share, blank where they differ. A change goes to all of them;
- for several kinds: *Multiple Categories* and how many of each.

Right-click: **Create Print Set of N…**.

## The minimap

At the top of the Navigator (and of Rev's Project Browser), under the **Minimap** header. It starts folded: click the header
to open it.

For the plan, ceiling plan, section or elevation in front of you it draws the **whole view small**, with the part on screen
outlined.

- **Click** it to centre the view there.
- **Drag** the outline to pan; the zoom stays.

The 3D view, sheets and schedules have no minimap.

## The Inspector's pictures

Properties shows more than rows of numbers. Under the type selector:

- **Layers**: a wall's, floor's, roof's or ceiling's type drawn layer by layer to its thickness, in its materials' colours.
  For a wall, its **location line** is dashed and named under it: **click the picture** to set the location line there
  (exterior face, core centre, interior finish…).
- **Doors**: four little plans of the door, **As placed**, **Flipped hand**, **Flipped facing**, **Flipped both**: click one
  to flip it that way.
- **Floors**: a section of a sloped floor at its true angle, with **Flat, 1%, 2%, 5%** buttons.
- **Rooms**: the room type's colour.

![A wall selected in the BIMCraft look: its layers drawn in the Inspector](images/selected-wall.png)

![A door selected: pick which way it opens](images/selected-door.png)

**What it's tied to.** An element that is hosted, joined, constrained or in a group lists those ties, each a link that selects
the other element.

## Moving palettes

Drag a palette by its title. Strips show where it will dock: **left**, **right** or **bottom**, onto another palette **as a
tab**, or anywhere else to **float**. If you close one, **View > User Interface** brings it back (**Properties** also with
**Ctrl+1**). **File > Settings > User Interface > Reset Palette Layout** puts everything back.

A **view** can float too: drag its tab out of the window, or right-click the tab: **Float**. See [[Customizing the Desktop]].

---

## For agents

The browser is the desktop's; agents read the same lists through commands:

| To get | Command |
|---|---|
| The model's summary: levels, views, counts | `inspect {}` ([[Inspecting the Model]]) |
| Sheets | `elements {"category": "sheet"}` ([[Sheets]]) |
| A view's picture | `render {view, …}` ([[Inspecting the Model]]) |
| A schedule's table | `schedule {name}` ([[Schedules]]) |
| Duplicate a plan view | `duplicate_view {view, mode?: duplicate\|detailing\|dependent, name?}` ([[View Settings]]) |
| Print sets | `print_set {}` ([[Publisher and Print Sets]]) |

Element properties as the Inspector shows them: `elements {"ids": [...]}`; changes through `modify` (one undo step each).
