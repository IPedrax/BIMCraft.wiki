# Adaptive Components

An **adaptive family** is a component whose **points** you place one by one, and whose shape follows them. It is modelled and
placed as in Revit's *Generic Model Adaptive*: reference points on a work plane, some made **adaptive** and numbered, **lines**
through them, and **forms** made from the lines. Use it for panels on a facade, struts, brackets: anything that has to fit
between points on the model.

**On this page:** [Make an adaptive family](#make-an-adaptive-family) · [Place it](#place-it) · [Reshape it](#reshape-it) · [For agents](#for-agents)

---

## Make an adaptive family

In the **Family Editor**, open a 3D modelling view. Place **reference points** on a work plane, make some of them **adaptive** (they
are **numbered** 1, 2, 3…), draw **lines** through them, and build **forms** (an extrusion of the closed outline, for example).
Points can also be on a **curve** (halfway along a line, say). The family's parameters (a thickness) can drive forms. **Load into
Project** makes it the project's family.

## Place it

Choose the **Component** tool and the family, then **click its adaptive points in order**. Points snap to the model. The panel
is built through them, in its own axes. Each instance can have a different shape.

## Reshape it

Select an instance: each adaptive point has a **grip**. Drag one and the instance reshapes. In **Properties**, an adaptive point
shows its **Revit-style fields** (a point can also be associated with a family parameter).

---

## For agents

An instance holds its **frames** (origin and axes of each adaptive point) in its own axes. The commands:

| Command | Params |
|---|---|
| `adaptive_capture` | `{sources: [{id, host: {type: "frame", point} \| {type: face\|edge\|vertex, …}}]}`: captures project references as full world frames with persistent source identities. A snapshot, not a live constraint. |
| `adaptive_place` | `{family, type?, placements: [{adaptive: {frames, context?, bindings?}, at?, level?, angle?, offset?, params?}]}`: up to 1000 instances in one undo step. |
| `adaptive_move` | `{id, number, to: [x,y,z]}`: moves adaptive point `number` (what dragging its grip does). |
| `adaptive_evaluate` | `{id}`: exact local placement, ordered dependencies, valid geometry and diagnostics. |
| `component` | `{family, at, params?, adaptive?: {frames: {number: {origin, x, y, z}}, context?}}` also places one. |

```text
family {"name":"Adaptive panel","category":"generic","parameters":[{"name":"Thickness","kind":"length","instance":true,"value":60}],"types":{"A":{}},"adaptive":{"nodes":[{"id":"p1","name":"Placement 1","operation":{"kind":"point","host":{"type":"adaptive","number":1,"frame":{"origin":[0,0,0]},"orients":"instance"}}},{"id":"p2","name":"Placement 2","operation":{"kind":"point","host":{"type":"adaptive","number":2,"frame":{"origin":[1200,0,120]},"orients":"instance"}}},{"id":"p3","name":"Placement 3","operation":{"kind":"point","host":{"type":"adaptive","number":3,"frame":{"origin":[1200,900,240]},"orients":"instance"}}},{"id":"p4","name":"Placement 4","operation":{"kind":"point","host":{"type":"adaptive","number":4,"frame":{"origin":[0,900,0]},"orients":"instance"}}},{"id":"outline","name":"outline","operation":{"kind":"polyline","points":["p1","p2","p3","p4"],"closed":true}},{"id":"panel","name":"panel","operation":{"kind":"extrude","chain":"outline","distance":"Thickness"}},{"id":"reference","name":"reference","operation":{"kind":"line","a":"p1","b":"p2"}},{"id":"midpoint","name":"midpoint","operation":{"kind":"point","host":{"type":"curve","curve":"reference","location":{"measurement":"normalized_length","value":0.5},"orientation":"project_interpolated_normals"}}}]}}
@a = component {"family": "Adaptive panel", "at": [0, 0]}
component {"family": "Adaptive panel", "at": [1800, 0], "params": {"Thickness": 120}, "adaptive": {"frames": {"3": {"origin": [1200, 900, 500]}}, "context": "Warped panel, independent placement"}}
adaptive_evaluate {"id": "@a"}
adaptive_move {"id": "@a", "number": 3, "to": [1200, 900, 400]}
```

A family's adaptive definition is `family {adaptive: {nodes: [...]}}`: nodes have persistent family-local string ids (`p1`, `outline`)
and an `operation` (`point`, `polyline`, `line`, `extrude`…); a node's `host` is `{type: "adaptive", number, frame}` or
`{type: "curve", curve, location}`. The full design is in `docs/areas/adaptive-families.md` in the repository. Related:
[[Components and Families]].
