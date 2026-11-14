# Floors

A floor is a horizontal slab: the floor of a storey, a terrace, a structural slab. You can make one under the walls with a
single click, or draw its outline yourself. Floors can have holes, slope, and be shaped with falls to a drain.

**On this page:** [Floor](#floor) · [Drawing a floor's outline](#drawing-a-floors-outline) · [Sloped floors](#sloped-floors) ·
[Changing a floor](#changing-a-floor) · [For agents](#for-agents)

---

## Floor

<img src="images/icons/floor.png" width="32" height="32" alt="Floor icon">

### What it is

A floor is a slab with:

- an **outline** (and maybe **openings**, holes inside it);
- a **type**, which sets its thickness and layers (for example screed, concrete, finish), listed from the **top down**;
- a **level**, with its **top** at the level or at an offset above or below it.

Its top is at the level, and its thickness hangs **below** it, as in Revit.

### How to use it: under the walls (one click)

1. Open the floor plan of the level.
2. Click **Floor** (Architecture tab).
3. Pick the floor type in the Type Selector.
4. Click inside the walls.

A slab goes under the whole outline of the level's walls, along their centre lines. If there's a **courtyard** (a ring of
walls standing free inside the others, with no room in it), the floor stays open over it. The new floor is selected, ready
for you to check or change.

### Good to know

- The floor's outline is taken from the walls **when you make it**. If you later move a wall, use **Edit Boundary** to
  redraw the floor (see below).
- Walls can be **attached** to a floor, so their base stands on it or their top stops under it (see [[Walls]]).
- **Structural floors:** a floor marked **Structural** is a structural slab (the Structure tab's *Floor: Structural*).
  Reinforcement can be added to it (see [[Reinforcement]]).
- **Shafts** cut through floors: see [[Shafts]].
- A floor's top in plan shows its material's surface pattern; its cut in sections shows its layers.

## Drawing a floor's outline

Draw the outline yourself for a balcony, a terrace, or a floor of any shape. This uses **sketch mode** (see
[[Sketch Mode]] for everything it can do).

1. Start **Floor**, then choose **Boundary Line** (or select an existing floor and choose **Edit Boundary**).
2. Draw the outline with the **Draw** tools: lines, rectangles, polygons, arcs, circles, or **Pick Walls** (a line along each
   wall you click).
3. To make a **hole**, draw a closed loop inside the outline.
4. Click **Finish Edit Mode** (the green tick).

If the lines don't close, cross, or overlap, BIMCraft doesn't make the floor: it says what's wrong and where, and colours
the lines at fault. Fix them and Finish again. **Cancel** leaves without changing anything.

## Sloped floors

A floor can slope along a **slope arrow**, for a ramp-like slab or a drainage fall.

1. Select the floor.
2. On the contextual tab, under **Shape Editing**, click **Slope Arrow**.
3. Click the arrow's **tail** (where the floor stays at its height), then its **head** (the way it rises).
4. Set the slope in the Options Bar, or afterwards in Properties (**Slope (°)**).

The floor stays its type's thickness measured square to the slope. Properties shows a small section of the slab at its
true angle, with quick buttons for **Flat, 1%, 2% and 5%**. A negative slope falls toward the head.

For falls in several directions (to a drain in the middle of a shower or a flat roof), use **Shape Editing** instead: see
[[Shape Editing]].

## Changing a floor

Select it, then in **Properties**:

| Property | What it does |
|---|---|
| **Level** | The level it belongs to. |
| **Height Offset From Level** | Raises (or, negative, lowers) its top from the level. |
| **Slope (°)** | Its slope along the slope arrow, if it has one. |
| **Area** | Read-only: its area. |
| **Thickness** | Read-only: its type's thickness. |
| **Structural** | Whether it is a structural slab. |
| **Pattern Angle (°)** | Turns the surface pattern on its top (tiles, boards). |

**Edit Type** opens its type: duplicate it, then edit its **layers** from the top down (function, material, thickness).
One layer may be marked **variable**, the layer that gets thicker or thinner when the top is shaped with falls.

### If something goes wrong

| Message or problem | What to do |
|---|---|
| The floor's outline *crosses itself*, *lies along itself* or has a *spike* | An outline must be a simple loop. Use **Edit Boundary** and redraw the edges the message names. |
| *Lines don't meet* when you Finish | An end is not joined to another line. Drag the end onto its neighbour (the snaps help), or trim the two to a corner. |
| A sloped floor without a slope arrow | A floor can only slope along an arrow. Add one with **Slope Arrow**. |

### In pictures

![The Floor tool](images/tool-floor.png)

*The Floor tool.*

![A floor selected: its layers in the Inspector](images/selected-floor.png)

*A floor selected: its layers in the Inspector.*

![A floor type's layers](images/edit-type-floor.png)

*A floor type's layers.*

![A floor shaped with falls to a drain](images/falls-3d.png)

---

## For agents

### `floor` — Floor (Architecture > Floor)

| Param | Type | Default | Meaning |
|---|---|---|---|
| `boundary` | `[[x,y], …]` | the outline of the level's walls | The outline's points. Without `boundary` or `sketch`: the outline of the level's walls along their centre lines, open over each free-standing loop with no room in it (a courtyard). |
| `openings` | `[[[x,y], …], …]` | `[]` | Holes inside the outline, apart from each other. |
| `sketch` | lines | — | Instead of `boundary`/`openings`: sketch lines, `[[x,y],[x,y]]` straight, `[[x,y],[x,y],[x,y]]` an arc (start, end, then a point it passes through), or `{start, end, through?, id?}`. Solved as in [[Sketch Mode]]. |
| `level` | name or id | the lowest level | The level. |
| `type` | string | `Generic - 200mm` | Floor type name. |
| `offset` | number (mm) | `0` | Top above (negative: below) the level. |
| `slope` | number (degrees) | — | With `arrow`: rises (negative: falls) toward the head. |
| `arrow` | `[[x,y],[x,y]]` | — | The slope arrow: tail (where the top is at `offset`), head. |
| `structural` | bool | `false` | A structural slab. |

```text
# floor {} takes its outline from the walls, so draw them first
wall {"points": [[0,0],[0,6000],[8000,6000],[8000,0]], "closed": true, "type": "Exterior - 300mm"}
floor {}
floor {"level": "Level 2", "type": "Generic - 200mm", "boundary": [[0,0],[8000,0],[8000,6000],[0,6000]]}
floor {"boundary": [[0,6000],[8000,6000],[8000,8000],[0,8000]], "offset": -50}
floor {"boundary": [[0,0],[10000,0],[10000,8000],[0,8000]], "openings": [[[4000,3000],[6000,3000],[6000,5000],[4000,5000]]]}
floor {"boundary": [[0,0],[6000,0],[6000,3000],[0,3000]], "slope": 2, "arrow": [[0,1500],[6000,1500]]}
floor {"sketch": [[[0,0],[6000,0]], [[6000,0],[6000,4000]], [[6000,4000],[0,4000],[3000,5500]], [[0,4000],[0,0]]]}
```

**Returns** `{"id": <floor>, "area_m2": …}`.

`floor {}` (or `floor {"level": …}` without a boundary) needs walls enclosing an area on that level, else:
`floor: no walls enclose an area on Level 2; give boundary`.

**Checks:** the outline and each opening must be **simple**: no edge crossing or lying along another, none ending part
way along one, no spike or keyhole slit; openings inside the outline and apart. The error names the edges. A sloped floor
needs an arrow; a shaped floor can't have one.

### Changing a floor

```text
@f = floor {}
modify {"id": "@f", "offset": 150}
modify {"id": "@f", "pattern_origin": [0, 0], "pattern_angle": 45}
edit_boundary {"id": "@f"}
edit_boundary {"id": "@f", "sketch": [[[0,0],[9000,0]], [[9000,0],[9000,6000]], [[9000,6000],[0,6000]], [[0,6000],[0,0]]]}
```

(In a script after the walls; outside one, use the floor's id.) `modify` returns the floor as `elements` shows it.

- `edit_boundary {id}` without `sketch` returns the current outline and holes **as sketch lines**, each with its `id`;
  send them back edited (keeping `id`s where a line stays) to redraw it.
- `modify` of `boundary` or `openings` is held to the same simple-outline rule.

### Related

- `sketch {lines}` solves a sketch without making anything: [[Sketch Mode]].
- `edit_shape`, `add_point`, `add_split_line`, `reset_shape`, `falls`: [[Shape Editing]].
- `floor_by_face` and `mass_floors`: [[Massing]]. `shaft`: [[Shafts]].
- `elements {"category": "floor"}` gives each floor's `area_m2`, `volume_m3`, `thickness`.
