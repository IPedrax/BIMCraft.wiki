# Point Clouds

Bring in **laser scans** to draw over or check against.

---

## Using it

**Insert > Point Cloud:** pick a **PTS, XYZ, PLY, LAS or E57** file (E57 scans are placed by their pose; a list of files of one scan's
stations comes in as one). Choose the **units** of its coordinates (m by default) and a **spacing**: one point is kept in each cube
that wide (in mm) to keep it light. Its middle goes on the point you give, its foot on the level; or **origin: file** (where the
file's coordinates put it) or **shared** (where the map's do). A **section box** in 3D can cut a scan's floors and ceilings away to
show its walls ([[3D View]]). A **High Contrast** colour option helps read scans.

---

## For agents

```text
point_cloud {"path": "scan.xyz", "units": "m", "spacing": 50, "name": "Room scan"}
```

`point_cloud {path | cloud, name?, level?, at?, offset?, angle?, units?, spacing?, origin?, acquire?}` returns `{id, cloud, points, read,
origin}`. Related: [[CAD Import]], [[3D View]].
