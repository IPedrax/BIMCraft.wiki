# Components and Families

A **family** is a parametric object you place many times: a table, a chair, a toilet, a luminaire, a door. A placed copy is a
**component**. Each family has **parameters** (width, height, material), **types** that set them (*1200 x 800*, *1600 x 900*),
and **forms**, the solids it is built from.

BIMCraft has its **own** families, made in its own Family Editor and saved as `.bimf` files. It never uses Autodesk's `.rfa`.

**On this page:** [Component](#component) · [Family Editor](#family-editor) · [Favorites](#favorites) · [Symbol sets](#symbol-sets) ·
[For agents](#for-agents)

---

## Component

<img src="images/icons/component.png" width="32" height="32" alt="Component icon">

### How to use it

1. Click **Component** (Architecture tab, shortcut **CM**).
2. Pick a family's type in the **Type Selector**, or in the Project Browser's **Families**. A new project comes with tables,
   chairs, beds, sofas, desks, wardrobes, base cabinets, WCs, washbasins, bathtubs, kitchen sinks, showers and more.
3. Click where it goes. Press **Space** to turn it a quarter turn before you click.
4. Keep clicking for more; **Esc** to finish.

A selected component shows its own (**instance**) parameters in **Properties**, and its type's in **Edit Type**
(with **Duplicate** to make a new type first).

### Good to know

- **Where it stands.** A component stands on a level, at its family's *Default Elevation* unless you set an **Offset**.
- **Temporary dimensions.** A selected component shows its distances to the nearest wall or grid. Click a number to move it.
- **Hosts.** A work-plane-based family can go on a **reference plane**, or on a **face** of a wall, floor, ceiling or roof,
  and follows it when the host moves.
- **Doors and windows** are families too: pick them in the Type Selector of the Door or Window tool (see
  [[Doors and Windows]]).
- **Load Family** (on the contextual tab) loads a family saved as `.bimf` (or an earlier `.json`).
- **Pipes and electrical fixtures** (WCs, outlets, luminaires) carry **connectors**; see [[Plumbing and HVAC]] and
  [[Electrical]].

## Family Editor

Make or change a family without leaving BIMCraft.

- **New:** **File > New > Family…**, pick a category (furniture, casework, plumbing, lighting, generic, door, window…).
- **Edit:** select a component and click **Edit Family**, or **File > Open > Family…** for a file.

The editor has:

| Part | What it does |
|---|---|
| **Parameters** | Name, kind (length, number, angle, yes/no, material, text…), instance or type, value, and an optional **formula** (`Width / 2`, `if(Depth > 600, 4, 2)`). |
| **Types** | Named sets of the type parameters' values. Add, duplicate, delete. |
| **Forms** | Solids: extrusions of a drawn profile, revolves, blends, sweeps; a form can be a **void** that cuts. Each has a material and can be hidden by a yes/no parameter or a formula. |
| **Symbols** | Plan symbols, for a door or window. |
| **Preview** | The type picked, turned by dragging. |

**Apply** updates the project's family (one undo step); **OK** also closes; **Save Family** writes a `.bimf` file; **Add to
Favorites** keeps it for every project.

![The Family Editor](https://raw.githubusercontent.com/IPedrax/BIMCraft/main/docs/images/family-editor.png)

## Favorites

<img src="images/icons/favorite.png" width="32" height="32" alt="Favorites icon">

**Manage > Favorites** lists the materials and families you keep for **every** project, with a swatch. **Add to Project** brings
one in (under another name if the project has that name already); **Remove** takes it out. A material comes with its texture
picture, a family with its materials.

## Symbol sets

A **symbol set** is a family of plan symbols and nothing else. BIMCraft can load the Belgian AREI/RGIE electrical symbols
(76 families: switches, sockets, light points, appliances). Load it with `symbol_set`, then place them as components.

### In pictures

![Favorites: your materials and families for every project](images/dlg-favorites.png)

*Favorites: your materials and families for every project.*

![Furniture families placed as components](images/furniture-3d.png)

![The same in plan](images/furniture-plan.png)

![A family on its own](images/family-chair.png)

---

## For agents

### `component` — Component (CM, Architecture > Component)

| Param | Type | Default | Meaning |
|---|---|---|---|
| `family` | string | required | The family's name. |
| `type` | string | the family's first type | |
| `at` | `[x,y]` | required | Point on the level. With a `host` plane or face, `[x,y,z]` is allowed. |
| `level` | name or id | lowest | |
| `angle` | degrees | `0` | Counter-clockwise. |
| `offset` | mm | the family's Default Elevation | Up from the level. |
| `mirrored` | bool | `false` | Flipped across its own x axis. |
| `params` | `{name: value}` | `{}` | **Instance** parameters. A type parameter is refused: *change it in its type, with `family`*. |
| `host` | `{level}` \| `{plane}` \| `{face: {element, face}}` | — | Place on a level, a reference plane, or a face (`exterior`/`interior` of a wall; `top`/`bottom` of a floor, ceiling or roof). |

```text
wall {"points": [[0,0],[0,6000],[8000,6000],[8000,0]], "closed": true, "type": "Exterior - 300mm"}
component {"family": "Table", "type": "1600 x 900", "at": [4000, 3000]}
component {"family": "Chair", "at": [3000, 3000], "angle": 90}
component {"family": "Bed", "type": "1800 x 2000", "at": [1500, 5000], "mirrored": true}
```

Returns `{"id": <component>}`. `modify {"id", "params": {...}}` merges instance parameters (`null` takes one back to the family's).

### `family` — Family Editor (Manage > Family Editor)

Makes or changes a family from JSON: `{name, category, parameters: [...], types: {...}, forms: [...], symbols: [...], …}`.

| Field | Meaning |
|---|---|
| `category` | `furniture`, `casework`, `plumbing`, `lighting`, `generic`, `door`, `window` |
| `parameters[]` | `{name, kind: length\|number\|integer\|angle\|area\|volume\|yesno\|material\|text\|url\|familytype, instance?, value?, formula?, group?}` |
| `types` | `{typeName: {parameter: value}}`. A blank type takes the family's values. |
| `forms[]` | `{profile: [[a,b],…] \| sketch \| circle, plane?: xy\|xz\|yz, from?, to, material?, visible?, void?, axis?, top?, sweep?}`: sizes are numbers, parameter names or formulas. |
| `delete_parameter`, `parameter` | Remove or change a parameter. |

```text
family {"name": "Stool", "category": "furniture", "parameters": [{"name": "Width", "kind": "length", "value": 400}, {"name": "Height", "kind": "length", "value": 450}, {"name": "Note", "kind": "text", "instance": true, "value": "Oak"}], "types": {"Small": {}, "Tall": {"Height": 700}}, "forms": [{"profile": [[-200,-200],[200,-200],[200,200],[-200,200]], "to": "Height"}]}
@s = component {"family": "Stool", "type": "Tall", "at": [6000, 1000]}
modify {"id": "@s", "params": {"Note": "Bar stool"}}
```

### Others

- `favorite {action?: list|save|load|delete, kind?: material|family, name?, as?, replace?, path?}`: the user's favorites file.
- `symbol_set {set: "arei", names?: en|nl|fr}`: loads the symbol families; reports `loaded` and `kept`.
- `edit_work_plane {ids, host}` moves components onto another host ([[Reference and Work Planes]]).
- `flip` turns **walls**, not components ([[Walls]]).
- `inspect` lists every family with its category, parameters and types.
