# Modify Tools

Move, copy, turn, mirror, align, trim, split, offset and delete what you have selected. Joined walls stretch to stay joined,
and doors and windows go with their walls.

**On this page:** [Move and Copy](#move-and-copy) · [Rotate and Mirror](#rotate-and-mirror) · [Align](#align) · [Trim, Extend, Split, Offset](#trim-extend-split-offset) ·
[Match Properties](#match-properties) · [Pin](#pin) · [Delete](#delete) · [For agents](#for-agents)

---

## Move and Copy

**Drag** a selected element, or use **Move (MV)** or **Copy (CO)**: click a **base point**, then where it goes. A joined wall's
neighbours **stretch** so they stay joined, and rooms follow. **Constrain** keeps a move square; **Multiple** keeps copying.
Copying a wall copies its doors and windows.

## Rotate and Mirror

- **Rotate (RO):** turns the selection about its middle. Click the angle's start, then its end, or type an angle in the Options
  Bar. **Place Centre** moves the centre.
- **Mirror - Pick Axis (MM):** mirrors across a wall or grid you click. **Mirror - Draw Axis (DM):** across a line you draw. **Copy**
  is on by default. A mirrored wall runs back the other way (its exterior mirrored), and a mirrored door opens the other way.

## Align

<img src="images/icons/align.png" width="32" height="32" alt="Align icon">

**Align (AL):** hover to highlight an edge or centre line, click the **reference**, then the **target** edge. It turns and moves
walls, columns, components, slabs, roofs, structural and MEP runs and detail geometry onto the reference in one undo step.
Doors and windows slide along their wall. **Lock** keeps them aligned afterwards (a padlock).

## Trim, Extend, Split, Offset

| Tool | Shortcut | How |
|---|---|---|
| **Trim/Extend to Corner** | TR | Click two walls on the parts to **keep**. They meet at their corner. |
| **Trim/Extend Single Element** | | Click the boundary, then the line to trim or extend. |
| **Split Element** | SL | Click a wall where to cut it. Its doors and windows go with their parts. |
| **Offset** | OF | Point at a wall or line; a copy goes to the cursor's side at the Options Bar's distance. |

## Match Properties

**Match Properties (MA):** click the element to copy **from**, then the elements to give its **type** to. Only elements of the
same category take it.

## Pin

**Pin (PN)** fixes elements where they are: Move, Rotate, Mirror, Align, Delete and the rest refuse them until you **Unpin
(UP)**.

## Delete

<img src="images/icons/delete.png" width="32" height="32" alt="Delete icon">

**Delete (DE)** or the Delete key. A wall takes its doors and windows (and their tags); a view takes its notes and spots;
dimensions lose what's deleted. Deleting a room asks whether to delete its own floor and ceiling too.

### In pictures

**The Modify tools: the Tools palette (BIMCraft look) and the ribbon (Rev look)**

| Tools palette | Ribbon |
|---|---|
| ![The Modify tools: the Tools palette (BIMCraft look) and the ribbon (Rev look)](images/palette-modify.png) | ![The Modify tools: the Tools palette (BIMCraft look) and the ribbon (Rev look)](images/ribbon-modify.png) |

---

## For agents

| Command | Params |
|---|---|
| `move` (MV) | `{ids, by: [dx, dy], end?: start\|end}`. `end` moves only that end of one wall or run. |
| `copy` (CO) | `{ids, by}`. Returns the copies' ids. |
| `rotate` (RO) | `{ids, about: [x,y], angle (degrees ccw), copy?}` |
| `mirror` (MM, DM) | `{ids, axis: [[x,y],[x,y]], copy?}` |
| `align` (AL) | `{id, reference: [[x,y],[x,y]], line: [[x,y],[x,y]], lock?, to?}` |
| `corner` (TR) | `{ids: [a, b], keep?: [[x,y],[x,y]]}`. Parallel walls are refused: *the walls are parallel: they never meet*. |
| `trim_extend` | `{boundary, ids, keep}` for detail lines. |
| `split` (SL) | `{id, at}`. `at` must be between the ends. |
| `offset` (OF) | `{id, distance, toward, copy?}` (detail lines). |
| `match_properties` (MA) | `{from, ids}`. Returns `{modified, skipped}`. |
| `pin`, `unpin` | `{ids}` |
| `delete` (DE) | `{ids, keep_finishes?}` |
| `wall_length` | `{id, value}` ([[Walls]]) |
| `modify` | `{id \| ids, …fields}`: change any field `elements` shows ([[Walls]]). |

```text
@w = wall {"points": [[0,0],[4000,0],[4000,3000]], "type": "Exterior - 300mm"}
@d = door {"at": [1000, 0]}
move {"ids": ["@w.ids.1"], "by": [500, 0]}
copy {"ids": ["@w.ids.0"], "by": [0, 5000]}
rotate {"ids": ["@w.ids.1"], "about": [4000, 0], "angle": 15, "copy": true}
mirror {"ids": ["@w.ids.0"], "axis": [[0, 1500], [4000, 1500]], "copy": true}
@a = wall {"points": [[10000,0],[14000,0]]}
@b = wall {"points": [[12000,-2000],[12000,3000]]}
corner {"ids": ["@a.ids.0", "@b.ids.0"], "keep": [[10000,0],[12000,2000]]}
split {"id": "@a.ids.0", "at": [11000, 0]}
match_properties {"from": "@w.ids.0", "ids": ["@b.ids.0"]}
pin {"ids": ["@b.ids.0"]}
unpin {"ids": ["@b.ids.0"]}
align {"id": "@b.ids.0", "reference": [[10000,0],[14000,0]], "line": [[12000,2000],[12000,3000]]}
delete {"ids": ["@d"]}
```

A pinned element is refused by every command that would move it, with a message saying so. Joined walls stretch automatically.
Related: [[Selecting]], [[Undo and Redo]], [[Lines and Curves]].
