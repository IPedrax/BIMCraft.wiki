# Data Cabling

Data outlets, voice outlets, racks, patch panels and structured cabling, in the vocabulary of **NBR 14565** (*lógica, dados e
voz*). Cable trays are the Electrical tab's.

**On this page:** [The tools](#the-tools) · [For agents](#for-agents)

---

## The tools

**Data** tab:

| Tool | Shortcut | What it is |
|---|---|---|
| **Data Outlet** | DT | A plate with its jacks cut in. Low 300 or Medium 1100 mm. |
| **Voice Outlet** | VO | The same, for telephones. |
| **Rack** | RK | A floor rack: 600 x 800, 600 x 1000 or 800 x 1000. |
| **Patch Panel** | PB | 24 or 48 ports. |
| **Cabling** | CB | A run, round: *Cat6*, *Cat6A* or *Optical 3*, in a named **system** (a link, a network). |
| **Cable Tray** | CT | The Electrical tab's. |

IFC writes them as `IfcOutlet` (data and telephone), `IfcCommunicationsAppliance` and, for the rack, a building element proxy.

### In pictures

**The Data tools: the Tools palette (BIMCraft look) and the ribbon (Rev look)**

| Tools palette | Ribbon |
|---|---|
| ![The Data tools: the Tools palette (BIMCraft look) and the ribbon (Rev look)](images/palette-data.png) | ![The Data tools: the Tools palette (BIMCraft look) and the ribbon (Rev look)](images/ribbon-data.png) |

---

## For agents

```text
component {"family": "Rack", "type": "600 x 800", "at": [1000, 1000]}
component {"family": "Patch Panel", "type": "24 ports", "at": [1000, 1500]}
component {"family": "Data Outlet", "type": "Low 300", "at": [2000, 1500]}
component {"family": "Voice Outlet", "at": [2500, 1500]}
cabling {"points": [[1000,1500],[2000,1500]], "type": "Cat6", "offset": 300, "system": "Network 1"}
```

`cabling` (CB) takes the run params of `pipe` ([[Plumbing and HVAC]]). Related: [[Electrical]], [[Components and Families]].
