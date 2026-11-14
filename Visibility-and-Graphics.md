# Visibility and Graphics

Choose what each view **hides** and how it **draws** the rest: colours, weights, patterns, transparency. Save a set of choices
as a **view template** and apply it to many views.

**On this page:** [Visibility/Graphics](#visibilitygraphics) · [Hide in view](#hide-in-view) · [Temporary hide and isolate](#temporary-hide-and-isolate) ·
[View filters](#view-filters) · [View templates](#view-templates) · [For agents](#for-agents)

---

## Visibility/Graphics

<img src="images/icons/visibility.png" width="32" height="32" alt="Visibility/Graphics icon">

**View > Visibility/Graphics (VV or VG)** opens the active view's dialog:

- A row for each **model category** (search by name; **All**, **None**, **Invert**).
- **Visibility** box; then **Projection/Surface** lines, patterns and transparency, and **Cut** lines and patterns. Each cell
  shows what it overrides and opens a small dialog: a **colour**, **weight** (a pen, 0 a hairline) and **dash**; a pattern's colour;
  transparency (in 3D).
- **Halftone**, and **Detail Level** by view.
- **Annotation Categories**, **Filters** (added, ordered), **Elements** (hidden or overridden one by one), **Design Options**.

**OK/Apply** sends it as one undo step; **Cancel** drops it.

![Visibility/Graphics](https://raw.githubusercontent.com/IPedrax/BIMCraft/main/docs/images/visibility-graphics.png)

## Hide in view

Select, then **Modify > View**: **Hide Element (EH)**, **Hide Category (VH)**, **Override Graphics (EO)**. **Unhide Elements (EU)**
lists what's hidden. **Reveal Hidden Elements (RH)** draws them in magenta.

## Temporary hide and isolate

On the **view control bar**: **Temporary Hide/Isolate** hides the selected elements (**HH**) or their categories (**HC**), or isolates them
(**HI**, **IC**); **HR** resets. The view wears a **cyan frame** meanwhile. **Apply Hide/Isolate to View** makes it permanent.
Temporary changes are not saved and not undone.

## View filters

**View > Filters (FT):** a filter holds **categories** and **rules** (*Type equals Exterior - 300mm*, *Area greater than 20*). A view
applies it by hiding what it picks out, or drawing it another way.

## View templates

<img src="images/icons/template.png" width="32" height="32" alt="View templates icon">

**View > View Templates (VT):** a template keeps a view's **scale, detail, visual style, V/G overrides, filters, design options,
view range, phase, phase filter and background grid**. Tick **Include** for what the views following it should take. **New from
This View**, **Duplicate**, **Rename**, **Delete**. A view's Properties names its template on a button that opens the dialog.

### In pictures

**The View tools: the Tools palette (BIMCraft look) and the ribbon (Rev look)**

| Tools palette | Ribbon |
|---|---|
| ![The View tools: the Tools palette (BIMCraft look) and the ribbon (Rev look)](images/palette-view.png) | ![The View tools: the Tools palette (BIMCraft look) and the ribbon (Rev look)](images/ribbon-view.png) |

![Visibility/Graphics (VV)](images/dlg-visibility-graphics.png)

*Visibility/Graphics (VV).*

![View Templates (VT)](images/dlg-view-templates.png)

*View Templates (VT).*

![Background Grids](images/dlg-background-grid.png)

*Background Grids.*

![Walls cut in red at weight 8, and the doors hidden](images/vis-override.png)

---

## For agents

```text
wall {"points": [[0,0],[0,6000],[8000,6000],[8000,0]], "closed": true, "type": "Exterior - 300mm"}
door {"at": [2000, 0]}
graphics {"view": "Level 1", "hide": ["door"]}
graphics {"view": "Level 1", "categories": {"wall": {"cut": {"color": "#cc0000", "weight": 6}}}}
filter {"name": "Thick walls", "categories": ["wall"], "rules": [{"field": "Type", "op": "equals", "value": "Exterior - 300mm"}]}
graphics {"view": "Level 1", "filters": [{"filter": "Thick walls", "projection": {"color": "#0066cc"}}]}
template {"name": "Presentation", "from": "Level 1", "controls": ["scale", "detail"]}
graphics {"view": "Level 1", "template": "Presentation"}
```

`graphics {view?, hide?, show?, hide_elements?, show_elements?, categories?, elements?, filters?, phase?, phase_filter?, options?, layers?,
template?, background_grid?, orientation?, reset?}`; with none, it returns the view's settings. An **override** is
`{hidden?, projection?: style, cut?: style, halftone?, transparency?}`; a **style** is `{color?, weight? (pen 0 to 16), dash?
(solid|dashed|dotted), fill?, foreground?, background?}`. Subcategories (`roomreference`, `roomseparator`, `dooropening`,
`windowopening`) hide with their category. In 3D, rooms are hidden unless `show: ["rooms"]`.

`filter {name, categories?, rules?: [{field, op, value}], delete?}`: ops are `equals`, `not-equals`, `greater`, `greater-or-equal`,
`less`, `less-or-equal`, `contains`, `not-contains`, `begins-with`, `not-begins-with`, `ends-with`, `not-ends-with`, `has-value`,
`has-no-value`.

`template {name, from?, like?, kind?, rename?, controls?: [categories, filters, range, phase, options, scale, detail, style, background_grid], …, delete?}`.

Related: [[View Settings]], [[Phasing and Design Options]].
