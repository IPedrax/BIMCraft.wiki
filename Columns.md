# Columns

An **architectural column** is a vertical post: round or rectangular, standing on a level. Columns cut in plan with a solid
fill, take part in room boundaries, and snap like walls do. (For load-bearing columns with a material and reinforcement,
see the structural column on the [[Structure]] page.)

**On this page:** [Column](#column) · [For agents](#for-agents)

---

## Column

<img src="images/icons/column.png" width="32" height="32" alt="Column icon">

### How to use it

1. Click **Column** (Architecture tab, shortcut **CL**).
2. Pick a type in the **Type Selector**: *Rectangular 400 x 400* or *Round 300* to start.
3. In the **Options Bar**, set how high it goes: **up to a level**, or **Unconnected** with a height.
4. Move over the plan. Distances from the nearest wall or grid show before you click.
5. Click where the column stands. It snaps to wall ends, wall centre lines and grid crossings.
6. Keep clicking for more; **Esc** to finish.

### Options

| Option | What it does |
|---|---|
| **Type Selector** | Rectangular or round, and its size. **Edit Type** changes width and depth. |
| **Height** | Up to a level, or an unconnected height. |
| **Angle** (Properties) | Turns the column about its centre. |
| **Base Offset**, **Top Offset** | Raise or lower its base or top from its levels. |
| **Room Bounding** | On: rooms stop at the column. Off: rooms run past. |
| **Top is Attached / Base is Attached** | Follow a roof or floor, as a wall does. |

### Good to know

- **Temporary dimensions.** A selected column shows how far it stands from the nearest wall centre line or grid, east, north,
  west and south. Click a number and type a new distance to move it.
- **Snapping.** Walls snap to a column's centre, its corners and the middle of its edges (a round one's four quadrants), so a
  wall can start flush with a column's edge.
- **A free-standing column in a room** is an island: its area is taken out of the room's.
- Columns can be **aligned**, **moved**, **copied** and **rotated** like anything else: see [[Modify Tools]].

### In pictures

![The Column tool](images/tool-column.png)

*The Column tool.*

---

## For agents

### `column` — Column (CL, Architecture > Column)

| Param | Type | Default | Meaning |
|---|---|---|---|
| `at` | `[x,y]` (mm) | required | Its centre. |
| `type` | string | `Rectangular 400 x 400` | Or `Round 300`. |
| `angle` | number (degrees) | `0` | Its width runs along this direction. |
| `level` | name or id | lowest | |
| `top_level` | name or id | the next level | |
| `top_offset` | number (mm) | `0` | Over `top_level`. |
| `height` | number (mm) | — | Unconnected height. |
| `base_offset` | number (mm) | `0` | |
| `attach_top` / `attach_base` | id | — | A roof or floor to follow. |

```text
@c = column {"at": [0, 0]}
column {"at": [4000, 0], "type": "Round 300"}
column {"at": [8000, 0], "angle": 45, "height": 2700}
modify {"id": "@c", "room_bounding": false}
```

Returns `{"id": <column>}`. Dimension refs for columns: centre line (along or `across`), left or right face, start or end
cap ([[Dimensions]]).
