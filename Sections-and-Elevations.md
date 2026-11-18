# Sections and Elevations

A **section** cuts the building vertically along a line you draw. An **elevation** looks straight at one side. Both are views of
the model, always up to date.

**On this page:** [Section](#section) · [Elevation](#elevation) · [Working in them](#working-in-them) · [For agents](#for-agents)

---

## Section

<img src="images/icons/section.png" width="32" height="32" alt="Section icon">

1. **View > Section (CR)**.
2. Click the line's **start**, then its **end**.

It looks to the **left** of the line: drawn west to east, it looks **north**. Its mark shows in the plan (double-click it to
open the section). It cuts the model at the line and sees everything beyond it, or up to a **depth** you set.

## Elevation

<img src="images/icons/elevation.png" width="32" height="32" alt="Elevation icon">

**View > Elevation:** click beside the building. It looks at that side. A new project (and the sample) starts with North,
South, East and West. You can also place one square to a wall or an edge: it looks straight at that edge from the side you click.

![A section of the sample house](https://raw.githubusercontent.com/IPedrax/BIMCraft/main/docs/images/sample-section.png)

## Working in them

- **Open** them from the Project Browser or by double-clicking their marks.
- **Crop:** a section's crop grips move its sides, and its line with them. Uncropped, it shows all there is along its line.
- Click to **select** what they cut or see. Levels draw where they see their extent.
- **Scale, detail level, visibility** work as in plans ([[View Settings]], [[Visibility and Graphics]]).
- **Notes, spot elevations and dimensions** can be added in them; points run along the line from its start, and up.

### In pictures

![A section of the sample house in the window](images/view-section.png)

*A section of the sample house in the window.*

![A section through the house](images/section.png)

![The south elevation](images/elevation-south.png)

## Underlay

A section or an elevation can show another section, elevation or plan faintly under it, to trace from: **Properties > Underlay**,
or right-click a view in the Project Browser > **Show as Underlay**. See [[Floor Plans#underlay|Underlay]].

---

## For agents

```text
wall {"points": [[0,0],[0,6000],[8000,6000],[8000,0]], "closed": true, "type": "Exterior - 300mm"}
section {"start": [-2000, 3000], "end": [10000, 3000], "name": "Section A"}
elevation {"facing": "south", "name": "South view"}
crop {"view": "Section A", "region": [[0,0],[12000,4000]]}
```

- `section {start, end, depth?, name?}`.
- `elevation {on?, reference?, facing?: north|south|east|west, at?, start?, end?, depth?, name?}`: with `on` (a wall, line or
  any element with a straight edge) and `at`, it looks square at the nearest edge from `at`'s side.
- `crop {view, region}`: for a section, its bottom left and top right (along its line from its start, and up).
- `render {"view": "Section A", "path": "s.png"}` or a name like `South`.

Related: [[Floor Plans]], [[Sheets]].
