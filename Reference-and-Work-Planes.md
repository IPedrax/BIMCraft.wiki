# Reference and Work Planes

A **reference plane** is a plane you draw to place things on. A **work plane** is the surface a tool draws on.

---

## Reference Plane

**Architecture > Reference Plane (RP):** click two points. Drawn in a plan it makes an **upright** plane through that line. Give it
a **name**. Components of a family that is **work-plane based** can be placed on it, and **move with it**; deleting the plane
deletes them. Tilt it for a sloped plane.

## Work plane

In a 3D view, **Work Plane** sets what the view draws on: a **level**, a **face** of the model, or **three points**, with an
**offset**. In the Family Editor, a form can be on any of the family's planes, and **Edit Work Plane** moves it to another.

### In pictures

![Work Plane: pick the plane you draw on](images/dlg-work-plane.png)

*Work Plane: pick the plane you draw on.*

---

## For agents

```text
reference_plane {"start": [0, 3000], "end": [8000, 3000], "name": "Mid axis"}
family {"name": "Shelf", "category": "casework", "options": {"work_plane_based": true}, "parameters": [{"name": "Width", "kind": "length", "value": 800}], "types": {"800": {}}, "forms": [{"profile": [[0,0],[800,0],[800,300],[0,300]], "to": 25}]}
component {"family": "Shelf", "at": [1000, 3000, 1200], "host": {"plane": "Mid axis"}}
work_plane {"level": "Level 2", "offset": 0}
```

- `reference_plane {start, end, up?: [x,y,z], name?, level?}`.
- The family must have `options: {work_plane_based: true}` (set in the Family Editor), else: *family isn't work plane-based*.
- `component {…, host: {level} | {plane: name|id|GUID} | {face: {element, face}}}`: on a plane, `at` is `[x, y]` taken straight onto it, or `[x, y, z]` along its normal.
- `edit_work_plane {ids, host}`: moves components, or a family's form or reference line, to another plane.
- `work_plane {view?, level? | points? | surface?, offset?}`.

Related: [[3D View]], [[Components and Families]].
