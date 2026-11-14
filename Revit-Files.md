# Revit Files

BIMCraft can **read** Autodesk Revit `.rvt` and `.rfa` files (release 2015 to 2027). It never writes them and never bundles
Autodesk content. To send a model to Revit, export **IFC**.

**On this page:** [Opening a Revit file](#opening-a-revit-file) · [What comes in](#what-comes-in) · [The fence](#the-fence) · [For agents](#for-agents)

---

## Opening a Revit file

**File > Open** a `.rvt`. It is read while the window says so, comes in as a **new unsaved project**, and a **Revit import report**
lists what came in and what was left out, and why.

## What comes in

Levels, walls, floors and ceilings, doors and windows, columns, rooms and roofs (flat ones by footprint, gables and sheds by
extrusion), plus pipes, ducts, framing and generic elements. Where an element can't be read whole, it comes in as a **stand-in**
(a box) and a note says what was not read; that is an approximation. Information read from a file (the last save's author and
path) is shown by `info` and never written into a project or an IFC file.

## The fence

Revit's format has **no public specification**. BIMCraft reads it with a reader of its own (`crates/rvt`), ported in part from
rvt-rs, kept separate from the core under [docs/rvt-provenance.md](https://github.com/IPedrax/BIMCraft/blob/main/docs/rvt-provenance.md).
It is licensed **Apache-2.0**, so a build that includes it is distributed under Apache-2.0 (a build with `--no-default-features`
is MIT OR Apache-2.0). Autodesk's families and templates are **never** copied.

---

## For agents

```sh
bimcraft-cli info building.rvt              # release, build, document GUID, levels, element counts by category
bimcraft-cli convert building.rvt building.ifc
bimcraft-cli run building.rvt --save building.bimc
```

`open {path: "x.rvt"}` over MCP imports it. `info` shows the release, last save, title, levels with elevations and the number of
elements in each built-in category. Do not attach Autodesk files to issues or pull requests. See [[IFC]] and [[Contributing]].
