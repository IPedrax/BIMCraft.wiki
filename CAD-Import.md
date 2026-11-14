# CAD Import

Bring in a **DXF** or **DWG** drawing, as Revit's Import CAD and Link CAD do. It is drawn **under the model** in plans.

---

## Using it

**Insert > Import CAD** (or **Link CAD**): pick the file. A DXF of any version (ASCII) is read from the public DXF reference; a **DWG** (2000
to 2018) is read as DXF by a separate bridge (acadrust, MPL-2.0) in a process of its own.

| Option | What it does |
|---|---|
| **Units** | Auto (what the file says, else mm), mm, cm, m, in, ft, or a scale. |
| **Position** | **Centre** (the drawing's middle on the point), **Origin**, or **Shared** (where its map coordinates put it). |
| **Layers** | The ones the file has on (default), all, or a list. |
| **Colours** | Kept, inverted or black. |
| **Level / view** | Every plan of a level, or one plan only. |

It keeps layers' colours, line weights and linetypes, text and solid hatches. **CAD Layers** turns layers on and off per view.
**Query** tells you what lies nearest a point: kind, layer, colour, linetype and weight. A **linked** drawing is read again with
**Reload CAD**. Only a few kinds of entity are left out, and the import says which.

### In pictures

**The Insert tools: the Tools palette (BIMCraft look) and the ribbon (Rev look)**

| Tools palette | Ribbon |
|---|---|
| ![The Insert tools: the Tools palette (BIMCraft look) and the ribbon (Rev look)](images/palette-insert.png) | ![The Insert tools: the Tools palette (BIMCraft look) and the ribbon (Rev look)](images/ribbon-insert.png) |

---

## For agents

```text
@cad = import_cad {"path": "plot.dxf", "units": "m", "link": true}
cad_query {"id": "@cad", "at": [100, 100]}
reload_cad {"cad": "plot"}
```

- `import_cad {path | cad, name?, level?, view?, at?, position?, acquire?, units?, scale?, angle?, layers?, colors?, link?}` returns
  `{cad, id, entities, extents, layers, left_out, scale, source, unit}`.
- `cad_layers {id, hide?, show?, view?}`, `reload_cad {cad}`, `cad_query {id, at, reach?}`.

Export to **DXF** (stable) and **DWG** (experimental) is in `export` ([[Projects and Files]]). Related: [[Projects and Files]], [[Linked Models]].
