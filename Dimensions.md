# Dimensions

Dimensions measure the model and **follow it**: move a wall and its dimension changes. They can also be **locked** or kept
**equal**, and then they hold the model in place.

**On this page:** [Aligned and Linear](#aligned-and-linear) · [Angular, Radial, Diameter, Arc Length](#angular-radial-diameter-arc-length) ·
[Locks and EQ](#locks-and-eq) · [Dimension text](#dimension-text) · [Dimension types](#dimension-types) · [3D dimensions](#3d-dimensions) · [For agents](#for-agents)

---

## Aligned and Linear

**Annotate > Aligned (DI):**

1. Pick **parallel references**. Each is the line nearest the cursor: a wall's face, centre line or end, a door's or window's
   centre or jamb, a column's face or centre line, a grid.
2. Or pick **endpoints** (a wall's end or corner, a column's corner, a line's or grid's end); a square marks them.
3. Click **away** from them to place the dimension line.
4. More picks make a **chain**. **Enter** finishes.

**Linear:** pick endpoints, then click where it goes. It's horizontal or vertical as the cursor lies. The Options Bar's **Place**
(Auto, Aligned, Horizontal, Vertical; **Space** steps them) lays either tool's dimension.

## Angular, Radial, Diameter, Arc Length

| Tool | Do |
|---|---|
| **Angular** | Pick two lines that meet, then click where the arc goes. |
| **Radial**, **Diameter** | Pick a round column, a curved wall, a circle or an arc, then click where it goes. |
| **Arc Length** | Pick a curved wall or an arc; to measure part of it, pick two ends on it; then click where it goes. |

## Locks and EQ

Select a dimension: a **padlock** shows under each segment and **EQ** past its end.

- **Padlock:** click to **lock** the segment at its length. What it measures to now moves with what moves.
- **EQ:** keeps all segments **equal**.
- If a command would break a constraint, it is **refused** and says which dimension can't be kept.

Click a dimension's **number** to type a new length: the segment's second reference moves (or both, for one wall's length).

## Dimension text

Double-click a number (or click **Aa** over a selected dimension) to open **Dimension Text**: a **prefix**, **suffix**, text
**above** or **below**, or text **in place of** the number, for that segment.

## Dimension types

**Edit Type** on a dimension opens **Dimension Type Properties**: tick style (diagonal, arrow, dot…), sizes, line and tick pens,
colour, witness line gap and extension, text font and size, units format. Types: *Arrow - 2.5mm Arial*, *Diagonal - 2.5mm Arial*.

## 3D dimensions

In a 3D view, **Aligned (DI)** measures between two points of the model (or an edge), drawn in that view and on a sheet that
holds it.

### In pictures

**The Annotate tools: the Tools palette (BIMCraft look) and the ribbon (Rev look)**

| Tools palette | Ribbon |
|---|---|
| ![The Annotate tools: the Tools palette (BIMCraft look) and the ribbon (Rev look)](images/palette-annotate.png) | ![The Annotate tools: the Tools palette (BIMCraft look) and the ribbon (Rev look)](images/ribbon-annotate.png) |

![A plan with a dimension, tags, a spot elevation and a note](images/plan-annotated.png)

---

## For agents

### `dimension` (DI)

`{refs: [ref, …], at: [x, y], level?, kind?: aligned|linear|angular|radial|diameter|arc_length, orient?: horizontal|vertical}`.
With `id` it **edits** that dimension: `refs`, `at`, `kind`, `orient`, `type`, text and `equality` change when given.

A **ref** is `{id, face?}`:

| Of | `face` values |
|---|---|
| Wall | `centre` (default), `left`, `right`, `start`, `end` |
| Door, window | centre, or the jamb toward the wall's `start` or `end` |
| Column, structural column | `along` centre line (default), `across`, `left`, `right`, `start`, `end` |
| Grid | its line |
| Detail line | the line, or its `start`/`end` |

With `point: "start"|"end"`, `{id, face?, point}` is a point; or `[x, y]` on one of those lines; or `{endpoint: [x, y]}`, the nearest
end within 100 mm.

```text
@w = wall {"points": [[0,0],[0,6000],[8000,6000],[8000,0]], "closed": true, "type": "Exterior - 300mm"}
@dim = dimension {"refs": [{"id": "@w.ids.0", "face": "start"}, {"id": "@w.ids.2", "face": "start"}], "at": [4000, -1500]}
dimension_constraint {"id": "@dim", "locked": [0]}
dimension_text {"id": "@dim", "prefix": "~", "suffix": " clear"}
dimension_type {"name": "Large ticks", "like": "Arrow - 2.5mm Arial", "tick": "dot", "tick_size": 3}
```

| Command | Params |
|---|---|
| `dimension_constraint` | `{id, equal?, locked?: [segment, …]}`. Segments count from 0. |
| `dimension_text` | `{id, segment?, prefix?, suffix?, above?, below?, replace?}` |
| `dimension_value` | `{id, value, segment?, hold?: start\|end\|both\|ref}`: types a length into a segment. |
| `dimension_segment` | `{id, segment}`: takes a segment out of a chain. |
| `dimension_type` | `{name?, like?, rename?, delete?, …values}`: `string` (continuous\|baseline\|ordinate), `tick`, `tick_size`, `line_pen`, `tick_pen`, `color`, `witness`, `text_size`, `font`, … Without `name`, lists types. |
| `dimension_3d` | `{refs: [ref, ref], at: [x,y,z], view?, type?}` with refs `{at: [x,y,z]}` or `{at, edge}`. |

Related: [[Text]], [[Walls]], [[Tags and Spot Elevations]].
