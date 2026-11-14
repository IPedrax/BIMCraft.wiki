# Types and Materials

A **type** is a reusable recipe shared by every element of it. A **material** is a colour, a hatch and a texture. Walls, floors,
roofs and ceilings are built of **layers**, each of a material.

**On this page:** [Edit Type](#edit-type) · [Layers](#layers) · [Materials](#materials) · [Purge Unused](#purge-unused) · [For agents](#for-agents)

---

## Edit Type

Select an element and click **Edit Type** in Properties. **Type Properties** opens: the **family** and **type** at the top with
**Duplicate** and **Rename**; the type's parameters in a table under group bars that fold (Construction, Dimensions, Materials
and Finishes, Graphics, Text…); **OK, Cancel, Apply**.

- **Change the type everywhere it is used:** edit and OK.
- **Make a new one:** **Duplicate…**, name it, then edit. The selected element moves onto it.
- **Rename:** elements follow; the type keeps its GUID.
- A type can't be **deleted** while something uses it (it says how many), nor can the last type of a category.

Types exist for: wall, floor, ceiling, roof, door, window, column, structural column, footing, beam, strip footing, pipe,
duct, conduit, cable tray, wire, down and earthing conductors, cable, railing and room.

## Layers

A wall type's layers go **from the exterior in**; a floor's, roof's or ceiling's **from the top down**. Each layer has a
**function** (Structure, Substrate, Thermal/Air, Membrane, Finish), a **material** and a **thickness**; the type's thickness is
the sum. **Insert Layer**, **Out/In** (Up/Down), **Delete**. A floor or roof layer may be **variable**: it takes up the
difference when the top is shaped ([[Shape Editing]]).

## Materials

<img src="images/icons/materials.png" width="32" height="32" alt="Materials icon">

**Manage > Materials** is the project's library. Each material has a **shading colour** (and **transparency**, 0 to 100 %), a
**cut pattern** (in plans and sections) and a **surface pattern** (solid, diagonal, crosshatch, horizontal, vertical, grid, brick,
concrete, insulation), and a **texture**: one drawn in code, or **Picture…** a PNG or JPEG from your disk, with its tile size,
angle and offset. **Save to Favorites** keeps it for every project ([[Components and Families]]). A material can't be deleted
while a layer uses it.

![Materials](https://raw.githubusercontent.com/IPedrax/BIMCraft/main/docs/images/materials.png)

## Purge Unused

<img src="images/icons/delete.png" width="32" height="32" alt="Purge Unused icon">

**Manage > Purge Unused (PU)** lists what nothing uses, by kind (types and families checked; also materials, pictures, filters,
templates, title blocks) and takes it out in one undo step. A category keeps one type and a family one type.

### In pictures

![Favorites](images/dlg-favorites.png)

*Favorites.*

---

## For agents

```text
wall {"points": [[0,0],[4000,0]]}
type {"category": "wall", "name": "Party - 250mm", "thickness": 250}
type {"category": "door", "name": "Single 1000 x 2200", "width": 1000, "height": 2200}
type {"category": "beam", "name": "Beam 250 x 600", "width": 250, "depth": 600, "material": "Concrete"}
rename_type {"category": "wall", "type": "Party - 250mm", "name": "Party wall"}
delete_type {"category": "wall", "type": "Party wall"}
material {"name": "Oak", "color": "#b08a5a", "cut": "diagonal", "surface": "horizontal", "texture": {"kind": "boards", "size": [1200, 120]}}
material {"name": "Tinted glass", "color": [120, 160, 190], "transparency": 60}
purge {"dry_run": true}
```

- `type {category, name, …}` creates the type or changes it everywhere it's used. Keys by category: `thickness` (wall, floor, roof,
  ceiling, with `layers: [{function, material, thickness, variable?}]`); `width`, `height`, `sill`, `operation` (door, window);
  `width`, `depth`, `round`, `material`, `profile`, `shape`, `web`, `flange`, `radius` (columns, footings, runs); `height`,
  `spacing` (railing); `floor`, `floor_offset`, `ceiling`, `ceiling_offset`, `colour` (room).
- `rename_type {category?|family?, type, name}`, `delete_type {category?|family?, type?}`: refused while used.
- `material {name, color, transparency, cut, surface, texture, rename?, delete?}`.
- `purge {kinds?, dry_run?}`.

Related: [[Walls]], [[Floors]], [[Components and Families]].
