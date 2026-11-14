# Purge and Inquiry

Housekeeping tools on the **Manage** tab: **Purge Unused** clears out what nothing uses, and the **Inquiry** panel finds
elements by their ID (**Select by ID**) and tells you the IDs of what you've selected (**IDs of Selection**). Inquiry is how you
follow up a clash report, a warning, or a colleague's message saying "look at element 100342".

**On this page:** [Purge Unused](#purge-unused) · [Select by ID](#select-by-id) · [IDs of Selection](#ids-of-selection) ·
[IDs and GUIDs](#ids-and-guids) · [For agents](#for-agents)

---

## Purge Unused

<img src="images/icons/delete.png" width="32" height="32" alt="Purge Unused icon">

A project collects types, families and materials that nothing uses any more: the twelve door types you tried, a material from
a family you deleted. Purge takes them out, making the file smaller and the lists shorter.

1. **Manage > Purge Unused** (shortcut **PU**).
2. Tick the kinds to purge: **Types**, **Families**, **Materials**, **Pictures**, **View Filters**, **View Templates**, **Title
   Blocks**. Types and Families are ticked to begin with, as in Revit.
3. The list shows exactly what would go, kind and name. Untick a kind to keep it.
4. Click **Purge N**.

![Purge Unused lists what nothing uses](images/dlg-purge.png)

### Good to know

- **Each category keeps one type**, and each family keeps one type, so you can always place another.
- Purge repeats itself: if taking out a family leaves its material unused, the material goes too.
- **Undo** brings everything back.
- **Nothing is unused** means the project is already clean.

## Select by ID

<img src="images/icons/select-by-id.png" width="32" height="32" alt="Select by ID icon">

1. **Manage > Inquiry > Select by ID**.
2. Type or paste **IDs, GUIDs or IFC GlobalIds**, as many as you like, separated by spaces, commas, semicolons or new lines.
   GUIDs work with or without dashes and braces.
3. As you type, it says how many it found and which names nothing.
4. Choose:
   - **Add to the selection**, to keep what's already selected;
   - **Show: open the plan they are in, zoomed to them**.
5. **OK** selects them.

![Select by ID](images/dlg-select-by-id.png)

This is the way back from an IFC viewer or a clash report: copy the GlobalIds it lists, paste them here.

## IDs of Selection

<img src="images/icons/ids-of-selection.png" width="32" height="32" alt="IDs of Selection icon">

1. Select one or more elements.
2. **Manage > Inquiry > IDs of Selection**.

A table lists each element's **Category**, **Name**, **ID**, **GUID** and **IFC GlobalId**, with a **Copy** button on each row.
At the bottom: **Copy IDs**, **Copy GUIDs**, **Copy IFC GlobalIds**, or **Copy All** (tab-separated, ready to paste into a
spreadsheet).

## IDs and GUIDs

Every element has two names, as in Revit:

| | Looks like | Changes? | Use it for |
|---|---|---|---|
| **ID** | `100342` (six digits from 100000) | Can change when an element comes in from another file. | Talking about it today: "wall 100342". |
| **GUID** | `3f2a6c1e-…` | **Never.** | Anything that must still point at it later: links, reports, scripts. |
| **IFC GlobalId** | `0_mAXo…` (22 characters) | Never: it's the GUID written IFC's way. | Finding it in an IFC viewer or a BCF issue. |

Types, materials, families and other library entries have IDs and GUIDs too (their IDs count down from 999999).

---

## For agents

### `purge` — Purge Unused (PU, Manage > Purge Unused)

| Param | Type | Default | Meaning |
|---|---|---|---|
| `kinds` | `[type\|family\|material\|picture\|filter\|template\|titleblock, …]` | `[type, family]` | What to purge. |
| `dry_run` | bool | `false` | Lists what would go, changing nothing. |

```text
wall {"points": [[0,0],[6000,0]]}
type {"category": "wall", "name": "Spare 150", "thickness": 150}
purge {"dry_run": true}
purge {"kinds": ["type", "family", "material"]}
```

Returns `{"count", "dry_run", "removed": [{kind, name}, …]}`: what it took out (or would). A new project has many starter
types nobody uses yet, so a first purge lists dozens.

### `select_by_id` — Select by ID

`{text}`: the elements a list names (ids, GUIDs or IFC GlobalIds; separators spaces, commas, semicolons, lines). Returns
`ids` (each once, in order), `library` (types and other entries it names), `missing`, and `plan` and `extent` (`[[x, y], [x, y]]` mm): the level's plan that shows them, and
where. It selects nothing itself; a front end does.

### `ids_of` — IDs of Selection

`{ids: [id or GUID, …]}`: each element's `id`, `guid`, `ifc` GlobalId, `category` and `name`.

```text
@w = wall {"points": [[0,0],[6000,0]]}
ids_of {"ids": ["@w.ids.0"]}
select_by_id {"text": "100000, 999999-not-an-id"}
```

Related: [[Selecting]], [[Inspecting the Model]], [[Types and Materials]], [[IFC]].
