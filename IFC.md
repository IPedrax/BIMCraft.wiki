# IFC

**IFC** (Industry Foundation Classes, ISO 16739) is the open standard for exchanging building models. BIMCraft reads **IFC2x3
and IFC4** and writes **IFC4, IFC4.3 and IFC2x3**.

**On this page:** [Opening IFC](#opening-ifc) · [Exporting IFC](#exporting-ifc) · [What round-trips](#what-round-trips) · [Checks](#how-it-is-checked) · [For agents](#for-agents)

---

## Opening IFC

**File > Open** an `.ifc` file (up to 512 MiB; reading one takes about 12 to 14 times its size in memory; a file that can't fit is
refused before it's read). It comes in as a **new, unsaved project** with a note of what came in and what was left out.

What comes in: storeys, straight and curved **walls** with their doors and windows, **floors** (level or sloped) and **ceilings**
with holes, **rooms** (spaces), **columns**, **beams**, strip footings, **pipes, conduits, cable trays, wires**, stairs,
railings, roofs (slabs per slope, or a profile extruded), furniture as **components**, **reinforcing bars**, phases, parameters,
classification references, the georeference, and property sets. What BIMCraft has no element for (a cladding, a duct fitting, a
curtain wall's panels, terrain, a lift) comes in as a **generic component** that remembers its IFC class and goes back out as it.
A stand-in is used when an element's shape can't be read, with a note in `skipped` saying so. Walls that nearly meet are joined; a
model at map coordinates is moved near the origin.

## Exporting IFC

**File > Export > IFC**, or `save` to `.ifc`. It writes storeys, walls (swept from their plan outline, mitred at joins, or as
closed shells when attached to a roof), slabs, roofs, ceilings (coverings), spaces, columns, beams, footings, doors, windows,
pipes and the other runs (with their `IfcSystem`s), components (as the IFC class their family says), types with
`IfcRelDefinesByType`, **material layer sets** with colours, and **quantities** (`Qto_*BaseQuantities`: a wall's length, height,
side areas and volumes; a room's gross and net areas and volume). Every element's **GUID is its GlobalId**.

## What round-trips

Project parameters (typed: text, real, length, boolean), phases and design options (`BIMCraft_Phasing`), classification references,
the georeference (`IfcMapConversion` to an `IfcProjectedCRS`), grids, room colours, and reinforcement. A property set another
tool calls its own (`Phasing`, `Pset_BeamCommon`) is read as a value, never as BIMCraft's.

## How it is checked

The IFC4 export is checked with **IfcOpenShell** (no schema or EXPRESS rule errors on the sample), every element builds its
geometry, and volumes match hand calculations. Import is checked against it too.

---

## For agents

```text
wall {"points": [[0,0],[0,6000],[8000,6000],[8000,0]], "closed": true, "type": "Exterior - 300mm"}
door {"at": [2000, 0]}
floor {}
roof {}
save {"path": "house.ifc"}
open {"path": "house.ifc"}
```

- `open {path}` on an `.ifc` returns `elements` (by category), `generic` (components of classes with no element) and `skipped`
  (what was left out, and why).
- `save {path: "x.ifc"}` writes IFC4. `export {format: "ifc4"|"ifc4x3"|"ifc2x3", …}` picks the schema ([[Sheets]]: `export_formats` lists them).
- CLI: `bimcraft-cli convert building.ifc building.bimc`, `convert house.bimc house.ifc`, `info building.ifc`.
- `select_by_id` and `ids_of` map ids, GUIDs and IFC GlobalIds ([[Selecting]]).
- Validate with IfcOpenShell: `ifcopenshell.validate.validate(f, logger, express_rules=True)`, as the repository's CI does
  (`ci/validate_ifc.py`).

Related: [[Projects and Files]], [[Linked Models]].
