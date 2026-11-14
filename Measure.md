# Measure

A ruler between two points. It changes nothing.

**On this page:** [Measure](#measure-1) · [For agents](#for-agents)

---

## Measure

<img src="images/icons/measure.png" width="32" height="32" alt="Measure icon">

1. **Annotate > Measure (ME)**.
2. Click two points. A ruler with graduations lies between them, reading its **length**, its **angle** (from east,
   counter-clockwise) and its parts along **x and y**.
3. **Esc** takes the ruler away; **Esc** again leaves the tool.

In the **3D view**, Measure takes a chain of points (corners, edges, middles of edges, points on a face): each segment's
length at its middle, the total, and, for three or more in one plane, the **area**. **Enter** ends a chain.

---

## For agents

```text
measure {"from": [0, 0], "to": [8000, 6000]}
```

Reply: `{length, dx, dy, angle}` in mm and degrees. No model change. Related: [[Dimensions]].
