# Doors and Windows

Doors and windows are **hosted** by walls: they sit inside a wall, cut their own hole in it, and move with it. You place them
by clicking a wall.

**On this page:** [Door](#door) · [Window](#window) · [Changing doors and windows](#changing-doors-and-windows) ·
[Types and families](#types-and-families) · [For agents](#for-agents)

---

## Door

<img src="images/icons/door.png" width="32" height="32" alt="Door icon">

### What it is

A door is an opening in a wall with a door drawn in it. In plan it shows its **swing** (the arc it opens through); in 3D and
sections its frame and leaf. Every door has a **mark** (1, 2, 3…, or P1, P2… once you start a series of your own) that numbers itself and shows in tags
and schedules.

### How to use it

1. Click **Door** (Architecture tab, shortcut **DR**).
2. Pick the door's type in the **Type Selector** (for example *Single 900 x 2100*, or a family such as *Double Door:
   1500 x 2100*).
3. Move the cursor over a wall. The door is sketched where it would go, with its distance to each end of the wall.
4. Choose how it opens before you click:
   - **Which side it swings into** follows the cursor: move the cursor to the side of the wall the door should open into.
   - **Which side the hinge is on:** press **Space** to flip it.
5. Click to place it.
6. Keep clicking to place more, or press **Esc**.

When the cursor comes close to the **middle** of a stretch of wall (between two walls that meet it), the door snaps to the
middle.

### Good to know

- **It moves with its wall.** Move, rotate or mirror the wall, and the door goes with it. A mirrored door opens the other way.
- **Deleting the wall deletes its doors**, and their tags.
- **It must fit.** A door must fit within its wall's length, stand at or above the wall's base, and not overlap another
  opening in the same wall. Otherwise it's refused.
- **It may be taller than the wall.** A door can rise past a low wall's top; the wall is notched up round it, as Revit does.
- **Marks** continue the series they are in: after *P1, P2* comes *P3*; after *J-09* comes *J-10*. Change one in
  Properties (**Mark**) and the next follows on from it. IFC keeps them as the doors' tags.
- **Tags** show the mark in plan: see [[Tags and Spot Elevations]]. A door schedule lists them all: see [[Schedules]].

### If something goes wrong

| Message or problem | What to do |
|---|---|
| *no wall at [x, y] on Level 1* | The click was not on a wall of the plan's level. Click on the wall itself. |
| The door doesn't fit | The wall is shorter than the door, or the door would overlap another opening. Pick a narrower type, or move it. |
| It opens the wrong way | Select it and use the **Opens** pictures in Properties, or press **Space** (see below). |

## Window

<img src="images/icons/window.png" width="32" height="32" alt="Window icon">

### What it is

A window is an opening in a wall at a **sill height** above the floor, with a frame and glass. In plan it shows its glass
line; in sections and elevations, its frame.

### How to use it

1. Click **Window** (Architecture tab, shortcut **WN**).
2. Pick its type in the Type Selector (for example *Fixed 1200 x 1500*, or *Casement Window: 1200 x 1500*).
3. Click a wall. Keep clicking for more; **Esc** to stop.

### Good to know

- **Sill height** comes from the type (for a window family, its *Sill Height*). Change it per window in Properties.
- The sill must be **below the wall's top**. The window's head may go past the top; the wall is notched up round it.
- Everything else (moving with its wall, fitting, marks, tags) is as for doors.

A selected door: the **Opens** pictures and its values in Properties, and its temporary dimensions on the plan.

![A selected door](images/window-door-selected.png)

## Changing doors and windows

Select a door or window, then in **Properties**:

| Property | What it does |
|---|---|
| **Type Selector** | Pick another type or family type. |
| **Level** | The level it belongs to. |
| **Mark** | Its label (1, 2…, or your own such as P1). |
| **Host Wall** | The wall it's in (click to select the wall). |
| **Offset** | How far its middle is from the start of the wall. |
| **Sill Height** (windows) | Height of the bottom of the window above the wall's base. |
| **Flip Facing** | Which side of the wall it faces (and a door swings into). |
| **Flip Hand** (doors) | Which side the hinge is on. |
| **Opens** | Four little plans of the door in its wall: as placed, hand flipped, facing flipped, both. Click the one you want. With one door selected, **Space** steps through them. |

**Slide it along its wall:** drag it, or click one of its **temporary dimensions** (to the faces of the walls on either side)
and type the distance you want.

**Move it to another wall:** delete it and place a new one, or use Copy and then delete the original.

## Types and families

There are two kinds of door and window types:

| Kind | What it is | Examples in a new project |
|---|---|---|
| **The project's own types** | A simple opening: a width, a height and a sill. | *Single 800 x 2100*, *Single 900 x 2100*; *Fixed 600 x 900*, *Fixed 1200 x 1500* |
| **Families** | A parametric door or window with a real frame, leaf and handle (or sashes and panes), drawn in the opening and in plan. Each says how it opens (swing, double swing, sliding, folding, fixed). | *Single Door*, *Double Door*, *Sliding Door*; *Fixed Window*, *Casement Window*, *Sliding Window* |

Families show in the Type Selector as **Family: Type**. Edit a family in the **Family Editor**, or load more from `.bimf`
files: see [[Components and Families]]. Names follow the project's language.

### In pictures

![The Door tool in hand](images/tool-door.png)

*The Door tool in hand.*

![The Window tool in hand](images/tool-window.png)

*The Window tool in hand.*

![A window selected](images/selected-window.png)

*A window selected.*

![A door type: width and height](images/edit-type-door.png)

*A door type: width and height.*

![A window type](images/edit-type-window.png)

*A window type.*

![Doors and windows in plan, with their swings and tags](images/plan-fine.png)

---

## For agents

### `door` — Door (DR, Architecture > Door)

| Param | Type | Default | Meaning |
|---|---|---|---|
| `at` | `[x,y]` (mm) | — | A point on a wall: the door goes in the wall under it, centred there. Use `at` **or** `wall`. |
| `wall` | id | — | The host wall, with `offset`. |
| `offset` | number (mm) | — | Distance from the wall's **start** to the door's middle (with `wall`; with `at` it overrides where along the wall). |
| `type` | string | `Single 900 x 2100`, or with `family` the family's first type | A project door type name, or with `family` the family's type name. |
| `family` | string | — | A door family's name (`Single Door`, `Double Door`, `Sliding Door`…). |
| `level` | name or id | see below | Without it: the lowest level at or above elevation 0 whose plan cuts a wall at `at`, else the highest below 0. A level other than the wall's places the door at that level's elevation; otherwise at the wall's base. |
| `mark` | string | next in the series | Its label. |
| `flip_facing` | bool | `false` | Faces (and swings to) the other side of the wall. |
| `flip_hand` | bool | `false` | Hinge on the other side. |

```text
@box = wall {"points": [[0,0],[0,6000],[8000,6000],[8000,0]], "closed": true, "type": "Exterior - 300mm"}
@d1 = door {"at": [2000, 0]}
door {"wall": "@box.ids.0", "offset": 1500, "type": "Single 800 x 2100", "flip_hand": true}
door {"at": [5000, 6000], "family": "Double Door", "type": "1500 x 2100", "mark": "D-Main"}
```

**Returns** `{"id": <door>, "host": <wall>, "mark": "<mark>", "offset": <mm from the wall's start>}`.

### `window` — Window (WN, Architecture > Window)

Same params as `door` except `flip_hand`, plus:

| Param | Type | Default | Meaning |
|---|---|---|---|
| `sill` | number (mm) | the type's sill (a family's `Sill Height`) | Height of the sill above the wall's base. Must be under the wall's top. |

