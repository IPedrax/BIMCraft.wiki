# Levels and Grids

**Levels** are the floor heights of a building. **Grids** are the labelled lines you set columns and walls out on. Both are
*datums*: reference elements that the rest of the model is built from. Make them first.

**On this page:** [Level](#level) · [Grid](#grid) · [For agents](#for-agents)

---

## Level

<img src="images/icons/level.png" width="32" height="32" alt="Level icon">

### What it is

A level is a named height, such as **Level 1** at 0 mm or **Roof** at 6000 mm. Walls, floors, rooms, columns and furniture
all *stand on* a level. Every level has its own **floor plan** and **ceiling plan**, listed in the Project Browser.

A new project starts with two levels: **Level 1** at 0 mm and **Level 2** at 3000 mm. (In a Portuguese project they're
*Nível 1* and *Nível 2*, and so on in each project language.)

### When to use it

- Add a level for each storey, for the roof, for a mezzanine, or for a foundation below ground (a negative height).
- Use levels to set how high things go: a wall normally rises from its level **up to the next level**.

### How to use it

1. On the **Architecture** tab, click **Level** (shortcut **LL**).
2. In the **Options Bar**, type the level's **elevation** (its height above zero), for example `6000`.
3. Click in the view to place it.

The new level gets the next name in the series (Level 3, Level 4…). Its floor plan and ceiling plan appear in the Project
Browser right away.

**To rename a level or change its height:** select it (in a section, an elevation or the 3D view), then change **Name** or
**Elevation** in **Properties**. Or select its plan in the Project Browser, where the plan's name is the level's.

### Options

| Option | What it does |
|---|---|
| **Elevation** | The level's height above zero, in the project's units. Negative is below zero. |
| **Name** | What the level is called. Its plans take the same name. |
| **Extent** | How far the level's plane stretches in plan. By default it covers the whole model and a metre more. Sections, elevations and the 3D view draw the level only over its extent. Drag its ends (in a section) or its edge grips (in 3D) to change it. |
| **Elevation base** | Whether the level head shows its height from the Project Base Point (the default) or from the Survey Point (shared coordinates). See [[Project Settings]]. |
| **Computation Height** | The height (1200 mm unless changed) at which rooms on this level look for their walls. See [[Rooms]]. |

### Good to know

- **In sections and elevations**, a level is a line with its name and height at the end. **In 3D** its plane is outlined, and
  you can click it to select it.
- **Each level is also a floor plan.** The plan's view range (where it cuts the building) and crop are in the plan's
  Properties: see [[Floor Plans]].
- **Walls follow levels.** A wall that rises "up to Level 2" grows or shrinks when you change Level 2's height.

### If something goes wrong

| Message or problem | What to do |
|---|---|
| A wall becomes too short or is refused after you lower a level | A wall's top must stay above its base. Raise the level again, or give the walls an unconnected height. |
| You can't see the level in a section | The section may lie outside the level's extent. Drag the level's ends, or select it and widen its extent. |

---

## Grid

<img src="images/icons/grid.png" width="32" height="32" alt="Grid icon">

### What it is

A grid is a straight reference line with a bubble at each end holding its name. Grids name themselves in order: **1, 2,
3…** if the first is named with a number, or **A, B, C…** if it's named with a letter. Columns, walls and dimensions snap to
grids.

![Grid bubbles on a plan](images/grids.png)

### When to use it

To set out a structural grid before placing columns and walls, and to give everyone on the project a shared way to say
where things are ("the column at B-3").

### How to use it

1. On the **Architecture** tab, click **Grid** (shortcut **GR**).
2. Click the grid's start, then its end.
3. Keep clicking pairs of points for more grids. Each takes the next name.
4. Press **Esc** to stop.

**Letters instead of numbers:** draw the first grid of the other direction, select it, and type **A** as its **Name** in
Properties. The next grid drawn after it will be **B**.

### Options

| Option | What it does |
|---|---|
| **Name** | The label in its bubbles. The next grid continues the series: after 3 comes 4, after C comes D. |

### Good to know

- Grids show in every plan, and in sections and elevations they cross.
- Where two grids cross, a point snaps to the crossing. Walls and columns also snap to a grid's line.
- Dimensions can measure between grids, so you can lock the spacing of a grid with a locked dimension (see [[Dimensions]]).
- Move, copy, rotate and mirror work on grids like on any other element (see [[Modify Tools]]).

---

## For agents

### `level` — Level (LL, Architecture > Level)

Adds a level. Its floor plan and ceiling plan are made with it.

| Param | Type | Default | Meaning |
|---|---|---|---|
| `elevation` | number (mm) | required | Height above the internal origin. Negative is allowed. |
| `name` | string | a numbered name (*Level 3*, *Level 4*…, in the project's language) | Must be unique among levels. |
| `extent` | `[[x,y],[x,y]]` | the model's extent plus 1 m | South-west then north-east corner of the level's plane in plan. |
| `elevation_base` | `base` \| `survey` | `base` | What the level head measures from: the Project Base Point or the Survey Point. |

```text
level {"elevation": 6000, "name": "Roof"}
level {"elevation": -1500, "name": "Foundation"}
level {"elevation": 9000, "extent": [[-2000,-2000],[12000,10000]]}
```

Returns `{"id": <level id>, "name": "<name>"}`.

**Changing a level** with `modify`. A plan's view range is a field of the level, merged (the other values stay):

```text
@top = level {"elevation": 12000, "name": "Top"}
modify {"id": "@top", "elevation": 12500}
modify {"id": "@top", "name": "Parapet"}
modify {"id": "@top", "computation_height": 1000}
modify {"id": "@top", "view_range": {"cut": 1500}}
```

`modify` returns the element as `elements` shows it (`elevation`, `computation_height`, `view_range`, …).

**Referring to levels:** commands that take `level`, `top_level` or similar accept the level's **name or id**. Read the
names from `inspect` (`levels: [{id, name, elevation}]`): they follow the project's language.

**Checks:** a wall's top must stay above its base, so changing a level's elevation can be refused when walls run up to it.

### `grid` — Grid (GR, Architecture > Grid)

| Param | Type | Default | Meaning |
|---|---|---|---|
| `start` | `[x,y]` (mm) | required | One end. |
| `end` | `[x,y]` (mm) | required | The other end. |
| `name` | string | follows the last grid: `1`, `2`… or `A`, `B`… | The bubble's label. |

```text
grid {"start": [0, -1000], "end": [0, 7000]}
grid {"start": [8000, -1000], "end": [8000, 7000]}
grid {"start": [-1000, 0], "end": [9000, 0], "name": "A"}
grid {"start": [-1000, 6000], "end": [9000, 6000]}
```

The first two are named `1` and `2`; the last is `B`, following `A`. Returns `{"id": …, "name": "…"}`.

**Related:** `move`, `copy`, `rotate`, `mirror`, `delete` ([[Modify Tools]]); `dimension` between grids ([[Dimensions]]);
`structural_column` and `column` snap to grid crossings in the desktop ([[Structure]], [[Columns]]).
