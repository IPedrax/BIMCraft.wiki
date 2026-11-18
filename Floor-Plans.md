# Floor Plans

Every level has a **floor plan** and a **ceiling plan**. A plan is the building cut horizontally and seen from above (a ceiling
plan, looking up). Plans are views: they're drawn from the model each time and never hold a drawing of their own.

**On this page:** [What a plan shows](#what-a-plan-shows) · [View range](#view-range) · [Crop](#crop) · [Duplicate a plan](#duplicate-a-plan) · [Ceiling plans](#ceiling-plans) · [Underlay](#underlay) · [For agents](#for-agents)

---

## What a plan shows

![Level 1 of the sample house](https://raw.githubusercontent.com/IPedrax/BIMCraft/main/docs/images/sample-plan.png)

- What the plan **cuts** is drawn bold with a solid fill (poché): walls (their layers hatched with their materials' patterns
  where they're wide enough), columns, stairs.
- What lies **below** the cut is seen: door swings, window glass, furniture, floors' surface patterns.
- Annotation: room tags, grid bubbles, dimensions, door and window tags, spot elevations, text.
- Roofs **overhead** are drawn dashed.

## View range

The **view range** says what heights the plan shows. Open the plan's **Properties**:

| Value | Meaning |
|---|---|
| **Top** | The highest thing shown. Clear it to use the level above. |
| **Cut Plane** | Where the plan slices the building. **1200 mm** above the level by default. |
| **Bottom** | The lowest thing shown. |
| **View Depth** | How far below the bottom things are still seen, faint. |

All are in mm above the level.

## Crop

**View > Crop View** limits the plan to a region. Drag the **grips** at the edges' middles to move them. Turn it off to see
everything again.

## Duplicate a plan

**View > Duplicate View (DP)**, or right-click a plan in the Project Browser:

- **Duplicate:** same range, crop and graphics, no annotation of its own.
- **With Detailing:** copies the dimensions, tags, notes and spot elevations too.
- **As Dependent:** follows its parent's view range, graphics, scale and detail; has a crop of its own and shows the parent's
  annotation too. Good for enlarged plans of one area.

A plan view's name, view range and crop are in Properties.

## Ceiling plans

The Project Browser lists a **Ceiling Plan** for each level. It looks up, draws ceilings and tile grids, and shows lighting.

## Underlay

An **underlay** shows another view faintly under (or over) the one you're working in, to trace from or line things up with:
the floor below, the floor above, or any plan, section or elevation. Plans, sections and elevations can underlay one another.
It is like Archicad's Trace & Reference, freer than Revit's Underlay.

1. With nothing selected, in **Properties > Underlay**, tick **Show Underlay**. A plan starts with the **level below**.
2. Pick the view it shows. Or right-click a plan, section or elevation in the **Project Browser** and choose **Show as Underlay**.
3. **Underlay Settings > Edit…** (or **UD**) has the rest:

| Setting | What it does |
|---|---|
| **On** / **View** | Show it, and which view. |
| **Colour** | Eight swatches or your own; the whole underlay is drawn in it. |
| **Fills** | Draw its fills and patterns in a light wash of the colour, or leave them out. |
| **Hide annotation** | On by default: leaves out its dimensions, tags, notes, grids, levels, marks and lettering. |
| **Behind / in front** | Under the view (the default) or over it. |
| **Move** and **Rotate** | Pick points in the view (the dialog stands aside); **Esc** stops. **Reset Position** puts it back. |

![Underlay Settings, and the level below shown under a plan](images/underlay.png)

*Underlay Settings, and the level below shown under a plan in one colour.*

Good to know:

- The underlay is drawn as **its own view** draws: its view range, Visibility/Graphics, template, detail level and crop.
- It lines up by the **internal origin**. In a section, that is where the origin falls along the section's line, at height 0.
- You can't **select** anything in it, but you can **snap** to its lines: their ends, middles and crossings with your own.
- It is saved with the view, and a duplicate of the view has it too. Deleting the view it shows takes it off.
- It is a working aid: it is **not printed, exported or put on sheets**. A ceiling plan shows none.

### In pictures

![A floor plan](images/plan-fine.png)

![A ceiling plan](images/rcp.png)

---

## For agents

```text
@lv = level {"elevation": 9000, "name": "Attic"}
modify {"id": "@lv", "view_range": {"cut": 1500}}
crop {"view": "Level 1", "region": [[-1000,-1000],[9000,7000]]}
duplicate_view {"view": "Level 1", "mode": "dependent", "name": "Level 1 - Kitchen"}
underlay {"view": "Level 2", "source": "Level 1", "color": "#2060c0", "fills": false}
```

- A plan's view range is a field of its **level**: `modify {id: <level>, view_range: {top?, cut?, bottom?, depth?}}` (merged).
- `crop {view, region: [[x,y],[x,y]] | null}`: south-west and north-east corners in plan mm; `null` uncrops; with no region it crops to what is shown.
- `duplicate_view {view, mode?: duplicate|detailing|dependent, name?}`: names default to `<view> Copy 1`.
- `underlay {view, source?: view|null, on?, color?: "#rrggbb"|[r,g,b], fills?, hide_annotation?, front?, offset?: [x,y], move?: [dx,dy], angle?, rotate?: degrees, about?: [x,y], reset?}`: another view under plan, section or elevation `view`. `source` picks it (by name or id) and turns it on; `null` takes it off; `on: false` hides it, keeping its settings. `offset` (mm, in the view's own axes) and `angle` (degrees counter-clockwise) place it; `move` and `rotate` (about `about`) move it by as much again; `reset` puts it back on the internal origin. With only `view`, says what the view has.
- `render {"view": "Level 1", "path": "plan.png"}`; `"ceiling": true` for the reflected ceiling plan. `width`/`height` set the size.

Related: [[View Settings]], [[Visibility and Graphics]], [[Sections and Elevations]].
