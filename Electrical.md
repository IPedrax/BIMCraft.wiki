# Electrical

Conduits, cable trays, wires, distribution boards, outlets, switches and luminaires, with the project's **voltages**,
**distribution systems** and **wire types**. Runs are the same as on the Plumbing tab; devices are components with
**connectors** (voltage, poles, load).

**On this page:** [Conduit, cable tray, wire](#conduit-cable-tray-wire) · [Equipment and devices](#equipment-and-devices) ·
[Electrical settings](#electrical-settings) · [Panels](#panels) · [For agents](#for-agents)

---

## Conduit, cable tray, wire

**Electrical** tab: **Conduit (CN)**, **Cable Tray (CT)**, **Wire (EW)**. Each takes two clicks or a chain, at a height over the
level at each end, in a named **system** (a circuit: *Circuito 3*) that IFC carries as an `IfcSystem`.

- A **conduit** (eletroduto) and a **wire** are round. Types: *PVC 20/25/32*, *Steel 25*; *Wire 2.5/4/6*.
- A **cable tray** (eletrocalha) has a width and depth: *Perforated 100 x 50*, *200 x 50*, *300 x 100*.

## Equipment and devices

**Electrical Equipment (EE)**, **Device (DV)** (outlets and switches), **Lighting Fixture (LF)**. Click where it goes; **Space** turns
it. Each type has a **mounting height** (an outlet's 300, 1100 or 2100 mm to its centre; a luminaire hangs from the slab).
`inspect` warns of a device with no connector.

## Electrical settings

<img src="images/icons/wire.png" width="32" height="32" alt="Electrical settings icon">

**Manage > Electrical Settings** edits, in one dialog, three lists (one undo step on Apply):

| List | What it is |
|---|---|
| **Voltages** | Each with the band a device may read within (127 V, 220 V, 230 V, 277 V, 380 V, 400 V, 480 V). |
| **Distribution systems** | Phases, wires and the voltages each supplies: 230/400 V, 127/220 V, 220/380 V, 277/480 V. |
| **Wire types** | Material, insulation, temperature and an ampacity for each section in mm²: copper PVC 70 °C and XLPE/EPR 90 °C (NBR 5410 tables), THHN and THW (NEC; AWG sizes kept in mm²). The ampacities are typed from the tables and **unchecked**. |

## Panels

A **distribution board** has a distribution system, a **main breaker** (A), its **slots** (single-pole breakers), and the board
that **supplies** it. Boards make a tree; a supply loop is refused. Make a **circuit** (`circuit`) from devices on a board: it
picks a standard breaker for the load, and sizes wires by NBR 5410.

### In pictures

**The Electrical tools: the Tools palette (BIMCraft look) and the ribbon (Rev look)**

| Tools palette | Ribbon |
|---|---|
| ![The Electrical tools: the Tools palette (BIMCraft look) and the ribbon (Rev look)](images/palette-electrical.png) | ![The Electrical tools: the Tools palette (BIMCraft look) and the ribbon (Rev look)](images/ribbon-electrical.png) |

![Manage > Electrical Settings: voltages, distribution systems, wire types](images/dlg-electrical-settings.png)

*Manage > Electrical Settings: voltages, distribution systems, wire types.*

![A conduit, a cable tray, a board and a luminaire among other services](images/mep-3d.png)

---

## For agents

### `conduit` (CN), `cable_tray` (CT), `wire` (EW)

Same params as `pipe` ([[Plumbing and HVAC]]): `{points, closed?, type?, level?, offset?, end_offset?, justify?, system?}`.

```text
conduit {"points": [[0,4000],[4000,4000]], "type": "PVC 25", "offset": 2700, "system": "Circuito 1"}
cable_tray {"points": [[0,4500],[4000,4500]], "type": "Perforated 200 x 50", "offset": 2900}
wire {"points": [[0,5000],[3000,5000]], "type": "Wire 2.5", "offset": 2700, "system": "Circuito 1"}
@db = component {"family": "Distribution Board", "type": "12 circuits", "at": [100, 5500]}
component {"family": "Outlet", "type": "Low 300", "at": [1000, 5900]}
component {"family": "Switch", "at": [1500, 5900]}
component {"family": "Ceiling Luminaire", "type": "300", "at": [2000, 5000]}
panel {"id": "@db", "distribution": "230/400 V", "mains": 63, "slots": 12}
panel {}
```

### `panel {id?, distribution?, mains?, slots?, supply_from?}`

Sets a board's data; `""` takes a value away. Without `id`, lists the boards with what each feeds (`circuits`, `current_a`,
`demand_va`, `installed_va`). A board's `12 circuits` etc. are its **size**, not its slots.

### `circuit`

`{devices: [ids], panel: id, name?, number?, rating?, poles?, voltage?, classification?, demand_factor?, wires?}` makes a
circuit; `{id, …}` changes one; `{id, add?, remove?}` its devices; `{id, delete}` removes it. `wires`: `{hot: {wire_type, section}, neutral?, ground?}`.

### Settings: `voltage`, `distribution_system`, `wire_type`

Each with no params lists the project's; with a name and fields, adds or edits one.

```text
voltage {}
distribution_system {}
wire_type {}
```

Related: [[Engineering Checks]] (`circuit` sizing, `conduit_fill`, `dr_check`, `dps_check`, `demand`, `load_points`),
[[Lightning Protection]], [[Data Cabling]], `panel_schedule` ([[Schedules]]).
