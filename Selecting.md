# Selecting

Select elements to edit them, copy them, change their type or read their values. The selection belongs to the **model**, not
to a view: open another view, a schedule or the 3D view, and the same elements stay selected.

**On this page:** [Selecting in a view](#selecting-in-a-view) · [Filter](#filter) · [Select by ID](#select-by-id) · [IDs of Selection](#ids-of-selection) · [For agents](#for-agents)

---

## Selecting in a view

| To | Do |
|---|---|
| Select one element | Click it. |
| Add to the selection | **Ctrl** + click. |
| Take one away | **Shift** + click. |
| Reach what's underneath (the wall under a door) | Hover and press **Tab** until it highlights, then click. |
| Select what a box wholly contains | Drag a box **left to right**. |
| Select what a box touches too | Drag **right to left**. In a section or elevation, any drag draws a box. |
| Select every element of the same type | Select one, then **SA**. |
| Clear | **Esc**. |

In a **schedule**, rows of selected elements are highlighted, and clicking a row selects what it lists (Ctrl adds, Shift takes away).

## Filter

With many things selected, **Filter** (on the contextual tab) lists what you have by **category** (or by a parameter they
share) with a count, so you can untick what you don't want. Example: drag a box over a room, then keep only the doors.

## Select by ID

<img src="images/icons/select-by-id.png" width="32" height="32" alt="Select by ID icon">

**Manage > Inquiry > Select by ID.** Paste any number of **IDs**, **GUIDs** or **IFC GlobalIds** (from a schedule, a clash
report or an IFC viewer), separated by spaces, commas or lines. It says as you type what it found and what nothing has, then
adds to the selection or replaces it, and opens the plan they are in, zoomed to them.

## IDs of Selection

<img src="images/icons/ids-of-selection.png" width="32" height="32" alt="IDs of Selection icon">

**Manage > Inquiry > IDs of Selection** lists each selected element's category, name, ID, GUID and IFC GlobalId. Each row is
selectable; copy a row, a column or all of it, tab-separated for a spreadsheet.

### In pictures

![Filter: keep only some categories of the selection](images/dlg-filter.png)

*Filter: keep only some categories of the selection.*

---

## For agents

The selection is a front-end concept: commands take `ids`. These three help you find them:

```text
@w = wall {"points": [[0,0],[4000,0]]}
@d = door {"at": [1000, 0]}
select_by_id {"text": "100002 100003"}
ids_of {"ids": ["@w.ids.0"]}
filter_selection {"ids": ["@w.ids.0", "@d"]}
```

- `select_by_id {text}`: names by id, GUID (dashes and braces or not) or IFC GlobalId. Returns `ids`, `missing`, and `plan` and
  `extent` (the level's plan that shows them and where). It selects nothing itself.
- `ids_of {ids}`: for each element, `id`, `guid`, `ifc` (GlobalId), `category` and `name`.
- `filter_selection {ids, by?, keep?}`: `groups` `[{value, count, ids}]` by category (or a parameter), and `fields` to filter by;
  with `keep` it returns the ids holding those values.
- `elements {category?}` / MCP `query_elements {category?, level?, field?, value?}`: list elements with their values.
