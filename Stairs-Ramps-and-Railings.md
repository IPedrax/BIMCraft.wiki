# Stairs, Ramps and Railings

Stairs and ramps climb from one level to the next. Railings run down their sides, or along a path you draw.

**On this page:** [Stair](#stair) · [Ramp](#ramp) · [Railing](#railing) · [For agents](#for-agents)

---

## Stair

<img src="images/icons/stair.png" width="32" height="32" alt="Stair icon">

### What it is

A stair is made of **runs** (straight flights) and **landings** (flat platforms between runs). You say where it starts and
which way it goes, and BIMCraft works out the risers and treads so each riser is at most 180 mm and each tread is 280 mm deep.

### How to use it

1. Open the plan of the level the stair starts on.
2. Click **Stair** (Architecture tab).
3. In the **Options Bar** set the **width** (1000 mm by default) and whether to add **Railings**.
4. Click where the stair **starts** (the middle of its first riser).
5. Click where the run **ends**.
   - If the run reaches all the risers needed, the stair climbs to the **level above** in one run.
   - If it stops **short**, a **landing** follows. Click again to say which way the next run goes from it: **on** (straight),
     **left**, **right**, or **back** beside the last run.

In plan, the risers up to the cut line are drawn solid, the rest dashed, and the walk line is marked **UP** (or **DN** seen
from the level above).

### Options

Select the stair, then in Properties:

| Property | What it does |
|---|---|
| **Riser** | The most any riser may be (180 mm). |
| **Tread** | Each tread's depth (280 mm). |
| **Width** | The stair's width. |
| **Top** | The level or height it climbs to. |

## Ramp

<img src="images/icons/ramp.png" width="32" height="32" alt="Ramp icon">

A ramp is used like a stair: click where its foot starts, then where its run ends. Its runs are as long as the Options Bar's
**slope** makes them (8.33%, 1 in 12, by default), and as high as its **Height** says. A ramp has a **landing** at a height you
choose and turns as stairs do. It is solid down to its level.

## Railing

<img src="images/icons/railing.png" width="32" height="32" alt="Railing icon">

1. Click **Railing**.
2. **Click a stair or a ramp** for a railing down **each side**, 50 mm in from its edges, climbing with it.
3. Or click a **path's points** and press **Enter** for a railing along it on the plan's level.

Pick the railing's type in the Type Selector. **Edit Type** sets its **height** (1000 mm) and the **spacing of its balusters**
(120 mm).

### Good to know

- A railing goes wherever its stair or ramp goes: move the stair, the railing follows.
- In plan a railing is a line, dashed over the cut plane.
- Stairs and ramps cut through nothing by themselves: make a **shaft** opening for them in the floor above ([[Shafts]]).

### If something goes wrong

| Message or problem | What to do |
|---|---|
| The stair is too short for the height | Drag the end further, or add a landing so a second run continues it. |
| The railing is on the wrong side | Delete it and place it on one side with the Options Bar's side choice. |

### In pictures

![The Stair tool: width and railings in the Options Bar](images/tool-stair.png)

*The Stair tool: width and railings in the Options Bar.*

![Two stairs with railings: one straight, one with a landing that turns](images/stairs-3d.png)

![The same stairs in plan: UP marks the way](images/stairs-plan.png)

![A ramp with railings](images/ramp-3d.png)

---

## For agents

### `stair` — Stair (Architecture > Stair)

| Param | Type | Default | Meaning |
|---|---|---|---|
| `start` | `[x,y]` | required | The middle of the first riser. |
| `end` | `[x,y]` | — | Where the run heads. Use `end` **or** `angle`. |
| `angle` | degrees | — | Direction from east, counter-clockwise. |
| `level` | name or id | lowest | |
| `top_level` / `height` | name or id / mm | the next level | What it climbs to. |
| `width` | mm | `1000` | |
| `riser` | mm | `180` | The most any riser is. |
| `tread` | mm | `280` | |
| `landings` | `[{at, turn?}, …]` | `[]` | A landing (as deep as the stair is wide) after `at` risers; the next run turns `turn`: `0` straight, `90` or `-90` left or right, `180` or `-180` back beside it. |
| `railings` | bool | `false` | Railings down both sides. |

```text
@s = stair {"start": [1000, 1000], "end": [6000, 1000], "railings": true}
stair {"start": [1000, 4000], "angle": 0, "landings": [{"at": 8, "turn": 90}], "width": 1100}
```

Returns `{"id", "length", "risers", "railings": [ids]}`.

### `ramp` — Ramp (Architecture > Ramp)

Same as `stair`, but with `slope` (percent, default `8.33`), `width` default `1200`, no `riser`/`tread`; a landing's `at` is
mm **up**.

```text
@rp = ramp {"start": [1000, 8000], "end": [8000, 8000]}
```

### `railing` — Railing (Architecture > Railing)

Either `{host: <stair or ramp id>, side?: left|right, type?}` (both sides unless `side`), or
`{path: [[x,y], …], level?, base_offset?, type?}`.

```text
railing {"host": "@rp", "side": "left"}
railing {"path": [[10000,0],[10000,3000]]}
```

Returns `{"ids": [...]}`. Related: [[Shafts]], [[Floors]], `elements {"category": "stair"}`.
