# Shape Editing

Shape editing folds a floor's top (or a flat roof's) into planes: falls to a drain in a shower or on a terrace, a ridge, a
valley. You raise or lower **points** and draw **split lines** the top folds along.

**On this page:** [Modify Sub Elements](#modify-sub-elements) · [Add Point and Add Split Line](#add-point-and-add-split-line) ·
[Falls to drains](#falls-to-drains) · [Reset Shape](#reset-shape) · [For agents](#for-agents)

---

## What it does

A shaped top is made of a **point** at a height (millimetres above or below where the top would be) and **split lines**
between points. Between them the top is flat triangles, merged where neighbours lie in the same plane. The floor keeps its
type's thickness plumb, so the underside is shaped too; with a **variable layer** (a screed) the underside stays level and
the screed takes up the difference.

A shaped floor can't also have a slope arrow.

## Modify Sub Elements

<img src="images/icons/modify-sub-elements.png" width="32" height="32" alt="Modify Sub Elements icon">

1. Select a floor (or a flat roof).
2. On the contextual tab, under **Shape Editing**, click **Modify Sub Elements**.
3. Each point's **height** is written beside it. Click a point, a corner or an edge's two ends.
4. Type the height in the Options Bar's **Elevation**, or **drag the point's grip**. In 3D, grips drag up and down.

## Add Point and Add Split Line

- **Add Point:** click the top, at the Options Bar's **Elevation**. Check **Absolute** to measure from the level instead of
  from the unshaped top.
- **Add Split Line:** click two points (they snap to points, corners and edges). The top folds along that line.

While you hold a grip, the **creases** its release will make are drawn.

## Falls to drains

For a flat floor or roof that must drain, use **Falls**: give the **drain** positions and the **least fall** (in percent). BIMCraft
shapes the top so water runs to each drain: ridges where two drains meet, valleys from each drain to its corners, each drain
as deep as the fall needs for its farthest corner.

Use **ridges** (lines from the outline to another) to split the surface into parts, each needing its own drain.

## Reset Shape

<img src="images/icons/reset-shape.png" width="32" height="32" alt="Reset Shape icon">

Click **Reset Shape** to take every point and line off. The floor is flat at its offset again.

### If something goes wrong

| Message | What to do |
|---|---|
| A point lies outside the outline or in an opening | Move it inside. |
| Two points within 1 mm | Merge them into one. |
| Split lines cross | Redraw one so they don't cross. |
| *the variable layer would be thinner than nothing* | Raise the layer's thickness; the message says by how much. |

### In pictures

![Falls to a drain in the middle of a floor](images/falls-3d.png)

---

## For agents

### `edit_shape` — gives the whole shape (or reads it)

`{id, points?: [{at: [x,y], z, id?}, …], lines?: [{a: [x,y], b: [x,y], id?}, …], absolute?}`

`z` is mm above (negative: below) where the top would be without it; with `absolute`, an elevation. Without `points` or
`lines` it **returns** the shape: its points and lines with ids, its corners and heights, `faces` (planes) and `top` (lowest,
highest). A line end that is no point and no corner becomes a point at the height the top has there.

### `add_point`, `add_split_line`, `reset_shape`

```text
wall {"points": [[0,0],[0,6000],[8000,6000],[8000,0]], "closed": true, "type": "Exterior - 300mm"}
@f = floor {}
add_point {"id": "@f", "at": [4000, 3000], "z": -60}
add_split_line {"id": "@f", "a": [0, 0], "b": [4000, 3000]}
edit_shape {"id": "@f"}
reset_shape {"id": "@f"}
```

`add_point {id, at, z?, absolute?, offset?}`: `offset` is mm over the top as it is now (Revit's Along Surface). Within 1 mm
of a point, it sets that point's height. `add_split_line {id, a, b}`. Each returns `{faces, id, top}`.

### `falls`

`{id, drains: [[x,y], …], fall: 1.5, ridges?: [[[x,y],[x,y]], …]}`

```text
falls {"id": "@f", "drains": [[4000, 3000]], "fall": 1.5}
edit_shape {"id": "@f", "points": [{"at": [4000, 3000], "z": -80}], "lines": [{"a": [0, 0], "b": [4000, 3000]}]}
```

Returns each drain's depth, `faces` and `top`. It's refused, saying why and where, if a corner can only be reached across
the outline or a ridge, or a plane can't fall as asked.

### Rules

- Applies to floors, and to flat roofs by footprint (slope 0, no extrusion, no join; their underside follows). A shaped
  floor has no slope arrow; a shaped roof no `slope`.
- `Model::check` refuses points outside the outline or in an opening, points within 1 mm, a split-line end that is no point
  and no corner, and lines that cross.
- Related: [[Floors]], [[Roofs and Dormers]], [[Sketch Mode]].
