# Structure

The Structure tools model the load-bearing frame: **structural columns**, **beams**, **isolated footings**, **wall footings**
and **structural floors**. They follow Revit's Structure tab. Beams and wall footings are **runs**: a straight element from one
point to another with a cross-section.

**On this page:** [Structural column](#structural-column) · [Beam](#beam) · [Footings](#footings) · [Structural floor](#structural-floor) ·
[Steel sections](#steel-sections) · [For agents](#for-agents)

---

## Structural column

Works like a column ([[Columns]]) but is in its own category, with its own types (a material and a size): *Concrete 300 x 300*,
*Concrete 200 x 500*, *Concrete Round 400*. On the **Structure** tab it is the **Column** tool (shortcut **CL**). Set its
height in the Options Bar; Properties holds its offsets.

## Beam

<img src="images/icons/beam.png" width="32" height="32" alt="Beam icon">

A beam is a run with a **section** (width across, depth deep, or round) of a material.

1. Click **Beam** (Structure tab, shortcut **BM**).
2. Pick its type: *Beam 150 x 400*, *Beam 200 x 500* or *Steel Tube 150* to start.
3. Set **Justification** in the Options Bar: the line you click along, **top**, **centre** or **bottom**, and its **height
   over the level**.
4. Click the start, then the end. With **Chain** on, each further click is another beam.

The tool sketches the beam and shows its **length** before you click. A beam can slope up to **75°**: give its two ends
different heights in Properties (**Start Level Offset**, **End Level Offset**). A beam seen under, over or through the plan is
picked by its centre line. Properties also holds **Z Justification** and **System** (a named group, for example *Roof frame*).
**Edit Type** changes its section.

![A structural frame in 3D](https://raw.githubusercontent.com/IPedrax/BIMCraft/main/docs/images/structure-3d.png)

## Footings

- **Isolated footing (FI):** a pad under a column. Click where it stands. The Options Bar sets its **thickness** (400 mm) and
  where its top is (at the level by default, so it hangs below).
- **Wall footing (FW):** a continuous footing under a wall, drawn like a beam: two clicks, or a chain.

## Structural floor

A structural floor is the **Floor** tool with **Structural** ticked ([[Floors]]). Reinforcement can be added to it
([[Reinforcement]]).

## Steel sections

Beam and structural-column types support **I/H, U, L, T** (turned for an inverted T), **RHS** and **CHS** sections, with an
**IPE / HEA / HEB** catalogue. Schedules list the section area and steel mass, and IFC carries matching profiles and
quantities. See `docs/areas/structure-and-mep.md#steel-sections` in the repository for the exact list.

### In pictures

**The Structure tools: the Tools palette (BIMCraft look) and the ribbon (Rev look)**

| Tools palette | Ribbon |
|---|---|
| ![The Structure tools: the Tools palette (BIMCraft look) and the ribbon (Rev look)](images/palette-structure.png) | ![The Structure tools: the Tools palette (BIMCraft look) and the ribbon (Rev look)](images/ribbon-structure.png) |

![Columns, footings, beams and a structural floor](images/structure-3d.png)

---

## For agents

### `structural_column` (CL)

Same params as `column` ([[Columns]]); `type` is a structural-column type (`Concrete 300 x 300`, `Concrete 200 x 500`,
`Concrete Round 400`).

### `beam` (BM)

| Param | Type | Default | Meaning |
|---|---|---|---|
| `points` | `[[x,y], …]` | required | One beam per segment. |
| `closed` | bool | `false` | Joins last to first. |
| `type` | string | first beam type | `Beam 150 x 400`, `Beam 200 x 500`, `Steel Tube 150`. |
| `level` | name or id | lowest | |
| `offset` | mm | `0` | Height of the **justify line** over the level at its start (so by default it hangs below). |
| `end_offset` | mm | same as `offset` | At its end (single segment only). Slopes up to 75°. |
| `justify` | `top`\|`centre`\|`bottom` | `top` | |
| `system` | string | — | A named system. |

```text
structural_column {"at": [0, 0]}
structural_column {"at": [4000, 0], "type": "Concrete Round 400", "height": 2800}
beam {"points": [[0,0],[4000,0]], "type": "Beam 200 x 500", "justify": "top", "offset": 2900}
beam {"points": [[4000,0],[4000,6000]], "type": "Beam 150 x 400", "offset": 2900, "end_offset": 3100}
beam {"points": [[0,6000],[4000,6000],[4000,8000]], "type": "Steel Tube 150", "system": "Roof frame"}
```

Returns `{"ids": [...]}`.

### `footing` (FI) and `strip_footing` (FW)

```text
footing {"at": [0, 0], "type": "Footing 1200 x 1200", "thickness": 500}
strip_footing {"points": [[0,0],[0,6000]], "type": "Strip 600 x 300"}
floor {"boundary": [[0,0],[6000,0],[6000,6000],[0,6000]], "structural": true}
```

`footing {at, type?, thickness?(400), offset?(0), angle?, level?}`; `strip_footing {points, closed?, type?, level?, offset?, system?}`.

### Notes

- Types: `type {category: "beam"|"structural_column"|"footing"|"stripfooting", …}` ([[Types and Materials]]).
- IFC: `IfcBeam`, `IfcColumn`, `IfcFooting`, with material profile sets and `Qto_*BaseQuantities` ([[IFC]]).
- Related: [[Reinforcement]], [[Floors]], [[Schedules]].
