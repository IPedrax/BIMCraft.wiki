# Phasing and Design Options

**Phasing** says when things are built and demolished (an existing building, a renovation). **Design options** keep alternative
designs side by side.

**On this page:** [Phasing](#phasing) · [Demolish](#demolish) · [Design options](#design-options) · [For agents](#for-agents)

---

## Phasing

<img src="images/icons/phasing.png" width="32" height="32" alt="Phasing icon">

**Manage > Phasing (PH)**. A project starts with **Existing** and **New Construction**.

- **Project Phasing:** type a name and **Add at End**, **Insert Before/After**; **Rename**; **Combine with Previous/Next**
  (takes one out and gives what was made, taken down and shown in it to its neighbour).
- **Phase Filters:** pick a filter (or **New Filter**) and set how each status is shown: **By Category**, **Overridden**,
  **Not Displayed**. Statuses: **New**, **Existing**, **Demolished** (taken down in this phase), **Temporary** (made and taken down in it).
  Starters: *Show All, Show Complete, Show New, Show Previous + Demolished, Show Previous + New*.
- **Graphic Overrides:** how each status draws where a filter says Overridden (existing: halftone; demolished: dashed red).

Each element is made in a phase (**Phase Created**, the first by default) and may be taken down in a later one (**Phase
Demolished**). A view has a **Phase** (the last by default) and a **Phase Filter** in Properties.

![Phasing](https://raw.githubusercontent.com/IPedrax/BIMCraft/main/docs/images/phasing.png)

## Demolish

<img src="images/icons/demolish.png" width="32" height="32" alt="Demolish icon">

**Modify > Phasing > Demolish (DW)**, then click an element: its *Phase Demolished* becomes the view's phase, and it shows
demolished there. Click again to bring it back. A door or window with no phase of its own comes down with its wall. The tool stays on until **Esc**.

## Design options

<img src="images/icons/options.png" width="32" height="32" alt="Design options icon">

**Manage > Design Options (DO):** **New Set** makes a set with one option. **Add Option**, **Rename**, **Make Primary**, **Delete**,
or **Edit Option** (makes it the active one). **Accept Primary** keeps the primary's elements and takes the others' and the set
away. The status bar's **Active design option** is what new elements are made in. A view shows the **primary** unless it chooses
(Visibility/Graphics > Design Options).

### In pictures

![Phasing (PH)](images/dlg-phasing.png)

*Phasing (PH).*

![Design Options (DO)](images/dlg-design-options.png)

*Design Options (DO).*

---

## For agents

```text
phase {"name": "Renovation"}
phase_filter {"name": "Show Mine", "new": "by-category", "existing": "overridden", "demolished": "not-displayed"}
option {"set": "Kitchen", "options": ["Open plan", "Closed"]}
```

- `phase {name?, before?, after?, rename?, delete?, into?, now?, overrides?}`: `name` alone adds at the end; `delete` needs `into`
  while anything holds the phase.
- `phase_filter {name, new?, existing?, demolished?, temporary?, delete?}`: each `by-category|overridden|not-displayed`.
- `option {set?, options?, primary?, option?, rename?, delete?, accept?, now?}`.
- Elements: `modify {id, params: {"Phase Created": "...", "Phase Demolished": "...", "Design Option": "Set: Option"}}`.
- Views: `graphics {view, phase?, phase_filter?, options?: {set: option|null}}`.

IFC keeps all of this in a `BIMCraft_Phasing` property set and reads it back. Related: [[Visibility and Graphics]].
