# Groups

A **group** keeps a set of elements together so you can place the same thing again and again, and change all of them at once:
a bathroom pod, a typical apartment, a stair core, a desk cluster, a detail you draw on many sheets. Change one group in **Edit
Group** and every copy of it changes.

There are two kinds, kept apart as in the Project Browser:

- A **model group** holds model elements: walls (with their doors and windows), floors, ceilings, roofs, shafts, rooms and room
  separators, columns, footings, beams, pipes, ducts and other runs, stairs, ramps, railings, masses, rebar, property lines and
  components. It stands on a **level**.
- A **detail group** holds what is drawn in **one view**: detail lines, filled regions, text notes and dimensions. It stands in
  that view.

A **repeating detail** repeats a detail group along a line: brick coursing, blocking, batt ties.

The elements inside a group are **real elements**, with their own ids, so they are drawn, scheduled, tagged and exported as
usual.

**On this page:** [Create a group](#create-a-group) · [Place a group](#place-a-group) · [Select a group or a member](#select-a-group-or-a-member) ·
[Edit Group](#edit-group) · [A group changes only as a whole](#a-group-changes-only-as-a-whole) · [Flexible groups](#flexible-groups) ·
[Exclude a member](#exclude-a-member) · [Repeating Detail](#repeating-detail) · [Ungroup](#ungroup) · [For agents](#for-agents)

---

## Create a group

<img src="images/icons/create-group.png" width="32" height="32" alt="Create Group icon">

1. Select the elements: **all model elements**, or **all detail elements of one view**.
2. **Modify > Create > Create Group (GP)**. Name it (*Model Group 1*, *Group 1*… if you don't).
3. The elements stay where they are, now the members of one group. Its **origin** is the middle of them.

If the selection mixes both kinds, BIMCraft asks which kind to make: **Model elements only** or **Detail elements only** (each
saying how many it takes), or **Cancel**. What doesn't fit is left out.

What can't go in a group: levels, grids, views, sheets, tags, links, point clouds and CAD drawings. An element that points at
another must go with it: a door with its wall, a railing with its stair, a dimension with the lines it measures.

## Place a group

<img src="images/icons/detail-group.png" width="32" height="32" alt="Place Detail Group icon">

- **Modify > Create > Model Group (MG)** (there once the project has a model group): pick the group type on the **Options Bar**,
  tick **Flexible** if wanted, and click where its origin goes.
- **Annotate > Detail > Detail Group:** the same for a detail group, in the view you're in.
- **Move, Copy, Rotate, Mirror** and **Delete** take a group whole. A mirrored group's doors open the other way, as Mirror does.
- **On several levels at once** (as Revit's *Paste Aligned to Selected Levels*): an agent places one on each level given (see
  below). A member that reached Level 2 from Level 1 reaches the level one storey up from where it is placed.

**Marks and room numbers** are each group's own: a placed group gets new ones.

## Select a group or a member

- **Click** a member: the **group** is picked. It lights its members, with a dashed frame round them and a cross at its origin.
- **Tab** then steps from the group to the **member** under the cursor.
- A **selection box** takes whole groups.
- This works in plans, sections and the 3D view. A group under the pointer lights its members in the hover colour, so you see what
  a click takes before you click.

With a member selected, **Properties** lets you change only the parameters that **vary by group instance** (a project parameter
set so in [[Project Parameters]]); the rest are greyed, since they belong to the group's type.

## Edit Group

With a group selected, **Modify > Group > Edit Group (GE)**.

- A frame round every view and a banner at its top name the group you're editing. Everything else is greyed.
- Change the members freely: move, resize, retype, delete.
- **Anything you draw** of the group's kind joins it.
- The **Edit Group** panel (beside Select on every tab) has **Add** and **Remove**: with Add on, a click or a box adds an element to
  the group; with Remove on, a click takes a member out (it stays as a plain element). **Esc** or the button again stops picking.
- **Finish Edit Group** makes the group's type what this group now is, and **every other group of that type changes the same
  way**. **Cancel Edit Group** puts everything back as it was.

![A model group selected: its members lit, a dashed frame and its origin](images/groups-selected.png)

*A model group selected, with the Group panel on the Modify tab.*

![Edit Group: the frame round the view, the banner, and the Add and Remove panel](images/groups-edit.png)

*Edit Group: the frame, the banner, and the rest of the model greyed.*

## A group changes only as a whole

Outside Edit Group, a member of a group can't be changed on its own. If you move, retype or delete one member (or a wall it is
joined to drags it), BIMCraft asks, as Revit does:

| Choice | What happens |
|---|---|
| **Ungroup** | This group becomes plain elements, keeping your change. |
| **Create New Type** | This group becomes a group type of its own, as it now stands. The other groups are untouched. |
| **Cancel** | Nothing changes. |

![Group Changed: Ungroup, Create New Type or Cancel](images/groups-conflict.png)

## Flexible groups

A group may be **Flexible**, a check box in **Properties** (and on the Options Bar when placing one). It matters when **levels
move**:

- A group that **isn't flexible** keeps its storeys: if a level its members reach moves, so the storey isn't as tall as the
  group's type, that's a conflict, as above. It can be placed only where the storeys are as tall as its type's.
- In a **flexible** group, a member may **stretch** when a level that is only its **top** moves: a wall up to Level 2 grows when
  Level 2 goes up, so long as nothing else about it moves. It can be placed on levels of any height, its tops reaching the
  levels there.
- A level a member **stands on** that moves is still a conflict, flexible or not.

## Exclude a member

Tab to a member, then **Exclude (EM)**: it goes from this group only, and the group remembers it. Its type doesn't change.
**Restore All Excluded (RA)** puts back every excluded member of the selected group.

## Repeating Detail

<img src="images/icons/repeating-detail.png" width="32" height="32" alt="Repeating Detail icon">

**Repeating Detail:** pick the detail group type, click the line's start and end, and set the **spacing**. A copy is placed every
spacing, each turned along the line (up to 2000 copies; a view draws up to 10,000 members in all).

## Ungroup

**Ungroup (UG):** gives the members back as plain elements where the group put them. The group goes; its type stays. A group type
none of which is placed can be deleted.

### If something goes wrong

| Message or problem | What to do |
|---|---|
| *Group Changed* when moving one element | It belongs to a group. Use **Edit Group** to change every copy, or choose **Ungroup** or **Create New Type** to change just this one. |
| Create Group asks which kind | The selection holds model and detail elements. Pick one kind, or select again. |
| A door won't go in a group | Its wall must go in the same group. |
| A dimension wasn't grouped | A dimension goes into a detail group only with the lines and regions it measures. |
| A group won't place on another level | It isn't **Flexible** and the storeys there are a different height. Tick Flexible, or place it where the storeys match. |
| Moving a level gives a group conflict | A level a member stands on moved, or the group isn't flexible. |

---

## For agents

```text
level {"name": "Level 3", "elevation": 7000}
@w = wall {"points": [[0, 0], [3000, 0], [3000, 2000]]}
@g = create_group {"ids": "@w.ids", "name": "Corner"}
model_group {"type": "Corner", "at": [8000, 0], "angle": 90}
model_group {"type": "Corner", "at": [0, 0], "levels": ["Level 2"], "flexible": true}
edit_group {"id": "@g"}
wall {"points": [[0, 2000], [3000, 2000]]}
finish_group {}
@l = detail_line {"start": [0, 8000], "end": [8000, 8000]}
@r = filled_region {"sketch": [[[0,11000],[3000,11000]],[[3000,11000],[3000,12500]],[[3000,12500],[0,12500]],[[0,12500],[0,11000]]]}
create_group {"ids": ["@l", "@r"], "name": "Callout"}
detail_group {"type": "Callout", "at": [10000, 8000]}
repeating_detail {"type": "Callout", "start": [10000, 14000], "end": [16000, 14000], "spacing": 2000}
```

| Command | Shortcut | Params |
|---|---|---|
| `create_group` | GP | `{ids, name?, origin?: [x,y], level?, only?: model\|detail}` → `{id, name, kind, members, left_out?}`. All model elements make a model group on the lowest level they name (or `level`); all one view's detail elements make a detail group. Both kinds, or anything else, are refused unless `only` says which kind; the rest is listed in `left_out`. |
| `model_group` | MG | `{type, at, angle?, mirrored?, level? \| levels?: [...], flexible?}` → `{id \| ids, members}`. |
| `detail_group` | | `{type, at, angle?, mirrored?, view?}` → `{id, members}`. |
| `repeating_detail` | | `{type, start, end, spacing, mirrored?, view?}` → `{id, count}`. |
| `ungroup` | UG | `{id \| ids}` → `{ids}`. |
| `group_type` | | `{name?, kind?: model\|detail, rename?, delete?: true}`. Without `name`, lists each kind's types with members and counts placed: `{groups, model_groups}`. |
| `exclude_member` | EM | `{ids}` → `{excluded}`. |
| `restore_excluded` | RA | `{id \| ids}` → `{restored, ids}`. |
| `edit_group` | GE | `{id}` → `{editing, members}`. Starts Edit Group; what is made meanwhile of its kind joins it. |
| `add_to_group` | | `{ids}` in Edit Group → `{adding}`. |
| `remove_from_group` | | `{ids}` in Edit Group → `{removing}`. |
| `finish_group` | | `{}` → `{finished, members, removed, updated}`: the type becomes this group, every other group of it is placed again. |
| `cancel_group` | | `{}`: the project as it was when Edit Group began. |
| `resolve_group` | | `{fix: ungroup\|new_type, command, params}` runs a command a group conflict refused, ungrouping the groups it changes first, or making each a type of its own. One undo step. |

A command that changes a member outside Edit Group fails with an error starting `group conflict`, naming the group and what
changed; run it again through `resolve_group`. Members keep their GUIDs, so a tag or a dimension outside a group that points at a
member keeps pointing at it. Groups need file format 33 or newer (BIMCraft after 0.12); older files' detail groups get real
members when read.

Related: [[Detail Lines and Line Styles]], [[Filled Regions and Fill Patterns]], [[Selecting]], [[Modify Tools]], [[Project Parameters]].
