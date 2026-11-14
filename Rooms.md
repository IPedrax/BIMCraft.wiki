# Rooms

A **room** is the space inside walls, with a name, a number, an area, a perimeter and a volume. Rooms find their own edges
from the walls around them, and they keep up when walls move. They give you room tags, room schedules, floor areas, and the
spaces in an IFC file.

**On this page:** [Room](#room) · [Room Separator](#room-separator) · [Measuring areas](#measuring-areas) ·
[Changing a room](#changing-a-room) · [For agents](#for-agents)

---

## Room

<img src="images/icons/room.png" width="32" height="32" alt="Room icon">

### What it is

A room is placed at a **point** inside an area. BIMCraft finds the closed outline round that point, bounded by:

- **walls** and **columns** (while their *Room Bounding* is on) that the level's cut height reaches;
- **room separators** (see below);

and draws a tag with the room's name and area. If a wall moves, the room's outline and area follow.

Islands inside the room (a shaft, a free-standing core) are taken out of its area.

### How to use it

1. Open a floor plan.
2. Click **Room** (Architecture tab, shortcut **RM**).
3. Move the cursor inside a space enclosed by walls. The room's **outline and area** show before you click.
4. Click to place it. Keep clicking in other spaces; **Esc** to stop.
5. To name it, select the room and type a **Name** and **Number** in Properties.

### Options and Properties

| Property | What it does |
|---|---|
| **Name**, **Number** | The room's label. Numbers continue the series (1, 2, 3…). |
| **Level** | The level it's on. |
| **Upper Limit** | The level the room reaches up to. **Not Bounded** if none. |
| **Limit Offset** | How far above (negative: below) the upper limit. By default 300 mm **under** the level above. |
| **Base Offset** | How far above its level the room starts. |
| **Area**, **Perimeter** | Measured as set in [Measuring areas](#measuring-areas). Read-only. |
| **Unbounded Height** | Read-only: the room's height from the limits above. |
| **Volume (m³)** | Read-only: area times that height. |
| **Frozen** | Keeps the room's outline as it is, whatever the walls do. See below. |
| **Location** | The point the room was placed at. |

**A room type** can also make a floor and a ceiling for the room, and fill the room with a colour on plans: use **Edit Type**
on a selected room.

### Good to know

- **Rooms follow walls.** Move a wall and the area changes. To stop that, set **Frozen**. A frozen room keeps the outline it
  has, and BIMCraft never searches the walls for it again. This also makes projects with thousands of rooms faster. Only a
  room that is enclosed can be frozen.
- **Two rooms can't share the same space.** The first one placed keeps it; the second is marked **REDUNDANT**.
- **Not enclosed.** If you place a room where nothing closes it, it gets a small square outline and the tag says **NOT
  ENCLOSED**. Close the gap in the walls (or add a room separator) and it fixes itself.
- **Walls that rooms ignore.** Turn **Room Bounding** off on a low wall or a balustrade, so rooms run past it.
- **Cut height.** Rooms see walls where the level's **Computation Height** (1200 mm by default) cuts them.
- **IFC.** Rooms are written as IFC spaces with gross and net areas, height and volume.
- **Deleting a room** with its own floor or ceiling asks whether to delete them too.

### If something goes wrong

| Message or problem | What to do |
|---|---|
| The tag says *NOT ENCLOSED* | The walls don't close the space. Close the gap, or draw a room separator across it. |
| The tag says *REDUNDANT* | Another room already holds this space. Delete one, or move it. |
| The area doesn't match your drawing | Check the measuring setting (centre lines or finish faces). |

## Room Separator

<img src="images/icons/room-separator.png" width="32" height="32" alt="Room Separator icon">

A room separator is a line that **divides** rooms where there is no wall: a living room and its corridor in one open space.
It bounds rooms like a wall's centre line, and is nothing else: no solid, no cut, no area. It is drawn in plans only.

**To draw one:** click **Room Separator** beside the Room tool, click its start, and click each point along it. **Esc** to
finish. Then place a room in each side.

## Measuring areas

By default a room's area is measured to the **centre lines** of its walls. In many countries (Brazil's *área útil*, for
example) the area to the **finished faces** is what counts.

Choose in **Manage > Room Area Computation**: **at the wall centre** or **at the wall finish**. Rooms keep their points; only
the measured outline changes. IFC spaces carry **both** areas whichever you choose.

## Changing a room

Select the room (click its tag or inside it), then edit Properties. **Delete** removes it.

### In pictures

![The Room tool](images/tool-room.png)

*The Room tool.*

![A room selected](images/selected-room.png)

*A room selected.*

![A room type: its colour, floor and ceiling](images/edit-type-room.png)

*A room type: its colour, floor and ceiling.*

![Rooms with their names, numbers and areas](images/plan-annotated.png)

---

## For agents

### `room` — Room (RM, Architecture > Room)

| Param | Type | Default | Meaning |
|---|---|---|---|
| `point` | `[x,y]` (mm) | required | A point inside the space. |
| `level` | name or id | the lowest level | |
| `type` | string | the first room type | |
| `name` | string | — | |
| `number` | string | next in series | |
| `top_level` | name or id | the level above | The upper limit. `null`: Not Bounded. |
| `limit_offset` | number (mm) | `-300` (with a level above) | Over the upper limit. |
| `base_offset` | number (mm) | `0` | Over the room's level. |
| `frozen` | bool | `false` | Keeps the current boundary. Only enclosed rooms can freeze. |

With no level above, a room is Not Bounded and 2500 mm tall.

```text
wall {"points": [[0,0],[0,6000],[8000,6000],[8000,0]], "closed": true, "type": "Exterior - 300mm"}
wall {"points": [[4000,0],[4000,6000]], "type": "Interior - 100mm"}
@r = room {"point": [2000, 3000], "name": "Living"}
room {"point": [6000, 3000], "name": "Bedroom", "number": "2", "frozen": true}
modify {"id": "@r", "name": "Lounge"}
```

**Returns** `{"id": <room>, "number": "1", "area_m2": 24.0}`. If nothing encloses the point, or another room holds the space,
the room is placed **unbounded** (a 1000 mm square) and the reply has a `warning`.

`elements {"category": "room"}` also gives `perimeter_m`, `unbounded_height`, `volume_m3`.

### `room_separator`

| Param | Type | Default | Meaning |
|---|---|---|---|
| `points` | `[[x,y], …]` | required | One separation line per segment. |
| `level` | name or id | lowest | |
| `closed` | bool | `false` | Joins the last point to the first. |

```text
room_separator {"points": [[4000, 0], [4000, 2000]]}
```

Returns their ids.

### `room_area`

| Param | Type | Meaning |
|---|---|---|
| `at` | `centre` \| `finish` | Where areas, perimeters and IFC spaces are measured. |

```text
room_area {"at": "finish"}
```

### `room_finish`

`{id, part?: floor|ceiling, action: disconnect|regenerate}`: a room's own floor or ceiling, made by its room type
(`type {category: "room", floor, ceiling}`). While connected, its outline, level, type and offset are the room's;
`edit_boundary` and `modify` of those are refused. `disconnect` frees it as an ordinary floor or ceiling; `regenerate` makes
a new one.

### Rules

- Rooms are bounded by walls and columns with `room_bounding` true at the level's `computation_height` (1200 mm), and by
  room separators at any height.
- Two rooms can't share a space: the lower id keeps it; the other is unbounded, and `room` and `inspect` warn.
- `schedule {"category": "rooms"}` lists them ([[Schedules]]); IFC spaces carry `Qto_SpaceBaseQuantities` ([[IFC]]).
- Related: [[Walls]] (`room_bounding`), [[Ceilings]], [[Floors]].
