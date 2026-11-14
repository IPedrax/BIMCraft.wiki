# Engineering Checks

Calculators that size or check an installation by a technical standard. They **change nothing** in the model: they take
numbers (or read the model) and answer. Most follow **Brazilian standards (NBR)**, plus a few from the fire brigade and
utilities. They are an aid, not a certified calculation: the tables are typed from published sources, **each answer names its
source**, and you must check them against the standard in force before relying on them.

**On this page:** [Electrical](#electrical) · [Plumbing and drainage](#plumbing-and-drainage) · [Fire](#fire) · [For agents](#for-agents)

---

## Electrical

| Check | Command | What it answers |
|---|---|---|
| **Size a circuit** | `circuit` | A circuit's breaker and wires by **NBR 5410**. |
| **Conduit fill** | `conduit_fill` | How full a conduit is for a given cable (at most 53 % for one cable, 31 % for two, 40 % for three or more), or the smallest conduit that fits. |
| **Residential load points** | `load_points` | The lighting and outlets (TUG) a dwelling's rooms need, NBR 5410 item 9.5.2. |
| **Residual-current protection** | `dr_check` | Which circuits need a 30 mA residual-current device (DR). |
| **Surge protection** | `dps_check` | When a surge protective device (DPS) is required, where, its connection and currents. |
| **Demand and service category** | `demand` | An installation's demand (kVA) and the category of service by a **utility's own** standard: CPFL, Enel or Celesc. |

## Plumbing and drainage

| Check | Command | What it answers |
|---|---|---|
| **Sanitary drain** | `drain_size` | A drain's DN by fixture units, **NBR 8160**: a branch, a main (by slope) or a stack (by floors). |
| **Sanitary vent** | `vent_size` | A vent's DN by the units it vents. |
| **Cold water pipes** | `water_size` | The design flow of the fixtures, the smallest DN by speed, and head loss by Darcy-Weisbach, **NBR 5626**. |
| **Water reservation** | `reservoir_size` | The reservoir volume and refill flow, NBR 5626:2020. |
| **Storm drain** | `storm_size` | A downpipe or horizontal drain for a roof's rain, **NBR 10844** (Manning). |
| **Bathroom volumes** | `bath_volumes` | Whether electrical items stand in permitted volumes of a bathroom. |

## Fire

**Hydrants** (`hydrant_size`): the system type and fire reserve by occupation and area, and a hydrant's flow, nozzle head and
head loss, by **IT 22/2025** (CBPMESP, with Hazen-Williams).

## How to use them

In the desktop, run them from **Manage** (or **Find**, Ctrl+K). An agent calls them with JSON.

---

## For agents

Every answer includes `source` information. A blank in a standard's table means *not allowed*; a value outside the data is
`pending` or an error, never guessed.

```text
conduit_fill {"section": 2.5, "phases": "FN", "circuits": 2}
drain_size {"fixtures": {"wc": 1, "lav": 2, "shower": 1}, "role": "branch"}
drain_size {"units": 24, "role": "main", "slope": 0.01}
vent_size {"units": 10, "wc": true}
hydrant_size {"column": 2, "area": 800}
hydrant_size {"type": "2", "inside": 63, "length": 40, "rise": 3000}
load_points {"rooms": [{"name": "Living", "area": 24, "perimeter": 20000}, {"name": "Kitchen", "area": 9, "perimeter": 12000, "kind": "kitchen"}]}
dr_check {"circuits": [{"name": "Bathroom outlets", "points": [{"place": "bath", "kind": "outlet"}]}, {"name": "Bedroom lights", "points": [{"place": "dry", "kind": "lighting"}]}]}
dps_check {"region": "AQ2", "overhead": true, "earthing": "TN-S", "system": "127/220"}
demand {"utility": "CPFL", "building": "residential", "system": "127/220", "area": 120, "outlets": 20, "lighting_points": 12}
water_size {"fixtures": {"wc": 1, "lav": 1, "shower": 1}, "dn": 25, "length": 12}
reservoir_size {"people": 4, "per_person_l": 150, "days": 1}
storm_size {"kind": "downpipe", "area": 80, "rainfall": 150, "gutter": 70, "length": 3000}
storm_size {"kind": "horizontal", "area": 80, "slope": 0.01}
```

### Parameters

| Command | Params |
|---|---|
| `conduit_fill` | `{section (mm²), phases?: FN\|FF\|3F\|3FN, circuits?, reduced_neutral?, family?: pvc-thread\|pvc-solder\|steel-heavy\|steel-rir, size?}`. Data covers 750 V flexible PVC cable of 0.5 to 240 mm²; above that is `pending`. |
| `drain_size` | `{units?, fixtures?: {wc, lav, sink, shower, laundry}, role?: branch\|main\|stack, slope?, floors?, min_dn?}`. Replies `dn`, `capacity`, `minimum_dn`. |
| `vent_size` | `{units, wc?, stack_dn?, length?, trap_dn?}`. |
| `hydrant_size` | `{column?: 1-5, area?, type?: "1"\|"2"\|"3"\|"4-40"\|"4-65"\|"5", hydrants?, inside?, nominal?, material?, length?, rise?}` (`type` is a **string**). |
| `load_points` | `{rooms?: [{name, area (m²), perimeter (mm), kind?, points?}], alternative?, standard?}`; without `rooms`, reads the model. |
| `dr_check` | `{circuits: [{name, points: [{place, kind, rating?, height?, outdoor?}], residual?, it_continuity?}], building?, standard?}`. |
| `dps_check` | `{region: AQ1\|AQ2\|AQ3, overhead?, accepted_risk?, risk_to_people?, purpose?, earthing?, uo?, system?, neutral?, phases?, signal_lines?}`. |
| `demand` | `{utility: CPFL\|ENEL\|CELESC, building?, system?, area?, outlets?, lighting_points?, heaters?, stoves?, air_conditioners?, motors?, …}`. |
| `water_size` | `{fixtures?, flow?, method?: weights\|sum, dn?, length?, fittings?, pressure?, rise?}`. |
| `reservoir_size` | `{daily_l? \| people?, per_person_l?, days?, fire_l?, house?, …}`. The standard gives no litres per person: it's the project's assumption, and the reply says so. |
| `storm_size` | `{kind: downpipe\|horizontal, area?, rainfall?, flow?, outlet?, gutter?, length?, slope?, inside?}`. A downpipe **requires** `gutter` (50 to 100 mm); rainfall above the default 150 mm/h needs `rainfall` over 100 m². |
| `bath_volumes` | `{fixture: {outline?, shower?, floor?, rim?}, things: [{name?, kind, at: [x,y,z], ip?, …}]}`. |
| `demand_factors` | `{class?, factor?, delete?}`: the project's demand factors by classification. |

Related: [[Electrical]], [[Plumbing and HVAC]].
