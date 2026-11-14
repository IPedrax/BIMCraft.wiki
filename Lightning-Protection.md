# Lightning Protection

Air terminals, down conductors, earthing electrodes, inspection boxes and earthing conductors, in the vocabulary of **NBR 5419**
(*captor, condutor de descida, haste de aterramento, caixa de inspeção, condutor de aterramento*). Revit has no such tab, so
these tools are BIMCraft's own, with free shortcut letters.

**On this page:** [The tools](#the-tools) · [For agents](#for-agents)

---

## The tools

**Lightning Protection** tab:

| Tool | Shortcut | What it is |
|---|---|---|
| **Air Terminal** | AT | A Franklin rod on the roof: 500, 1000 or 2000 mm high. A component. |
| **Down Conductor** | DC | A run that stands **upright** down a wall (click the **same point twice**, give two heights). Round (*Steel 8*, *Copper 8*) or a flat strip (*Flat 25 x 3*). |
| **Earthing Electrode** | EG | A rod driven 2.4 or 3 m into the ground. |
| **Inspection Box** | IB | A round box over the earthing. |
| **Earthing Conductor** | GC | The **ring or mesh**, usually **under** the level (a negative height). *Copper 9*, *Steel 8*. |

Conductors belong to a named **system**; IFC carries it as an `IfcSystem`.

### In pictures

**The Lightning Protection tools: the Tools palette (BIMCraft look) and the ribbon (Rev look)**

| Tools palette | Ribbon |
|---|---|
| ![The Lightning Protection tools: the Tools palette (BIMCraft look) and the ribbon (Rev look)](images/palette-lightning-protection.png) | ![The Lightning Protection tools: the Tools palette (BIMCraft look) and the ribbon (Rev look)](images/ribbon-lightning-protection.png) |

---

## For agents

```text
component {"family": "Air Terminal", "type": "2000", "at": [0, 0]}
down_conductor {"points": [[0,0],[0,0]], "type": "Copper 8", "offset": 0, "end_offset": 6000, "system": "SPDA 1"}
ground_conductor {"points": [[0,0],[8000,0],[8000,6000],[0,6000]], "closed": true, "type": "Copper 9", "offset": -600}
component {"family": "Earthing Electrode", "type": "2400", "at": [0, 0]}
component {"family": "Inspection Box", "type": "250", "at": [500, 0]}
```

`down_conductor` (DC) and `ground_conductor` (GC) take the run params of `pipe` ([[Plumbing and HVAC]]). Fixtures are
components of the families *Air Terminal* (`500`/`1000`/`2000`), *Earthing Electrode* (`2400`/`3000`) and *Inspection Box*
(`250`/`300`). Related: [[Electrical]], `dps_check` ([[Engineering Checks]]).
