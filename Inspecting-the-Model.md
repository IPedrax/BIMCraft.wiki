# Inspecting the Model

Ways to look at what a project holds: an overview, a list of elements, the library, and pictures. Agents lean on these to check
their work.

---

## In the app

- **Properties** shows an element's values; **IDs of Selection** lists ids and GUIDs ([[Selecting]]).
- **Schedules** list elements and their values ([[Schedules]]).
- **Project Browser** lists views, sheets, schedules and families.
- **Warnings** (a room not enclosed, a device with no connector, a redundant room) show in the status bar and in `inspect`.

---

## For agents

```text
wall {"points": [[0,0],[0,6000],[8000,6000],[8000,0]], "closed": true, "type": "Exterior - 300mm"}
door {"at": [2000, 0]}
room {"point": [4000, 3000], "name": "Living"}
inspect {"brief": true}
elements {"category": "wall"}
elements {"category": "door", "field": "Mark", "value": "1"}
library {"kind": "type:wall"}
render {"view": "Level 1", "path": "plan.png"}
render {"view": "{3D}", "azimuth": -45, "elevation": 30, "path": "3d.png"}
render {"family": "Chair", "mode": "3d", "path": "chair.png"}
```

| Command | Params and reply |
|---|---|
| `inspect` | `{brief?}`: `levels`, `counts` (by category), `types`, `families`, `materials`, `phases`, `warnings`, `history` (undo steps). `brief` leaves the library as its size. MCP: `inspect_model`. |
| `elements` | `{category?, level?, field?, value?, limit?, offset?}`: each element's `id`, `guid`, fields and derived values (`length`, `height`, `area_m2`, `volume_m3`…). What an element points at is held by GUID. `field`/`value` finds elements holding a value. MCP: `query_elements`. |
| `library` | `{kind?, name?}`: the library with ids and GUIDs: types (`type:wall`…), materials, families, parameters, filters, templates, phases, options; `parts` (layers, forms, symbols). |
| `render` | `{view?, ceiling?, width?, height?, azimuth?, elevation?, eye_elevation?, path?}`: a PNG of a plan (`ceiling` for the reflected ceiling plan), section, elevation, sheet (by number) or `{3D}`; or `{family, type?, mode?: 3d\|plan\|elevation, wall_thickness?}` a family on its own. Without `path` the PNG comes back as `pngBase64`. |

Wherever a command takes an element, its **id or its GUID** works; wherever it takes a library entry by name, its GUID does too.
**Look at what you make:** render the plan, a section and the 3D view and check them before saying you're done. See
[[Working with Agents]].
