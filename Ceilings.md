# Ceilings

A ceiling is a thin horizontal element hung inside a room, at a height above its level. Ceilings show in the **ceiling plan**
(the reflected ceiling plan) of each level, in sections and in 3D.

**On this page:** [Ceiling](#ceiling) · [Changing a ceiling](#changing-a-ceiling) · [For agents](#for-agents)

---

## Ceiling

<img src="images/icons/ceiling.png" width="32" height="32" alt="Ceiling icon">

### What it is

A ceiling has:

- an **outline**: the room it fills, or one you draw;
- a **height**: its **underside** is so many millimetres above the level (2600 mm by default), and its thickness goes **up**
  from there;
- a **type**: a plain ceiling (*Generic - 20mm*) or a **tiled** one (*Tile 600 x 600*), whose grid the ceiling plan draws.

### How to use it: in a room (one click)

1. Open a floor plan or a ceiling plan of the level.
2. Click **Ceiling** (Architecture tab).
3. Pick the ceiling type in the Type Selector.
4. In the Options Bar, check **Height Offset** (2600 mm unless you change it).
5. Click inside a room. The outline shows before you click.

The ceiling fills the room out to the **faces** of its walls, and leaves a hole round any walls standing free inside it
(a core, a courtyard's walls). Click inside more rooms for more ceilings; **Esc** to stop.

### How to use it: by drawing it

For a ceiling over part of a room, or one that isn't bounded by walls, choose **Sketch Ceiling** and draw its outline in
sketch mode (see [[Sketch Mode]]). Closed loops inside the outline are holes. Click **Finish Edit Mode**.

### Good to know

- **Ceiling plans.** The Project Browser lists a **Ceiling Plan** for each level. It looks *up* at the ceilings, as if
  reflected in a mirror on the floor, and draws tile grids, stopping them at openings.
- **Rooms can have their own ceiling.** A room type can name a ceiling type and height, so rooms come with their ceiling:
  see [[Rooms]].
- **Shafts** cut through ceilings: see [[Shafts]].
- A ceiling's outline is taken when it is made. If walls move, redraw it with **Edit Boundary**.
- **In 3D**, ceilings are drawn like any other element; hide the category in Visibility/Graphics to see above them.

## Changing a ceiling

Select it (in a ceiling plan, a section or 3D), then in **Properties**:

| Property | What it does |
|---|---|
| **Level** | The level it belongs to. |
| **Height Offset From Level** | The height of its underside above the level. |
| **Area** | Read-only. |
| **Thickness** | Read-only: its type's thickness. |

**Edit Type** sets the type's **Thickness** and **Tile Size** (0 for a plain ceiling), and its layers from the top down.

### If something goes wrong

| Message or problem | What to do |
|---|---|
| *ceiling: `…` is not a height* | The Options Bar's Height Offset isn't a length. Type a number such as `2700`, or with a unit such as `2.7 m`. |
| Nothing happens when you click | The point isn't inside a room bounded by walls. Click inside walls that close a room, or use **Sketch Ceiling**. |
| An outline *crosses itself* | Redraw it with **Edit Boundary**. Outlines must be simple loops. |

### In pictures

![A reflected ceiling plan: tiles on the left, a plain ceiling on the right](images/rcp.png)

---

## For agents

### `ceiling` — Ceiling (Architecture > Ceiling)

| Param | Type | Default | Meaning |
|---|---|---|---|
| `point` | `[x,y]` | — | A point inside a room: the ceiling fills it out to the walls' faces, open round free-standing walls inside it. |
| `boundary` | `[[x,y], …]` | — | Or an explicit outline. |
| `openings` | `[[[x,y], …], …]` | `[]` | Holes inside `boundary`, apart from each other. |
| `sketch` | lines | — | Or sketch lines, as for `floor` ([[Sketch Mode]]). |
| `level` | name or id | the lowest level | |
| `type` | string | `Generic - 20mm` | Or `Tile 600 x 600`, in an English project. |
| `offset` | number (mm) | `2600` | Height of the **underside** above the level. |

One of `point`, `boundary` or `sketch` is required.

```text
wall {"points": [[0,0],[0,6000],[8000,6000],[8000,0]], "closed": true, "type": "Exterior - 300mm"}
wall {"points": [[4000,0],[4000,6000]], "type": "Interior - 100mm"}
@c = ceiling {"point": [2000, 3000]}
ceiling {"point": [6000, 3000], "type": "Tile 600 x 600", "offset": 2700}
ceiling {"boundary": [[0,0],[4000,0],[4000,3000],[0,3000]], "offset": 2400}
```

**Returns** `{"id": <ceiling>, "area_m2": …}`.

**Checks:** outlines and openings must be simple (as for `floor`). `point` must be inside a room bounded by walls on that level.

### Changing a ceiling

```text
modify {"id": "@c", "offset": 2800}
modify {"id": "@c", "type": "Tile 600 x 600"}
edit_boundary {"id": "@c"}
```

`edit_boundary` works as for floors: without `sketch` it returns the outline and holes as editable lines.

### Related

- `render {"view": "Level 1", "ceiling": true}` renders the reflected ceiling plan ([[Inspecting the Model]]).
- Room types with a ceiling (`room_finish`): [[Rooms]]. `shaft`: [[Shafts]].
