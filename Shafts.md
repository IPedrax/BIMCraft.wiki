# Shafts

A **shaft opening** is a vertical hole through the building: for a lift, a stair, a light well or a services riser. It cuts
every floor, ceiling and roof it passes through, all the way down and up, so you don't have to cut each one by hand.

**On this page:** [Shaft Opening](#shaft-opening) · [For agents](#for-agents)

---

## Shaft Opening

### What it is

A shaft has an **outline** in plan, a **base** (a level and an offset), and a **top** (up to the next level, a chosen level,
or a height). Wherever its height passes through a floor, a ceiling or a roof, that element has a hole the shape of the
outline.

In plan it is drawn as its outline with a **cross** through it where the plan cuts it. In sections, 3D and IFC the holes
are cut, and areas leave them out.

### How to use it

1. Open the plan of the lowest level the shaft starts at.
2. Click **Shaft** (Architecture tab, **Opening** panel).
3. In the Options Bar, set how high it goes: **up to a level**, or **Unconnected** with a height.
4. Click two **opposite corners** of the rectangle.

For a shaft that isn't a rectangle, draw its outline in sketch mode (see [[Sketch Mode]]) and click **Finish Edit Mode**.

### Options

Select the shaft, then in **Properties**:

| Property | What it does |
|---|---|
| **Base Constraint** | The level it starts at. |
| **Base Offset** | How far above (negative: below) that level. |
| **Top Constraint** | Up to which level. |
| **Unconnected Height** | Its height, when it isn't up to a level. |
| **Area** | Read-only: the outline's area. |

### Good to know

- Rooms treat a shaft standing free inside them as an island: its area is taken out of the room's.
- Changing the shaft's outline (**Edit Boundary**) or height changes every hole it makes.
- Delete the shaft, and the floors, ceilings and roofs close again.

### In pictures

![A shaft opening cut through the floors](images/shaft-3d.png)

![The shaft in plan](images/shaft-plan.png)

---

## For agents

### `shaft` — Shaft Opening (Architecture > Shaft)

| Param | Type | Default | Meaning |
|---|---|---|---|
| `boundary` | `[[x,y], …]` | — | The outline. Use `boundary` **or** `sketch`. |
| `sketch` | lines | — | Sketch lines, as for `floor`. A shaft has no holes. |
| `level` | name or id | the lowest level | Base level. |
| `base_offset` | number (mm) | `0` | Base above the level. |
| `top_level` | name or id | the next level up | Top level. |
| `height` | number (mm) | — | Or an unconnected height. |

```text
wall {"points": [[0,0],[0,6000],[8000,6000],[8000,0]], "closed": true, "type": "Exterior - 300mm"}
floor {}
@s = shaft {"boundary": [[3000,2000],[5000,2000],[5000,4000],[3000,4000]]}
shaft {"boundary": [[6000,2000],[7000,2000],[7000,4000],[6000,4000]], "level": "Level 1", "height": 9000}
```

**Returns** `{"id": <shaft>}`. `modify` returns the shaft as `elements` shows it; `edit_boundary {id}` returns its `sketch` lines.

**Effect:** floors, ceilings and roofs whose span it reaches are cut through over the outline (`Model::less_shafts`), in
3D, sections, areas, volumes and IFC. A room containing it as a free island loses its area.

### Changing a shaft

```text
modify {"id": "@s", "top_level": "Level 2"}
modify {"id": "@s", "base_offset": -500}
edit_boundary {"id": "@s"}
```

### Related

`floor`, `ceiling`, `roof` ([[Floors]], [[Ceilings]], [[Roofs and Dormers]]); `elements {"category": "floor"}` reports
areas and volumes less shafts.
