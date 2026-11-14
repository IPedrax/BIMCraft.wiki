# Tags and Spot Elevations

**Tags** label elements in a view with a value of theirs (a door's mark, a room's name and area) and follow them. **Spot
elevations**, **spot slopes** and **spot coordinates** read heights, falls and map positions off the model.

**On this page:** [Tag by Category](#tag-by-category) · [Spot Elevation](#spot-elevation) · [Spot Slope](#spot-slope) · [Spot Coordinate](#spot-coordinate) · [For agents](#for-agents)

---

## <img src="images/icons/tag.png" width="22" height="22" alt=""> Tag by Category

**Annotate > Tag by Category (TG):** click any element that has a place in the plan: a door or window, a wall, a column, a
component, a floor, ceiling or roof, a room, a beam or pipe, a stair. It is tagged with its **type**; a door or window with its
**mark**; a room with its **name**. Choose another **label** (any field its schedule has: *Height*, *Area*, a project parameter)
in the Options Bar. **Tag All** tags every door and window on the level not tagged yet. A tag follows its element and is deleted
with it.

## <img src="images/icons/spot.png" width="22" height="22" alt=""> Spot Elevation

**Annotate > Spot Elevation (EL):** in a plan, click a floor, roof, stair or wall: it reads the **height of its top** there, and
follows it. In a section or elevation, click a **point** to mark its height. It reads from the **Project Base Point** (default)
or the **Survey Point** (shared coordinates).

## <img src="images/icons/spot-slope.png" width="22" height="22" alt=""> Spot Slope

Click a floor or roof in a plan: it shows how steeply the top **falls** there, in percent, with an arrow pointing **downhill**.

## <img src="images/icons/spot-coordinate.png" width="22" height="22" alt=""> Spot Coordinate

Click a point in a plan: it reads its **north, east and elevation** from the survey point (default), the base point, or the
internal origin, as its **spot coordinate type** says. See [[Project Settings]].

### In pictures

![Door tags, room tags and a spot elevation](images/plan-annotated.png)

---

## For agents

```text
@w = wall {"points": [[0,0],[0,6000],[8000,6000],[8000,0]], "closed": true, "type": "Exterior - 300mm"}
door {"at": [2000, 0]}
tag {}
tag {"ids": ["@w.ids.0"], "label": "Height"}
floor {}
spot {"at": [4000, 3000]}
```

| Command | Params |
|---|---|
| `tag` (TG) | `{ids?, label?, level?, category?, offset?: [dx,dy], leader?}`. With no ids, every door and window on the level not tagged yet (or of `category`). |
| `spot` (EL) | `{at: [x,y], view?, host?, origin?: base\|survey}` |
| `spot_slope` | `{at, view?, host?}` → `slope` (%) and `toward` (the way down). |
| `spot_coordinate` (PC) | `{at, view?, type?, origin?: base\|survey\|internal, host?, end?, leader?, shoulder?}` |
| `spot_coordinate_type` | `{name?, like?, rename?, delete?, …values}` |

Related: [[Dimensions]], [[Schedules]].
