# Walls

Walls are the backbone of a BIM model. Doors and windows live in them, rooms find their edges from them, floors and roofs
take their outline from them. This page covers drawing walls and everything you can do with them afterwards. Glazed façades
of panels and mullions are walls too: see [[Curtain Walls]].

**On this page:** [Wall](#wall) · [Changing a wall](#changing-a-wall) · [Flip](#flip) · [Attach Top/Base](#attach-topbase) ·
[Wall types and layers](#wall-types-and-layers) · [For agents](#for-agents)

---

## Wall

<img src="images/icons/wall.png" width="32" height="32" alt="Wall icon">

### What it is

A wall is a vertical element drawn along a line on a level. It has:

- a **type**, which sets its thickness and the **layers** it is built of (for example brick, insulation, block, plaster);
- a **base**: the level it stands on, plus an optional offset;
- a **top**: up to the next level (the default), up to a chosen level, or a fixed height;
- a **location line**: the line of the wall you draw along (its centre, or one of its faces).

Walls drawn in a chain **join** at their corners: the corners are mitred cleanly at any angle, and they stay joined when
one of them moves.

![A plan of joined walls with their layers hatched](https://raw.githubusercontent.com/IPedrax/BIMCraft/main/docs/images/sample-plan.png)

### How to use it

1. Click **Wall** (Architecture tab, shortcut **WA**).
2. Pick the wall's **type** in the Type Selector at the top of Properties (for example *Exterior - 300mm*).
3. Check the **Options Bar**: the height, the location line, and whether **Chain** is on.
4. Click the wall's **start**.
5. Click its **end**. The wall is built. With Chain on, the next wall starts where this one ended.
6. Keep clicking corners. Click back on the very first point to **close** the loop.
7. Press **Enter** or **Esc** to finish.

Each click is its own undo step, so Ctrl+Z takes back the last wall only.

**Exact lengths:** after a click, move the mouse in the direction you want, type the length (for example `4500`) and
press **Enter**.

**Straight lines:** hold **Shift** to keep the wall horizontal or vertical. The ruler shows the length and angle as you go,
and the angle between this wall and the last.

**Curved walls:** in the **Draw** panel, pick **Start-End-Radius Arc**. Click the start, the end, then a point the arc
passes through.

**Draw clockwise.** A wall's **exterior** side is on the **left** as you go from start to end. Drawing a building's outside
walls clockwise (for example: up, right, down, left) puts every wall's exterior outward. If one ends up the wrong way
round, use [Flip](#flip).

The Wall tool in the Rev look: the Type Selector at the top of Properties, and the Options Bar (Height, Location Line, Chain) under the ribbon.

![The Wall tool](images/window-tool-wall.png)

### Options

**Options Bar, while drawing:**

| Option | What it does |
|---|---|
| **Height** | Up to a level (*Level 2*), or **Unconnected** with a height in mm. |
| **Location Line** | The line you are drawing: **Wall Centreline** (default), **Core Centreline**, **Finish Face: Exterior**, **Finish Face: Interior**, **Core Face: Exterior**, **Core Face: Interior**. Use a finish face to draw along the outside of a building from a survey, for example. |
| **Chain** | On: each wall starts where the last ended. Off: two clicks per wall. |

**Properties, for a placed wall:**

| Property | What it does |
|---|---|
| **Location Line** | Which line of the wall is its reference. Changing it **doesn't move the wall**: it stays where it is and only its reference line changes. |
| **Base Constraint** | The level it stands on. |
| **Base Offset** | How far above (or below, negative) that level its base is. |
| **Top Constraint** | **Up to level: …** or **Unconnected**. |
| **Top Offset** | With a top level: how far above (negative: below) that level the top is. |
| **Unconnected Height** | With no top level: the wall's height. |
| **Room Bounding** | On (default): rooms stop at this wall. Off: rooms run past it, for a low wall or a balustrade. |
| **Top is Attached / Base is Attached** | Whether it follows a roof or floor (see [Attach Top/Base](#attach-topbase)). |
| **Length** | Read-only: the wall's length along its location line. (**Radius** too, for a curved wall.) |

### Good to know

- **Joins.** Walls meeting end to end join with a mitre. A wall ending against the side of another stops at its face. Three
  or more walls can meet at one point. Very sharp corners are squared off.
- **Moving one wall moves its corners.** Walls joined to it stretch to stay joined, so rooms and floors follow.
- **Doors and windows** in a wall go with it when it moves, and are deleted with it.
- **Grips.** Select one wall and a grip appears at each end. Drag one to move that end (the snaps work); hold **Ctrl** to keep
  the wall's length so it turns about its other end. Next to each end is the wall's **angle**: click it and type a new one.
- **Temporary dimension.** A selected wall shows its length. Click the number and type a new length: if one end is joined
  and the other free, the free end moves; otherwise both move evenly.
- **In 3D**, a selected wall has handles: drag its ends, or the arrows on its top and base to change its height.
- **Split** a wall in two with Split (SL); trim or extend two walls to a corner with Trim/Extend to Corner (TR). See
  [[Modify Tools]].
- **Disallow join:** to keep a wall's ends square and stop it joining its neighbours, set its join off (see For agents).

![Wall grips and angle](https://raw.githubusercontent.com/IPedrax/BIMCraft/main/docs/images/wall-grips.png)

### If something goes wrong

| Message or problem | What to do |
|---|---|
| *The wall's top does not come out above its base* | The top level is below the base, or the offsets cross. Raise the top offset, pick a higher top level, or use an unconnected height. The message says by how much. |
| Brick is inside and plaster outside | The wall was drawn anticlockwise. Select it and **Flip** (or press **Space**). |
| A door is refused after you shorten a wall | The door no longer fits. Move or delete the door first, or keep the wall longer. |
| Two walls overlap instead of joining | Make sure the end you clicked snapped to the other wall's end (a square marker). Use Trim/Extend to Corner to join them. |

---

## Changing a wall

Select a wall (click it), then:

- **Change its type:** pick another in the Type Selector.
- **Change its height or base:** edit Base Constraint, Base Offset, Top Constraint, Top Offset or Unconnected Height in Properties.
- **Change many at once:** select them all (Ctrl+click, a box, or select one and **SA** for all of its type) and edit
  Properties once.
- **Move, copy, rotate, mirror:** see [[Modify Tools]].
- **Delete:** press **Delete**. Its doors and windows, and their tags, go with it.

## Flip

<img src="images/icons/flip.png" width="32" height="32" alt="Flip icon">

### What it is

Flip turns a wall round about its location line, so its exterior side goes to the other side. The wall's doors and
windows stay where they are.

### How to use it

Select one or more walls, then click **Flip** on the contextual tab, or press **Space**.

## Attach Top/Base

<img src="images/icons/attach.png" width="32" height="32" alt="Attach Top/Base icon">

### What it is

Attach makes a wall's **top** follow the underside of a roof or a floor above it, or its **base** stand on a floor below it.
Use it under a sloping roof, so the walls rise into the gables instead of stopping flat.

### How to use it

1. Select the walls.
2. Click **Attach Top/Base** on the contextual tab. The Options Bar says whether you're attaching the **top** or the **base**.
3. Click the roof or floor (in a plan or in 3D).

The walls now follow it, everywhere it is over them. If the roof changes slope or moves, they follow.

**To undo it:** select the walls and click **Detach Top/Base**.

### Good to know

- A wall under several roof slopes follows each slope over its own part.
- A door or window can rise past the wall's top; the wall is notched round it.
- Deleting the roof lets the walls go back to their own top.

## Wall types and layers

A wall's **type** is shared by every wall of that type. Click **Edit Type** in Properties to open **Type Properties**:

- **Duplicate** first to make a new type (for example *Exterior - 250mm Render*), so the other walls stay as they were.
- **Edit the layers**, from the **exterior** in. Each layer has a **function** (Structure, Substrate, Thermal/Air,
  Membrane, Finish), a **material** and a **thickness**. The wall's thickness is the sum.
- **Insert Layer**, move layers **Out** and **In**, or **Delete** one.

Plans and sections hatch each layer with its material's cut pattern where it is wide enough. See [[Types and Materials]].

A new project comes with three wall types: **Generic - 200mm**, **Interior - 100mm**, and **Exterior - 300mm** (brick 100,
insulation 50, concrete block 140, plaster 10). Names follow the project's language.

### In pictures

**The Architecture tools: the Tools palette (BIMCraft look) and the ribbon (Rev look)**

| Tools palette | Ribbon |
|---|---|
| ![The Architecture tools: the Tools palette (BIMCraft look) and the ribbon (Rev look)](images/palette-architecture.png) | ![The Architecture tools: the Tools palette (BIMCraft look) and the ribbon (Rev look)](images/ribbon-architecture.png) |

![The Wall tool in hand: the Options Bar sets its height, location line and chain](images/tool-wall.png)

*The Wall tool in hand: the Options Bar sets its height, location line and chain.*

![A wall selected in the BIMCraft look: the Inspector draws its layers](images/selected-wall.png)

*A wall selected in the BIMCraft look: the Inspector draws its layers.*

![The same in the Rev look](images/selected-wall-rev.png)

*The same in the Rev look.*

![Edit Type on a wall: its layers, materials and thicknesses](images/edit-type-wall.png)

*Edit Type on a wall: its layers, materials and thicknesses.*

![Three walls on different location lines, and a curved wall](images/walls-location.png)

![The same walls in 3D](images/walls-3d.png)

---

## For agents

### `wall` — Wall (WA, Architecture > Wall)

Makes **one wall per segment** of a polyline. Consecutive walls are joined.

| Param | Type | Default | Meaning |
|---|---|---|---|
| `points` | `[[x,y], …]` (mm) | required | The location line's points. Two or more. |
| `closed` | bool | `false` | Adds a segment from the last point back to the first and joins it. |
| `type` | string | `Generic - 200mm` (the project's generic type) | Wall type **name** (see `inspect` → `types.wall`). |
| `level` | name or id | the lowest level | Base level. |
| `base_offset` | number (mm) | `0` | Base above (negative: below) the level. |
| `top_level` | name or id | the next level up | The level the top goes to. |
| `top_offset` | number (mm) | `0` | Top above (negative: below) `top_level`. |
| `height` | number (mm) | — | Unconnected height (no top level). Use instead of `top_level`. |
| `arc` | number (degrees) | `0` | Each segment turns this much from start to end, counter-clockwise positive; `180` is a half circle bulging to the right of start→end. |
| `location` | `centre` \| `core-centre` \| `exterior-finish` \| `interior-finish` \| `exterior-core` \| `interior-core` | `centre` | Which line of the wall `points` lie on. |
| `attach_top` | id | — | A roof or floor the top follows from below. |
| `attach_base` | id | — | A floor the base stands on. |
| `room_bounding` | bool | `true` | `false` lets rooms run past it. |

**Orientation:** the exterior is to the **left** of start→end. Clockwise loops face out.

**Without a top:** with no `top_level` and no `height`, the wall goes up to the next level; on the top level, where there is
none, it gets an unconnected height of 3000 mm.

```text
level {"elevation": 6000, "name": "Roof"}
# A closed 8 × 6 m box of 300 mm exterior walls, facing out
@box = wall {"points": [[0,0],[0,6000],[8000,6000],[8000,0]], "closed": true, "type": "Exterior - 300mm"}
# An interior partition
@inner = wall {"points": [[4000,0],[4000,6000]], "type": "Interior - 100mm"}
# A 1100 mm balustrade wall that rooms ignore
@low = wall {"points": [[0,7000],[8000,7000]], "type": "Interior - 100mm", "height": 1100, "room_bounding": false}
# A half-circle bay, drawn along its outside finish face
@bay = wall {"points": [[12000,1000],[12000,5000]], "arc": 180, "type": "Exterior - 300mm", "location": "exterior-finish"}
# A wall on Level 2 up to the Roof level, 300 mm below it
wall {"points": [[0,0],[0,6000]], "level": "Level 2", "top_level": "Roof", "top_offset": -300}
```

**Returns** `{"ids": [<one id per segment>]}`, in drawing order (the closing segment last).

**Checks** (`Model::check`, after the command; the model is rolled back on failure):

- The top must come out above the base (the message says how tall it came out and by how much to raise it).
- Segments must have length; coordinates must be finite and within range.
- Every door and window in a changed wall must still fit.

### Changing walls: `modify`

`modify {"id": <wall>, …fields}` or `modify {"ids": [...], …}` changes any field `elements` shows. Useful wall fields:

```text
modify {"id": "@box.ids.0", "type": "Generic - 200mm"}
modify {"ids": ["@box.ids.1", "@box.ids.2"], "height": 2700}
modify {"id": "@box.ids.0", "top_level": "Roof", "top_offset": -200}
modify {"id": "@box.ids.0", "base_offset": -150}
modify {"id": "@box.ids.3", "location": "exterior-finish"}
modify {"id": "@low.ids.0", "room_bounding": true}
modify {"id": "@inner.ids.0", "join": false}
```

(These continue the script above: `"@box.ids.0"` is the first wall `@box` made. Outside a script, use the ids the
command returned.) `modify` returns the element as `elements` shows it; with `ids`, `{"modified": [ids]}`.

- Changing `location` keeps the wall where it is (its points are recomputed onto the new line).
- `join: false` is Revit's *Disallow Join*: its ends stay square, and it neither stretches with neighbours nor pulls them.
- Levels in `level` and `top_level` may be names or ids.

### `flip`

| Param | Type | Meaning |
|---|---|---|
| `ids` | `[id, …]` | Walls to turn round about their location lines. |

```text
flip {"ids": ["@box.ids.0", "@box.ids.1"]}
```

Returns `{"flipped": [ids]}`. Their exterior sides change sides; doors and windows stay where they are.

### `wall_length`

| Param | Type | Meaning |
|---|---|---|
| `id` | id | One wall. |
| `value` | number (mm) | The new length. |

Both ends free or both joined: both move evenly. One joined: the free end moves. A curved wall keeps its turn. Returns
`{moved, by, length}`.

```text
wall_length {"id": "@low.ids.0", "value": 3500}
```

### Related

- `move`, `copy`, `rotate`, `mirror`, `split`, `corner`, `align`, `delete`, `match_properties`: [[Modify Tools]].
- `type` (edit a wall type's layers), `rename_type`, `delete_type`: [[Types and Materials]].
- `wall_by_face` (walls on a mass's edges): [[Massing]].
- `elements {"category": "wall"}` (MCP `query_elements`) returns each wall's derived `length` and `height`.
- `render` a plan or the 3D view to check joins and orientation: [[Inspecting the Model]].
- Curtain walls (a wall type with a `curtain` pattern): [[Curtain Walls]].