The default window type is `Fixed 1200 x 1500` (sill 900).

```text
@w1 = window {"at": [8000, 3000]}
window {"at": [0, 4500], "sill": 900, "type": "Fixed 1200 x 1500"}
window {"wall": "@box.ids.1", "offset": 2000, "family": "Casement Window", "type": "1200 x 1500"}
```

**Returns** the same shape as `door`.

### Checks (`Model::check`)

- The opening's width fits within the wall's length; openings in one wall don't overlap.
- The sill is at or above the wall's base and under its top along the whole width (a roof the wall is attached to can raise
  the top). The head may pass the top: the wall is notched.
- `at` must be on a wall of the chosen level, else `door: no wall at [x, y] on <level>`.

### Changing them

```text
modify {"id": "@d1", "offset": 2500}
modify {"id": "@d1", "flip_facing": true, "flip_hand": true}
modify {"id": "@w1", "sill": 1100}
modify {"id": "@w1", "type": "Fixed 600 x 900"}
modify {"id": "@d1", "mark": "D7"}
```

(These continue the scripts above. Outside a script, use the ids `door` and `window` returned.)

### Notes

- Find wall ids with `elements {"category": "wall"}` (MCP `query_elements`), which also gives each door's `host` and `offset`.
- A door or window is deleted with its wall; `delete` on the door alone leaves the wall closed again.
- In IFC, they are written as `IfcDoor`/`IfcWindow` in an `IfcOpeningElement`, with their operation type and their mark
  as `Tag`.
- Related: `tag` ([[Tags and Spot Elevations]]), `schedule` with `category: "door"` ([[Schedules]]), `family` and
  `component` ([[Components and Families]]).
