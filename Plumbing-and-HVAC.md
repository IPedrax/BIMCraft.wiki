# Plumbing and HVAC

Pipes, ducts, plumbing fixtures, fittings and valves, grouped in **systems** (*Água fria*, *Esgoto*, *Supply air*). Pipes and ducts
are **runs**, like beams: straight, from one point to another, at a height over the level at each end.

**On this page:** [Pipe](#pipe) · [Duct](#duct) · [Fixtures, fittings, accessories](#fixtures-fittings-accessories) · [Pipe network](#pipe-network) ·
[For agents](#for-agents)

---

## Pipe

<img src="images/icons/pipe.png" width="32" height="32" alt="Pipe icon">

1. **Plumbing** tab, **Pipe** (shortcut **PI**).
2. Pick the type: *PVC 25*, *PVC 50*, *PVC 110* or *Copper 22*. A pipe is **round**; its width is its outside diameter.
3. Set in the Options Bar: **Justification** (the middle by default) and the **height over the level**. In Properties, set its
   **two heights** (start and end): a **drain falls** (start higher than end), a **riser rises**.
4. Click its start and end, or a chain of points.
5. Name its **system** in Properties (*Esgoto*, *Água fria*). IFC carries each system as an `IfcSystem` with its pipes assigned.

**A riser** stands upright: click the **same point twice** and give two heights.

**Edit Type** sets its diameter, whether it's round, and its material. A section cuts a pipe in a **ring** (an ellipse if oblique).

![The Pipe tool](https://raw.githubusercontent.com/IPedrax/BIMCraft/main/docs/images/plumbing-pipe-tool.png)

## Duct

Works exactly like a pipe, in the **Duct** tool (**DU**): round, or **rectangular** with a width across and a depth. Types:
*Rectangular 400 x 300*, *Rectangular 600 x 400*, *Round 300*. Systems: *Supply air*, *Exhaust*.

## Fixtures, fittings, accessories

On the Plumbing tab: **Plumbing Fixture (PX)**, **Pipe Fitting (PF)**, **Pipe Accessory (PA)**. Each is a **component** of a family
whose category says what it is. Click where it goes; the Type Selector lists only families of that kind; **Space** turns it.

A new project has a WC, washbasin, bathtub, kitchen sink, shower, floor drain, elbow 90, tee and gate valve. Fixtures carry
**connectors** (waste, cold, hot) so the pipe network can see them. See [[Components and Families]].

## Pipe network

The pipe network is **worked out from the model**, never stored: where pipes' ends and fixtures' connectors meet (within a
tolerance, 1 mm by default). A pipe's end on another pipe's length splits it into two edges. Use it to check that pipes
connect.

### In pictures

**The Plumbing tools: the Tools palette (BIMCraft look) and the ribbon (Rev look)**

| Tools palette | Ribbon |
|---|---|
| ![The Plumbing tools: the Tools palette (BIMCraft look) and the ribbon (Rev look)](images/palette-plumbing.png) | ![The Plumbing tools: the Tools palette (BIMCraft look) and the ribbon (Rev look)](images/ribbon-plumbing.png) |

![Pipes, fixtures, a duct, a conduit and a cable tray, with the walls hidden](images/mep-3d.png)

![The same in plan](images/mep-plan.png)

---

## For agents

### `pipe` (PI), `duct` (DU)

| Param | Type | Default | Meaning |
|---|---|---|---|
| `points` | `[[x,y], …]` | required | One run per segment. The **same point twice** with two heights makes one stand upright. |
| `closed` | bool | `false` | |
| `type` | string | first of its kind | Pipe: `PVC 25`, `PVC 50`, `PVC 110`, `Copper 22`. Duct: `Rectangular 400 x 300`, `Rectangular 600 x 400`, `Round 300`. |
| `level` | name or id | lowest | |
| `offset` | mm | `0` | Height over the level at the start. |
| `end_offset` | mm | `offset` | At the end (single segment): a drain falls, a riser rises. |
| `justify` | `top`\|`centre`\|`bottom` | `centre` | |
| `system` | string | — | `"Água fria"`, `"Esgoto"`, `"Supply air"`. |

```text
pipe {"points": [[0,0],[3000,0]], "type": "PVC 50", "offset": 2800, "end_offset": 2700, "system": "Esgoto"}
pipe {"points": [[3000,0],[3000,0]], "type": "PVC 110", "offset": 2700, "end_offset": 0, "system": "Esgoto"}
pipe {"points": [[0,500],[4000,500]], "type": "Copper 22", "offset": 2600, "system": "Água fria", "justify": "top"}
component {"family": "WC", "at": [500, 1500]}
component {"family": "Washbasin", "type": "600 x 450", "at": [1500, 1500]}
component {"family": "Gate Valve", "type": "25", "at": [2000, 500], "offset": 2600}
duct {"points": [[0,3000],[5000,3000]], "type": "Rectangular 400 x 300", "offset": 2500, "system": "Supply air"}
network {}
```

### `network {system?, level?, tolerance?}`

Replies `nodes` (where things meet) and `edges` (`{pipe, from, to, length}`). `system` keeps one system's pipes; `level` one
level's; `tolerance` 1 to 50 mm. A fitting's or valve's connectors are joined through it; a fixture's are not.

Related: [[Components and Families]], [[Engineering Checks]] (`drain_size`, `vent_size`, `water_size`), [[Schedules]].
