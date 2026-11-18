# Curtain Walls

A **curtain wall** is a wall made of glass and frames hung on a grid: a shopfront, a glazed façade, a strip of windows that
runs storey after storey. In BIMCraft a curtain wall is an ordinary **wall** whose **type holds a pattern**. The pattern says
how the wall is divided into **cells**, which **panel** fills each cell (glass, a solid spandrel, or nothing), and which
**mullion** (the frame bar) runs along each edge. Draw the wall and the pattern fills it, however long or tall it is.

Because it is a wall, everything that works with walls works with a curtain wall: rooms, joins, tags, schedules, filters,
Move, Copy and Mirror.

**On this page:** [Draw a curtain wall](#draw-a-curtain-wall) · [Edit Pattern](#edit-pattern) · [Fit and justification](#fit-and-justification) ·
[Panels and mullions](#panels-and-mullions) · [One part of one wall](#one-part-of-one-wall) · [Grids and segments](#grids-and-segments) ·
[Corners and joins](#corners-and-joins) · [Seeing and scheduling the parts](#seeing-and-scheduling-the-parts) ·
[Good to know](#good-to-know) · [For agents](#for-agents)

---

## Draw a curtain wall

1. Open a plan.
2. **Architecture > Build ▾ > Curtain Wall** (also in the Tools palette). It is the **Wall** tool with the first curtain wall
   type chosen; the Wall tool's Type Selector lists the same types.
3. In the **Options Bar**, pick the **Location Line**: the **exterior face** or the **interior face** (a curtain wall has no
   core, so only its faces can be its line). Set the base and top as for any wall.
4. Click the start and the end of each wall, as with the Wall tool. **Esc** ends the chain.

The wall's **thickness** comes from the panels and mullions its pattern uses. You never type it.

![A curtain wall in 3D: a shopfront pattern of glass and spandrels](images/curtain-3d.png)

## Edit Pattern

Select the wall, **Edit Type**, and next to **Layout** click **Edit…**. The **Edit Pattern** window shows **one module** of the
pattern to scale.

![Edit Pattern: segments each way, fit, justification, and one module drawn to scale](images/dlg-curtain-pattern.png)

| In the window | What it does |
|---|---|
| **Columns** and **Rows** | The segments of one module, along the wall and up it. **Add Column** and **Add Row** add a segment; type each size. The module repeats as far as the wall goes. |
| **Fit** | How the pattern fills a wall of any length or height (see below). |
| **Justification** | Where the pattern is laid from (see below). |
| **Borders** | The mullions round the wall's edges: left, right, bottom and top. Each may be none. |
| **Restart pattern at levels crossing** | Starts the rows again at each level the wall passes, so there is always a grid line on the floor. |
| **The module** | Click a **panel** or a **mullion**, **Shift**+click to add more, and pick its **type**, **none**, or how a mullion **joins** (Butt or Mitre). |

Click **OK**: every wall of that type changes. **Duplicate…** in Type Properties makes a new type with the same pattern.

![Type Properties of a curtain wall: Layout and its Edit… button, and a thickness that can't be typed](images/edit-type-curtain-wall.png)

## Fit and justification

Walls are rarely an exact number of modules long. **Fit** says what happens to the rest:

| Fit | What it does |
|---|---|
| **Last Grid Flexible** (the default) | The wall keeps the length you drew; the last segment takes what is left. |
| **Fixed Grid** | The wall snaps to a whole number of segments while you draw it, and its end grip snaps the same way. Background grid snapping stays out of the way. A height set directly snaps too; a height set by a top level can't, so the top row takes up the difference. |
| **Fit Evenly** | Nothing is cut: the wall takes the whole number of modules nearest its length, and each is stretched or shrunk a little to fill it. |

**Justification** (for columns and rows separately) says where the pattern is laid from: **Start**, **Centre** (whole modules
centred), **Centre Line** (a grid line on the middle) or **End**. What is left over goes at the other end.

### When the last segment is too small

A segment too small to hold a panel gets **no panel**, never a sliver. When a change you finish leaves a wall like that, BIMCraft
says *"Due to the defined wall length the last grid segment draws a malformed panel"* and offers:

- **Remove last interior grid:** the short segment joins its neighbour; the wall keeps its length.
- **I will fix it myself:** the wall stays as it is. Stretch it, or change the pattern, and the panel comes back by itself once
  the gap can hold one.

## Panels and mullions

Panels and mullions have **types** of their own, listed in the **Project Browser** under **Families > Curtain Panels** and
**Families > Mullions**. Right-click one and **Edit Type**.

| Family | Starter types | Its settings |
|---|---|---|
| **Generic Panel** | **Glazed**, **Spandrel** | Thickness, material, and its offset toward the exterior. |
| **Rectangular Mullion** | **50 x 150** | Width (along the face), depth (across it), material, and its X and Y offsets from its centre. |
| **Corner Mullion** | **50 x 150 45°**, **150 x 150** | As a mullion, plus a rotation and **Auto Rotation**. |

- A **mullion** sits on its grid line, moved by its offsets.
- A **panel** sits in its cell, cut back where it meets a mullion in depth. A panel in front of the mullions is not cut
  (structural glazing). With no mullion between them, panels meet with no gap.
- Glass is see-through in 3D and in sections.

## One part of one wall

To change one panel or one mullion of one wall (not the whole type):

1. Hover over the curtain wall and press **Tab**. Each Tab steps through what is under the cursor: the corner mullion there,
   each mullion (followed by its grid line), the panel's cell, and back to the whole wall. This works in plans, sections,
   elevations and the 3D view. What Tab would pick next is marked in dark blue.
2. With a part picked, **Properties** shows its type. Pick another, or **As in the Pattern** to put it back.
3. **Delete** takes away the picked part only, never the wall.

Right-click a mullion: **Select Along Grid** picks every mullion on its line, to retype or delete them in one step.

### Replace a panel with a wall

Pick a panel (Tab), then **Replace with Wall** in Properties (or **PW**). A real wall of a plain type takes the panel's place. It
stays fitted to its cell whatever happens to the curtain wall, and it **hosts doors and windows**: this is how you put a door in a
curtain wall. Delete that wall to have the panel back.

## Grids and segments

With one curtain wall selected, the **Modify** tab shows a **Curtain Grid** panel:

| Tool | Shortcut | What it does |
|---|---|---|
| **Add Vertical Grid** / **Add Horizontal Grid** | **CG** | Hover over the wall to see where the line goes; each click adds one; **Esc** ends. A plan can add only vertical lines (it can't say how high). |
| **Add/Remove Segments** | **AS** | In a section, an elevation or the 3D view: hover to light the nearest inner edge of a cell, click to take it off (the two cells become one panel) or put it back. |

A line the pattern puts there is an **Auto** grid; one you add or move is **Manual**, and stays where it is when the pattern
changes. Tab to a grid line: Properties shows **Grid Kind** with a button to change it, **Move** moves it along the wall, and
**Delete** takes a manual one off.

Merged panels are always **rectangles**: a merge that would make any other shape is refused.

## Corners and joins

- **Where mullions cross**, the bigger one (deeper, then wider) runs through and the other stops at its faces. The pattern says
  which runs through where they are the same size.
- A mullion can ask for a **Mitre**. It is made only at a real corner of the pattern, between two bars of the same size;
  anywhere else it stays a butt joint.
- Where **two curtain walls meet at a corner**, a **corner mullion** stands there (the type the pattern names). Both walls lose
  their border there, and their glass stops square against it. The horizontal mullions of the two walls meet in a mitre round
  the corner.
- A **plain wall** that meets a curtain wall stops square at its face.

## Seeing and scheduling the parts

- **Visibility/Graphics:** **Curtain Panels** and **Mullions** are subcategories of **Walls**. Hide them, or change their colour,
  lines and transparency, apart from the wall.
- **Object Styles** has a row for each, which plans draw them in.
- **Schedules:** make a schedule of **Curtain Panels** or **Mullions**: a row for each part, with its type, sizes, area or length,
  and the wall it is in. Grouped by type and size, it counts identical parts.
- **IFC:** a curtain wall goes out as an `IfcCurtainWall` with its mullions as `IfcMember` and its panels as `IfcPlate`.

### In pictures

![A curtain wall in plan](images/curtain-plan.png)

*A curtain wall in plan: the mullions cut, the glass between them.*

## Good to know

- **Fast with big façades:** panels and mullions are worked out from the pattern, never stored one by one, and identical parts
  are drawn once. A façade of 20,000 parts costs little.
- Not yet possible: **curved** curtain walls, curtain walls **attached** to a roof or floor, curtain walls **by face**, and doors or
  windows placed straight into a curtain wall (replace a panel with a wall instead).

### If something goes wrong

| Message or problem | What to do |
|---|---|
| *Due to the defined wall length the last grid segment draws a malformed panel* | **Remove last interior grid**, or stretch the wall, or change the pattern. |
| A door won't go into the curtain wall | Tab to a panel, **Replace with Wall**, then put the door in that wall. |
| The wall's length changed when I drew it | Its pattern is **Fixed Grid**: it snaps to whole segments. Change Fit to Last Grid Flexible to keep any length. |
| The location line can't be the centre | A curtain wall's line is its exterior or interior face only. |

---

## For agents

A curtain wall is a `wall` of a type with `curtain`. Make the type with `type`, draw it with `wall`.

```text
type {"category": "wall", "name": "Storefront", "curtain": {"columns": {"segments": [1200, 600], "fit": "flexible", "justify": "start"}, "rows": {"segments": [900, 2600]}, "panel": "Glazed", "mullion": "50 x 150"}}
@w = wall {"points": [[0, 0], [9000, 0]], "type": "Storefront", "height": 7000}
curtain_parts {"wall": "@w.ids.0"}
curtain_part {"wall": "@w.ids.0", "part": "panel", "column": 0, "row": 0, "type": "Spandrel"}
curtain_grid {"wall": "@w.ids.0", "way": "vertical", "at": 4500}
curtain_segment {"wall": "@w.ids.0", "part": "vertical", "column": 1, "row": 1}
curtain_panel_wall {"wall": "@w.ids.0", "column": 2, "row": 0, "type": "Generic - 200mm"}
```

### The pattern (`type {curtain: {...}}`)

| Field | Type | Meaning |
|---|---|---|
| `columns`, `rows` | `{segments: [mm…], fit?, justify?}` | One module's segments along and up the wall. `fit`: `flexible` (default), `fixed`, `evenly`. `justify`: `start` (default), `centre`, `centre-line`, `end`. |
| `panel`, `mullion` | type name or `null` | Fill every cell and edge not given otherwise; `null` means none. |
| `panels` | rows of names or `null` | `panels[row][column]`: the panel in each cell. |
| `vertical`, `horizontal` | rows of `{type, join?}` or `null` | The mullion along the line at that column's start (vertical) or that row's bottom (horizontal). `join`: `butt` (default) or `mitre`. |
| `borders` | `{left?, right?, bottom?, top?}` | Each `{type, join?}` or null. |
| `continuous` | `vertical` \| `horizontal` | Which runs through where two mullions of one size cross. |
| `corner` | type name or null | The corner mullion where a wall of this type meets another curtain wall. |
| `anchor_rows` | bool | Restart the rows at each level the wall passes. |
| `min_panel` | mm | A cell leaving no more than this gets no panel. |

A curtain type's `thickness` is never given: it is what its panels and mullions reach. Panel types: `type {category:
"curtainpanel", name, thickness, material, offset}`. Mullion types: `type {category: "mullion", name, width, depth, material,
offset_x, offset_y}`; corner mullions (`cornermullion`) add `rotation` and `auto_rotation`.

With a **Fixed Grid**, `wall` moves each end to a whole number of segments and says so in `adjusted`. A wall left with a malformed
last segment has a `warning` in the reply; `modify {id, curtain: {absorb_columns: true}}` (or `absorb_rows`) removes the last
interior grid.

### Commands

| Command | Shortcut | Params |
|---|---|---|
| `curtain_parts` | | `{wall}` → its parts (part, column, row, type, size, centre, turn), `grids` (way, line, at, kind: auto\|manual), `edits`, the `walls` in its cells and the segments `removed`. |
| `curtain_part` | | `{wall, part: panel\|vertical\|horizontal\|corner, column, row \| parts: [{part, column, row}…], type: name\|null \| reset: true}`: another type for one part or several, none, or back to the pattern. A `corner` is at column 0 (start) or 1 (end), row 0. Returns the edit's `id`. |
| `curtain_grid` | CG | `{wall, way: vertical\|horizontal, at}` adds a manual grid line `at` mm from the start or base; `{wall, line, at}` moves one; `{wall, line, reset: true}` takes a manual one off or puts a moved one back. Returns `line`, `id`, `guid`. |
| `curtain_segment` | AS | `{wall, parts: [{part: vertical\|horizontal, column, row}…] \| part, column, row, restore?}` takes segments of grid lines off (the cells either side merge into one panel); `restore` puts the whole line back. A merge must be a rectangle. Returns `removed`. |
| `curtain_panel_wall` | PW | `{wall, column, row, type?}` a real wall of a plain type in place of a panel; it hosts doors and windows. Returns its `id`. |

An unedited part has **no id of its own**: it is named by its wall and its column and row (its address). Only an edited part,
a manual grid or a panel's wall has an id and a GUID. Schedules list parts under the categories `curtainpanel` and `mullion`.

Refused for now: a curved curtain wall, an attached top or base, a location line other than `exterior-finish` or
`interior-finish`, a wall by face, a door or window hosted straight in one.

Related: [[Walls]], [[Doors and Windows]], [[Schedules]], [[Visibility and Graphics]], [[IFC]].
