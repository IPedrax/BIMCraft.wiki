# View Settings

Each view has its own **scale**, **detail level** and (in 3D) **visual style**. They sit at the left of the **view control bar**
under the view, and in the view's Properties.

**On this page:** [Scale](#scale) · [Detail level](#detail-level) · [Visual style](#visual-style) · [For agents](#for-agents)

---

## Scale

Every plan, section and elevation has a scale (**1 : 100** until you change it). Annotation (lettering, grid bubbles, tags,
dimension ticks) and **line weights** are the **paper's** at that scale, so what you see matches what prints. The menu lists
1 : 1 to 1 : 1000, or in a project in feet and inches the architectural (12" = 1'-0" to 1/32" = 1'-0") and engineering scales;
**Custom** takes `n`, `1 : n` or `1/4" = 1'-0"`. A view on a sheet takes its scale for the viewport.

## Detail level

| Level | Draws |
|---|---|
| **Coarse** | One poché, openings as their gaps. |
| **Medium** | Compound wall layers with lines between them, and a door's leaf, swing and glass. |
| **Fine** (default) | Also the layers' hatch patterns and a floor's surface pattern. |

## Visual style

In a 3D view: **Shaded**, **Hidden Line** or **Wireframe**; see [[3D View]].

If a view follows a **view template** that controls one of these, it shows the template's value, greyed out, with the
template's name on hover ([[Visibility and Graphics]]).

### In pictures

![Background Grids](images/dlg-background-grid.png)

*Background Grids.*

![Coarse detail: one poché](images/plan-coarse.png)

![Fine detail: layers and patterns](images/plan-fine.png)

![At 1 : 20 the line weights and lettering follow the paper](images/plan-1-20.png)

---

## For agents

```text
wall {"points": [[0,0],[4000,0]]}
scale {"view": "Level 1", "scale": 50}
detail {"view": "Level 1", "detail": "coarse"}
visual_style {"style": "wireframe"}
```

- `scale {view, scale?}`: 1 to 100000; without `scale` it reports. `null` is refused.
- `detail {view, detail?: coarse|medium|fine}`.
- `visual_style {view?, style?}`.

Each is one undo step and is saved with the project. Related: [[Floor Plans]], [[Sheets]].
