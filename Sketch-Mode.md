# Sketch Mode

**Sketch mode** is how you draw an outline: a floor's, a ceiling's, a roof's footprint, a shaft's. You draw lines, and when
you finish, BIMCraft joins them into closed loops and checks them. Closed loops inside the outline become **holes**.

**On this page:** [Starting and finishing](#starting-and-finishing) · [Drawing lines](#drawing-lines) ·
[Editing lines](#editing-lines) · [When Finish says no](#when-finish-says-no) · [For agents](#for-agents)

---

## Starting and finishing

- **New element:** choose **Floor**, **Ceiling**, **Roof** or **Shaft**, then **Boundary Line** (or **Sketch Ceiling**).
- **Existing element:** select it and click **Edit Boundary**.

The ribbon shows **Finish Edit Mode** (the tick) and **Cancel**. Nothing reaches the model until you finish. **Cancel** drops
everything you drew.

## Drawing lines

Use the **Draw** panel: lines, rectangles, polygons, circles, arcs, splines and ellipses. **Pick Walls** puts a line along each
wall you click. **Pick Lines** takes existing lines. Snaps work as in plans (see [[Desktop Tour]]); sketch lines also snap to
each other.

In the **3D view**, sketch mode draws on the element's own plane, or on the view's **work plane** (a level, a face, or three
points).

## Editing lines

Switch to **Modify** inside sketch mode. Click a line, or drag a box (left to right takes what's inside, right to left what it
touches). Its **grips** (corners, a circle's centre) drag it, taking every line joined there along. **Delete** removes it.
**Ctrl+Z** takes back the last line.

## When Finish says no

BIMCraft names every problem at once, with the lines they're about, and colours those lines:

| Problem | Fix |
|---|---|
| A line is too short, or out of range | Delete it or make it longer. |
| Two lines cross | Trim them to the crossing. |
| A line ends part way along another | Extend or split so they meet at an end. |
| Two lines lie along each other | Delete one. |
| Three or more lines meet at a point | Keep two. |
| An end no line meets | Join it to another end, or delete the line. |
| A loop with no area | Delete it. |

A sketch is limited to 200,000 straight pieces (a circle counts as up to 8,193).

---

## For agents

### `sketch` — solves without making anything

`{lines: [[[x,y],[x,y]], …]}`: lines in any order, either way round, joined within 1 mm into closed loops. Returns each
region's `outline` (counter-clockwise), `holes` (clockwise) and `area_m2`, or **every problem** with the lines it's about
(numbered from 0).

```text
sketch {"lines": [[[0,0],[4000,0]], [[4000,0],[4000,3000]], [[4000,3000],[0,3000]], [[0,3000],[0,0]]]}
```

### Line forms

In `sketch` params of `floor`, `ceiling`, `roof`, `shaft` and `edit_boundary`: a straight line `[[x,y],[x,y]]`; an arc
`[[x,y],[x,y],[x,y]]` (start, end, a point it passes through); or `{start, end, through?, id?}`. Arcs are cut into chords of at
most 5°.

### `edit_boundary {id, sketch?}`

Redraws an element's outline and holes all at once. **Without `sketch`** it returns the lines to edit, each with an `id`; send
them back with their `id` to keep them (a roof keeps its gables on edges that stay). Outlines must be simple; the error names
the edges and what to do.

### Parts

Each kept line is a part with its own id and GUID (`HasPart`), moving with the element and new on a copy.
