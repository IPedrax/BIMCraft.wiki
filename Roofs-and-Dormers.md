# Roofs and Dormers

BIMCraft makes a roof from the building's outline with one click, and works out the hips, valleys and ridges itself. You can
also draw a roof by extrusion (a gable or a shed), stand an edge upright as a gable end, and add dormers.

**On this page:** [Roof by footprint](#roof-by-footprint) · [Gable ends](#gable-ends) · [Roof by extrusion](#roof-by-extrusion) ·
[Dormer](#dormer) · [Changing a roof](#changing-a-roof) · [For agents](#for-agents)

---

## Roof by footprint

### What it is

A roof by footprint takes its **outline** (the footprint) and slopes every edge up from the **eaves**. Where two slopes meet,
BIMCraft makes a **hip** (outside corner) or a **valley** (inside corner). A rectangle gets a hipped roof; an L-shaped building
gets a hipped roof with a valley; a building round a **courtyard** gets a roof that stays open over the courtyard.

### How to use it

1. Open the floor plan of the level **below** the roof (the one whose walls the roof sits on).
2. Click **Roof** (Architecture tab).
3. In the **Options Bar**, set:
   - **Slope**, in degrees (30 by default). **0** gives a flat roof.
   - **Overhang**, how far the eaves go past the wall faces (500 mm by default).
   - **Gable** (for a rectangle), to stand its two short ends upright.
4. Move the cursor inside the walls. The **hips and valleys** show before you click.
5. Click. The roof is made on the level **above**, over the outline of the walls, past their faces by the overhang.

![A hipped roof over the tutorial house](images/getting-started-3d.png)

### Good to know

- **Walls under the roof** can be **attached** to it so their tops follow the slopes (see [[Walls]]).
- **Courtyards.** A ring of walls standing free inside the outer ones, with no room in it, is a courtyard: the roof is open
  over it. A ring that has a room in it is a room, and is roofed.
- **Different slopes.** Each edge can have its own slope in Properties (*Slopes*). The eaves stay level, and slopes meet along
  the hips.
- **A flat roof** (slope 0) can be **shaped** with falls to a drain: see [[Shape Editing]].
- **Layers.** A roof type is built of layers from the top down, like a floor. One can be marked *variable*.

## Gable ends

A **gable end** is an edge stood upright, so the roof ends in a triangular wall instead of sloping down.

1. Select the roof.
2. Click **Gable Edge** on the contextual tab.
3. Click an edge of its footprint (a courtyard's edge too). It stands upright.
4. Click the same edge again to slope it back.

## Roof by extrusion

<img src="images/icons/extrusion-roof.png" width="32" height="32" alt="Roof by extrusion icon">

For a roof of a **given profile**: a gable, a shed, or any shape you set.

1. Click **Roof by Extrusion**.
2. Click the line's **start** and **end**: where the ridge or the profile runs.
3. Click **how far across** the roof is swept.
4. Its profile rises from the line at the Options Bar's slope to a ridge over its middle, or, with **Shed**, along its whole
   length.

## Dormer

<img src="images/icons/dormer.png" width="32" height="32" alt="Dormer icon">

A dormer is a small gabled roof with a front wall and a window that stands on a larger roof.

1. Click **Dormer** (Architecture tab, **Opening** panel).
2. Click the roof's **slope** where the dormer's front wall goes.
3. In the Options Bar set its **width** (1600 mm), its **height** at the front (1200 mm), its **roof's slope** (30°), and
   whether its front has a **window**.

Its walls stand on the roof, its own gable roof runs back into the main roof, and the main roof opens under it.

If the dormer would run back **over the ridge** of the main roof, BIMCraft refuses and says: *it runs back over the roof's
ridge; set it lower down the slope, or make it lower or narrower.* Place it nearer the eaves, make it lower, or make its
slope shallower.

## Changing a roof

Select the roof, then in Properties:

| Property | What it does |
|---|---|
| **Slope** | Every edge's slope in degrees. |
| **Overhang** | How far the eaves go past the walls. |
| **Level**, **Base Offset** | Where the roof's base is. |
| **Edge slopes**, **Gables** | An edge's own slope, or standing upright. |

**Edit Boundary** redraws the footprint in sketch mode (see [[Sketch Mode]]); gable edges stay gables where the new footprint
has the same edge. **Edit Type** sets the thickness and layers.

### If something goes wrong

| Message or problem | What to do |
|---|---|
| *no walls enclose an area* | Close the walls first, or draw the footprint with **Boundary Line**. |
| A slope outside 0 to 75° | Roof slopes must be between 0° and 75°. |
| A dormer *runs back over the ridge* | Move it down the slope, or make it lower or narrower. |

### In pictures

![The Roof tool: slope and overhang in the Options Bar](images/tool-roof.png)

*The Roof tool: slope and overhang in the Options Bar.*

![A roof selected](images/selected-roof.png)

*A roof selected.*

![A roof type](images/edit-type-roof.png)

*A roof type.*

![A gable roof](images/gable-3d.png)

![A hipped roof over an L-shaped building: a valley forms where the slopes meet](images/roof-l-shape-3d.png)

![A dormer on a steep hipped roof](images/dormer-3d.png)

---

## For agents

### `roof` — Roof (Architecture > Roof)

| Param | Type | Default | Meaning |
|---|---|---|---|
| `level` | name or id | the one above the lowest | The roof's level; its base is `offset` over it. |
| `boundary` | `[[x,y], …]` | the outline of the walls below | The footprint. Over walls: `overhang` (500) past their faces. Over `boundary`/`sketch`: eaves `overhang` (0) beyond the drawn line. |
| `courtyards` | `[[[x,y], …], …]` | free loops of walls | Holes in the roof, with eaves of their own. |
| `sketch` | lines | — | Footprint as sketch lines ([[Sketch Mode]]); a line may carry `slope`. |
| `slope` | degrees | `30` | `0` is flat. Up to 75. |
| `slopes` | `[degrees, …]` | `[]` | One slope per edge (0 = take `slope`). Edge `i` runs from point `i` to the next; courtyard edges follow. |
| `overhang` | mm | `500` over walls, `0` over a boundary | |
| `gables` | `[edge, …]` | `[]` | Edges left upright. |
| `gable` | bool | `false` | Leaves a rectangle's short ends upright. |
| `offset` | mm | `0` | Base over the level. |
| `extrusion` | `{line, profile, from?, to}` | — | A roof by extrusion: `profile` is `[[along, up], …]` in the upright plane through `line`; swept square to it from `from` (0) to `to` mm to its left. |
| `openings` | `[[[x,y], …], …]` | `[]` | Holes through it in plan. |
| `join` | id | — | A roof it runs into: it ends where it meets that one's top. |
| `type` | string | `Generic - 300mm` | |

```text
wall {"points": [[0,0],[0,6000],[8000,6000],[8000,0]], "closed": true, "type": "Exterior - 300mm"}
@r = roof {}
roof {"boundary": [[20000,0],[28000,0],[28000,6000],[20000,6000]], "slope": 20, "overhang": 400, "gable": true}
roof {"boundary": [[40000,0],[48000,0],[48000,6000],[40000,6000]], "slope": 0}
roof {"extrusion": {"line": [[60000,0],[68000,0]], "profile": [[0,0],[4000,2000],[8000,0]], "to": 6000}}
modify {"id": "@r", "slope": 35}
modify {"id": "@r", "gables": [0, 2]}
```

**Returns** `{"id": <roof>, …}`. **Checks:** every slope 0 to 75°, `slopes` the right length (the message says how many edges
there are), outlines simple. Flat roofs (slope 0, no extrusion, no join) accept a shape ([[Shape Editing]]).

### `dormer` — Dormer (Architecture > Dormer)

| Param | Type | Default | Meaning |
|---|---|---|---|
| `host` | id | required | The roof. |
| `at` | `[x,y]` | required | Where its front wall goes, across the slope. |
| `width` | mm | `1600` | |
| `height` | mm | `1200` | At the front, over the roof. |
| `slope` | degrees | `30` | Its own roof. |
| `window` | string | — | A window type for its front. |
| `type` | string | the generic wall type | Its walls. |

```text
@steep = roof {"slope": 40}
dormer {"host": "@steep", "at": [4000, 500], "height": 800, "slope": 15}
dormer {"host": "@steep", "at": [4000, 500], "width": 1200, "height": 900, "slope": 20, "window": "Fixed 1200 x 1500"}
```

Returns `{"roof": id, "walls": [ids], "window": id|null}`. (Run it on a roof of its own: both dormers above are at the same
place.)

### Related

`edit_boundary` ([[Sketch Mode]]), `edit_shape` and `falls` for flat roofs ([[Shape Editing]]), `roof_by_face`
([[Massing]]), walls' `attach_top` ([[Walls]]). `elements {"category": "roof"}` gives faces, area and volume.
