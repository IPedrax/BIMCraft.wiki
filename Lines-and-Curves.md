# Lines and Curves

Tools for editing **detail lines** (2D lines drawn in one view): join them, round their corners, add or remove points, convert
splines, and take polylines apart. Most also work on walls (Fillet, Trim).

**On this page:** [Join into Polyline](#join-into-polyline) · [Fillet Arc](#fillet-arc) · [Add or Delete Vertex](#add-or-delete-vertex) ·
[Convert Spline](#convert-spline) · [Explode](#explode) · [For agents](#for-agents)

---

## Join into Polyline

<img src="images/icons/join-polyline.png" width="32" height="32" alt="Join into Polyline icon">

**Join into Polyline (PJ):** select detail lines, arcs and polylines of one view that meet end to end. They become one polyline
in the first one's line style (closed if they come round). The first keeps its id; the rest are deleted.

## Fillet Arc

**Fillet Arc (FL):** click two straight detail lines (or two straight walls) and type a **radius**. The corner where they meet
(or would, extended) is rounded with an arc; each is cut back to it.

## Add or Delete Vertex

Select a polyline or spline and click **Add Vertex** near where the new point goes, or **Delete Vertex** near a corner. A spline
through control points gains a control point and keeps its shape.

## Convert Spline

<img src="images/icons/convert-spline.png" width="32" height="32" alt="Convert Spline icon">

A spline **through points** becomes the same curve by its **control points**, exactly. A spline by control points becomes one
through points that lie within 0.05 mm of it.

## Explode

**Explode Polyline (EX):** takes a polyline apart into a line or arc for each segment.

---

## For agents

| Command | Params |
|---|---|
| `join_polyline` (PJ) | `{ids}`: detail lines of one view. The reply's `notes` say which dimensions lost a reference. |
| `fillet` (FL) | `{ids: [a, b], radius}` |
| `vertex` | `{id, at: [x,y], delete?}`: `at` within 100 mm of the line (of a vertex, to delete one). |
| `convert_spline` | `{id}` |
| `explode` (EX) | `{id}` |

```text
@a = detail_line {"start": [0, 0], "end": [2000, 0]}
@b = detail_line {"start": [2000, 0], "end": [2000, 2000]}
fillet {"ids": ["@a", "@b"], "radius": 300}
@p = detail_line {"points": [[5000,0],[7000,0],[7000,2000]]}
vertex {"id": "@p", "at": [6000, 0]}
explode {"id": "@p"}
```

Related: [[Detail Lines and Line Styles]], [[Modify Tools]].
