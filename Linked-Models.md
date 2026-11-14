# Linked Models

**Link Model (LK)** shows another project (a BIMCraft file or an IFC) as a **reference** in this one, as Revit's Link Revit does.
Use it to draw the electrical wiring or plumbing over an architect's model.

---

## Using it

**Manage > Link Model:** pick the file. What it builds (walls, floors, roofs, ceilings, columns, beams, stairs, railings, pipes and
the other runs, components, masses) is drawn **halftone** in plans, ceiling plans, sections and 3D, and **snaps** pick it up. It
**can't be selected or edited**, and schedules, checks and IFC export never see it. The Project Browser lists linked models.

**Position.** It stands with its origin at a point (default 0, 0), turned by an **angle**, with its levels at their own elevations.
Or place it **by base point** (its Project Base Point on this one's) or **by shared coordinates** (where its location says). **Reload
Links** reads the files again if they changed on disk. A relative path is relative to this project's file.

### In pictures

**The Insert tools: the Tools palette (BIMCraft look) and the ribbon (Rev look)**

| Tools palette | Ribbon |
|---|---|
| ![The Insert tools: the Tools palette (BIMCraft look) and the ribbon (Rev look)](images/palette-insert.png) | ![The Insert tools: the Tools palette (BIMCraft look) and the ribbon (Rev look)](images/ribbon-insert.png) |

---

## For agents

```text
link {"path": "house.ifc", "name": "Architect model", "at": [20000, 0], "angle": 90}
reload {}
```

`link {path, name?, at?, angle?, by?: manual|base|shared, location?}` returns `{id, name, at, angle, elements, raised}`;
`reload {id?}` returns `reloaded` and `failed`. Related: [[Projects and Files]], [[Project Settings]].
