# Reinforcement

Reinforcing bars (rebar) go inside a **beam, column, footing or floor**. You can draw a bar by hand, or let BIMCraft lay bars
by rules you set: how many, how thick, how far apart. It places them inside the cover and checks that they fit.

**On this page:** [Reinforce](#reinforce) · [Single bars](#single-bars) · [Presets](#presets) · [Bar schedules](#bar-schedules) · [For agents](#for-agents)

---

## Reinforce

<img src="images/icons/rebar.png" width="32" height="32" alt="Reinforce icon">

1. Select a beam, column, footing or floor.
2. On the **Structure** tab, click **Reinforce** (shortcut **RF**).
3. Fill in the dialog for that kind of host:
   - **Beam:** bottom and top bars (count, diameter), stirrups (diameter, spacing, closer at the ends), skin bars, hooks, bent-up bars.
   - **Column:** bars along each face, stirrups, ties, hooks, jogs.
   - **Footing:** a mesh in each direction.
   - **Floor:** bottom and top meshes.
   - For all: **cover**, **steel grade** (CA-50), **clearance** between bars.
4. Click **Apply**. If bars don't fit, it tells you what to change.

Reinforcing again **replaces** the bars it made and leaves any you drew by hand.

**Checks.** Choose **NBR 6118** to get notes where the bars fall short of the standard's usual limits (cover, bar sizes and
spacings, stirrups, least and most steel). They are **notes**, never refusals, and the numbers are typed from handbooks: check
them against a copy of the standard before relying on them.

In 3D bars are drawn as tubes **inside** their host (hide the host to see them). A section draws the bars it cuts as dots.

## Single bars

`rebar` makes one bar, or a layer of bars, along points you give. Use it for anything the rules don't cover.

## Presets

Save the settings you use again as a **reinforcement preset** (per kind of host), and apply it to many elements at once.

## Bar schedules

A schedule of **Rebar** lists grade, diameter, length, count and weight (steel at 7850 kg/m³). Grouped, it is a **bar
schedule**. See [[Schedules]].

### In pictures

![The Reinforce window for a beam](images/dlg-reinforce.png)

*The Reinforce window for a beam.*

![A beam reinforced by rules, with the beam hidden to show its bars](images/rebar-3d.png)

---

## For agents

### `rebar`

| Param | Type | Default | Meaning |
|---|---|---|---|
| `points` | `[[x,y,z], …]` | required | The bar's centre line in mm (z over the level). |
| `diameter` | mm | required | 3 to 100. |
| `host` | id | — | The beam, column, footing or floor. |
| `grade` | string | `CA-50` | |
| `layer` | string | — | |
| `closed` | bool | `false` | A hoop. |
| `count`, `step` | number, `[dx,dy,dz]` | — | `count` bars (up to 1000), each `step` from the last. |

### `reinforce`

`{host | hosts: [ids], preset?, cover?, grade?, grade_stirrup?, clearance?, …}` plus the host's own keys:

- **Beam:** `bottom`/`top` `{count, diameter, hook?}`, `bottom.bent`, `stirrup {diameter, spacing, ends?, hook?}`, `skin`, `anchor`.
- **Column:** `bars {diameter, x?, y?, hook?, jog?}` (round: `count`), `stirrup`, `ties`, `anchor`.
- **Footing:** `mesh {x?, y?: {diameter, spacing}, hook?}`.
- **Floor:** `bottom`/`top {x?, y?: {diameter, spacing}, hook?}`.
- `check: "NBR 6118"` with `aggressiveness` 1 to 4 and `fck` (MPa) adds `notes`.
- `hosts` arms up to 1000 elements (20,000 bars in all); if one refuses, none is armed.

Returns `ids`, `count`, `hosts`, `removed`, `weight_kg`, `notes`.

### `reinforcement_preset`

`{name?, kind?: beam|column|footing|floor, params?, rename?, delete?}`; without `name` it lists them.

```text
@b = beam {"points": [[0,0],[4000,0]], "type": "Beam 200 x 500", "offset": 3000}
rebar {"points": [[100,0,2650],[3900,0,2650]], "diameter": 16, "host": "@b.ids.0"}
rebar {"points": [[100,-50,2550],[100,50,2550],[100,50,2950],[100,-50,2950]], "diameter": 8, "host": "@b.ids.0", "closed": true, "count": 5, "step": [200,0,0]}
reinforcement_preset {"name": "Typical beam", "kind": "beam", "params": {"cover": 25, "bottom": {"count": 3, "diameter": 16}, "top": {"count": 2, "diameter": 10}, "stirrup": {"diameter": 6.3, "spacing": 150}}}
@b2 = beam {"points": [[0,2000],[4000,2000]], "type": "Beam 200 x 500", "offset": 3000}
reinforce {"host": "@b2.ids.0", "preset": "Typical beam", "check": "NBR 6118", "aggressiveness": 2, "fck": 25}
schedule {"category": "rebar"}
```

IFC writes each bar as `IfcReinforcingBar` aggregated to its host. Related: [[Structure]], [[Schedules]].
