# Massing

A **mass** is a rough volume of a building: an outline extruded up. You use it to study a shape, read its areas and volumes,
and then **make floors, walls and a roof from it**. Masses are their own category, so you can hide them with one key.

**On this page:** [Mass](#mass) · [Model by Face](#model-by-face) · [Show Mass](#show-mass) · [For agents](#for-agents)

---

## Mass

<img src="images/icons/mass.png" width="32" height="32" alt="Mass icon">

### How to use it

1. Open a plan and click **Mass** (Massing tab, shortcut **MS**).
2. In the **Options Bar** choose how high: **up to a level**, or **Unconnected** with a height.
3. Click the footprint's **corners**. The outline and its **area** show before you finish.
4. Press **Enter**, or click the first corner again.

A mass is drawn **dashed** in plans and sections, and as a **see-through solid** in 3D.

### Shaping it

- **Top outline.** In Properties, type a **Top Outline**: corners as `x, y; x, y; …`, **as many as the footprint**, in the
  same order. The mass is **lofted** straight from the footprint to the top, so it can taper or twist.
- **Lean.** Moves the whole footprint sideways for the top: a sloped mass.

Properties also shows its **area**, **volume** and **gross floor area**. **View > Schedules** has *Mass* and *Mass Floor*
schedules.

## Model by Face

Select a mass. On the contextual tab, **Model by Face** offers:

| Tool | Shortcut | What it makes |
|---|---|---|
| **Mass Floors** | MF | A floor of the footprint at **each level** the mass crosses. Run again, and it updates the same floors instead of making new ones. |
| **Wall by Face** | WB | A wall on **each edge** of the footprint, as tall as the mass, with its exterior outward. |
| **Floor by Face** | FB | A floor on the mass's **top** face. |
| **Roof by Face** | RB | A roof on the top face: flat, or with a slope. |
| **Update to Face** | UF | Rebuilds what those made, so it follows the mass again. |

Walls, floors and roofs made this way are **ordinary elements** afterwards. Types and slopes you changed stay when you update.

## Show Mass

<img src="images/icons/visibility.png" width="32" height="32" alt="Show Mass icon">

**Show Mass (MH)** hides the masses in the view, or shows them again, in one step. It's the same as hiding the *Mass*
category in Visibility/Graphics ([[Visibility and Graphics]]).

### If something goes wrong

| Message or problem | What to do |
|---|---|
| *Update to Face* refuses and names a face | The footprint has fewer corners now. Fix the mass, or delete what that face made. |
| A bow-tie outline is refused | Outlines must be simple. Redraw it. |

### In pictures

**The Massing tools: the Tools palette (BIMCraft look) and the ribbon (Rev look)**

| Tools palette | Ribbon |
|---|---|
| ![The Massing tools: the Tools palette (BIMCraft look) and the ribbon (Rev look)](images/palette-massing.png) | ![The Massing tools: the Tools palette (BIMCraft look) and the ribbon (Rev look)](images/ribbon-massing.png) |

![A sloped mass (the top is leaned 2.5 m sideways)](images/mass-3d.png)

---

## For agents

### `mass` — Mass (MS)

| Param | Type | Default | Meaning |
|---|---|---|---|
| `boundary` | `[[x,y], …]` | required | The footprint. |
| `level` | name or id | lowest | |
| `base_offset` | mm | `0` | |
| `top_level` / `height` | name or id / mm | the next level | How far up. |
| `top` | `[[x,y], …]` | — | A top outline, as many points as the footprint, same order: lofted. |
| `lean` | `[dx, dy]` | — | Top = footprint moved sideways. |
| `name` | string | — | |

Returns `{id, area_m2, height, volume_m3}`.

```text
@m = mass {"boundary": [[0,0],[8000,0],[8000,6000],[0,6000]], "level": "Level 1", "top_level": "Level 2", "name": "Block"}
mass {"boundary": [[20000,0],[28000,0],[28000,6000],[20000,6000]], "height": 6000, "lean": [2000, 0]}
mass_floors {"mass": "@m"}
wall_by_face {"mass": "@m"}
floor_by_face {"mass": "@m"}
roof_by_face {"mass": "@m", "slope": 25, "overhang": 300}
update_by_face {"mass": "@m"}
show_mass {"show": false}
```

- `mass_floors {mass?, type?, prune?}`: returns `ids`, `made`, `updated`, `stale`, `removed`; a second run makes no second floor.
  `prune` deletes floors on levels the mass no longer crosses. `schedule {"category": "massfloors"}` lists areas and volumes per level.
- `wall_by_face {mass, faces?: [edge, …], type?, location?}`, `floor_by_face {mass, type?}`, `roof_by_face {mass, type?, slope?, overhang?}`.
- `update_by_face {mass?, ids?}`: returns `updated` and `unchanged`.
- `show_mass {view?, show?}`: returns `shown`, `hidden`.

Related: [[Floors]], [[Walls]], [[Roofs and Dormers]], [[Schedules]].
