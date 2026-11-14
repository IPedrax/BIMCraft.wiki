# Filled Regions and Fill Patterns

A **filled region** is a hatched or solid area drawn in one view. **Fill patterns** are the hatches: families of parallel
lines, which you can draw, load from a PAT file, or make from detail lines.

**On this page:** [Filled Region](#filled-region) · [Region types](#region-types) · [Fill patterns](#fill-patterns) · [For agents](#for-agents)

---

## Filled Region

**Annotate > Filled Region (FR)** or **Masking Region** starts a boundary sketch ([[Sketch Mode]]): draw loops (a loop inside
one is a hole). **Finish Edit Mode** makes it. A filled region draws **over the model and under annotation**. A **masking**
region covers the model. Sketches snap to visible model edges, detail lines and existing region boundaries.

## Region types

**Edit Type** opens **Type Properties**: duplicate and rename types, choose the **foreground** and **background** patterns and
**colours** separately, set **masking**, and check a combined preview. A type change updates every region using it. A project
starts with *Solid Black, Diagonal Up, Crosshatch, Sand, Brick* and *Masking*.

## Fill patterns

<img src="images/icons/fill-patterns.png" width="32" height="32" alt="Fill patterns icon">

**Manage > Fill Patterns.** A pattern is **drafting** (mm on paper, the same at any scale) or **model** (mm in the building). Each
line family has an **angle**, an **origin**, a **spacing**, a **shift** and optional **dashes**. No lines fills solid.

- **Import/Export** PAT files.
- **Make from lines:** draw detail lines, then pick them and the tile's corners. The rectangle is the tile the pattern repeats.

### In pictures

![Manage > Fill Patterns](images/dlg-fill-patterns.png)

*Manage > Fill Patterns.*

![A hatched and a brick filled region](images/annotation-shapes.png)

---

## For agents

```text
filled_region_type {"name": "Hatch", "foreground": "Diagonal Up", "foreground_color": "#336699"}
@r = filled_region {"sketch": [[[0,11000],[3000,11000]],[[3000,11000],[3000,12500]],[[3000,12500],[0,12500]],[[0,12500],[0,11000]]], "type": "Hatch"}
```

| Command | Params |
|---|---|
| `filled_region` (FR) | `{sketch: [lines], view?, type?, line_style?}`. Default type `Solid Black`; boundary line style `Thin Lines` (null: unseen). Edit with `edit_boundary`. Pattern via `pattern_origin`, `pattern_angle` in `modify`. |
| `filled_region_type` | `{name?, foreground?, foreground_color?, background?, background_color?, masking?, rename?, delete?}` |
| `fill_pattern` | `{name?, target?: drafting\|model, lines?: [{angle, spacing, origin?, shift?, dashes?}], rename?, delete?}` |
| `make_fill_pattern` | `{ids, from, to, name, target?}`: a pattern made of detail lines. |
| `import_fill_patterns`, `export_fill_patterns` | PAT files. |

Related: [[Detail Lines and Line Styles]], [[Sketch Mode]].
