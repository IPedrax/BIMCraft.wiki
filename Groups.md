# Groups

A **detail group** keeps a set of detail lines, filled regions and text notes together so you can place them again. A
**repeating detail** repeats a group along a line: brick coursing, blocking, batt ties.

**On this page:** [Create and place](#create-and-place) · [Repeating Detail](#repeating-detail) · [Ungroup](#ungroup) · [For agents](#for-agents)

---

## Create and place

1. Select detail lines, filled regions and text notes **of one view**.
2. **Create Group (GP)**: name it (*Group 1, 2…* if you don't). One group replaces them.
3. **Place Detail Group:** pick the group type and click where it goes. **Move, Copy, Rotate and Mirror** take it whole.

## Repeating Detail

<img src="images/icons/repeating-detail.png" width="32" height="32" alt="Repeating Detail icon">

**Repeating Detail:** pick the group type, click the line's start and end, and set the **spacing**. A copy is placed every
spacing, each turned along the line (up to 2000 copies; a view draws up to 10,000 members in all).

## Ungroup

**Ungroup (UG):** gives the members back as lines, regions and notes where the group drew them. The group goes; its type stays.

---

## For agents

```text
@l = detail_line {"start": [0, 8000], "end": [8000, 8000]}
@r = filled_region {"sketch": [[[0,11000],[3000,11000]],[[3000,11000],[3000,12500]],[[3000,12500],[0,12500]],[[0,12500],[0,11000]]]}
@g = create_group {"ids": ["@l", "@r"], "name": "Callout"}
detail_group {"type": "Callout", "at": [10000, 8000]}
repeating_detail {"type": "Callout", "start": [10000, 14000], "end": [16000, 14000], "spacing": 2000}
ungroup {"id": "@g"}
```

| Command | Params |
|---|---|
| `create_group` (GP) | `{ids, name?}` → `{id, name}` |
| `detail_group` | `{type, at, angle?, mirrored?, view?}` |
| `repeating_detail` | `{type, start, end, spacing, mirrored?, view?}` → `{id, count}` |
| `ungroup` (UG) | `{id}` → `{ids}` |
| `group_type` | `{name?, rename?, delete?}`: without `name`, lists types with members and counts placed. |

Related: [[Detail Lines and Line Styles]], [[Filled Regions and Fill Patterns]].
