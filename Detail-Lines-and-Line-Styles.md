# Detail Lines and Line Styles

**Detail lines** are 2D lines drawn in **one view** only: lines, arcs, circles, ellipses, polylines and splines. They are not part
of the building. A **line style** sets a line's pen, colour and pattern.

**On this page:** [Detail Line](#detail-line) · [Line styles](#line-styles) · [Line patterns](#line-patterns) · [Linework](#linework) · [For agents](#for-agents)

---

## Detail Line

<img src="images/icons/line.png" width="32" height="32" alt="Detail Line icon">

**Annotate > Detail Line (DL)**, then pick a shape in the **Draw** panel: Line, Rectangle, Polygon, Circle, Arc (several ways),
Spline, Ellipse, Polyline, or **Pick Lines**. Choose a **line style** in the Options Bar. Snaps pick up model edges and other
lines. Edit with the [[Lines and Curves]] and [[Modify Tools]].

## Line styles

<img src="images/icons/thin-lines.png" width="32" height="32" alt="Line styles icon">

**Manage > Line Styles:** a style has a **pen** (0, a hairline, to 16), a **colour** and a **pattern**. A project starts with
*Hairline, Thin Lines, Medium Lines, Wide Lines, Hidden Lines, Centre Lines* and *Overhead Lines*. Renaming a style renames it
for every line; you can't delete one while a line uses it. Pens are paper widths: see [[Line Weights and Object Styles]].

## Line patterns

<img src="images/icons/line-patterns.png" width="32" height="32" alt="Line patterns icon">

**Manage > Line Patterns:** a pattern is 1 to 32 segments: dash, space, dot, offset lines, wave, zigzag, or text along the
line. Each is 0.05 to 100 mm on paper, so a pattern reads the same at any scale.

## Linework

<img src="images/icons/linework.png" width="32" height="32" alt="Linework icon">

**Linework (LW):** click an **edge** of an element in a plan: it is drawn in that view only in another line style, or **not at
all** (invisible). Click again with Remove to restore it. A view holds at most 2000 such edges.

### In pictures

![Manage > Line Styles](images/dlg-line-styles.png)

*Manage > Line Styles.*

![Manage > Line Patterns](images/dlg-line-patterns.png)

*Manage > Line Patterns.*

![Detail lines in different shapes and a red dashed line style](images/annotation-shapes.png)

---

## For agents

`detail_line {view?, style?, <a curve>}`; one of:

| Curve | Keys |
|---|---|
| Polyline | `points`, `arcs?` (each segment's turn), `closed?` |
| Line or arc | `start`, `end`, `arc?` degrees or `through?` |
| Circle | `centre`, `radius` |
| Ellipse | `centre`, `radii: [a, b]`, `angle?`, `span?` |
| Spline by control points | `control`, `knots?` |
| Spline through points | `fit`, `start_tangent?`, `end_tangent?` |

`view` is a name or id: a level's plan (default lowest; plan mm), a section or elevation, or a sheet.

```text
line_style {"name": "Red dashed", "pen": 4, "color": "#cc0000", "pattern": "Dash"}
@l = detail_line {"start": [0, 8000], "end": [8000, 8000], "style": "Red dashed"}
detail_line {"points": [[0,9000],[2000,9000],[2000,10000]]}
detail_line {"centre": [5000, 9500], "radius": 600}
```

| Command | Params |
|---|---|
| `line_style` | `{name?, pen?, color?: "#rrggbb"\|[r,g,b], pattern?, rename?, delete?}`: a new one needs `pen`. Without `name`, lists. |
| `line_pattern` | `{name?, segments?: [{dash: mm}\|{space: mm}\|"dot"\|{wave…}\|{zigzag…}\|{text…}], rename?, delete?}` |
| `linework` | `{view?, id, at, style? \| invisible?, remove?}` |

Related: [[Lines and Curves]], [[Filled Regions and Fill Patterns]].
