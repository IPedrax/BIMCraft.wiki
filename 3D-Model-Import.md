# 3D Model Import

Bring in **OBJ** (with its MTL colours) and **glTF 2.0** (`.gltf` with its buffers, or `.glb`) models.

---

## Using it

**Insert > Import 3D Model:** each object (an OBJ's `o` or `g`, a glTF's mesh node) becomes a **Generic Model family** of its name,
made of its triangles grouped by material, and is placed as a **component** on a level, standing on its base. Choose the **units**
(OBJ: m by default) and which axis is **up** (OBJ: y by default; glTF is always metres, y up). Colours become materials. **Left out,
and said:** lines and points, textures, Draco and meshopt compression, and an object past the family's triangle limit (it comes in as
numbered pieces).

---

## For agents

```text
import_mesh {"path": "box.obj", "units": "m", "at": [3000, 3000]}
```

`import_mesh {path, level?, at?, units?, up?}` returns `{components, families, left_out}`. Related: [[Components and Families]].
