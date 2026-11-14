# Project Settings

Units, language, the technical standard, and where the project lies on the map.

**On this page:** [Units](#units) · [Language](#language) · [Technical standard](#technical-standard) · [Coordinates and location](#coordinates-and-location) · [For agents](#for-agents)

---

## Units

**Manage > Project Units (UN):** millimetres, centimetres, metres, fractional inches, decimal feet, or feet and fractional inches
(to 1/16"); areas in m² or ft². Dimensions, spot elevations, room areas, schedules, Properties and the Options Bar follow. A
length typed with its own unit (`3 m`, `10' 6 1/2"`) reads as that. **The model, files and every command stay in millimetres.**

## Language

- **Interface language:** *View > User Interface > Language*: English, Português (Brasil), Español, Čeština, Français, Deutsch,
  Nederlands, Italiano, Polski, Tiếng Việt, 简体中文, 繁體中文. Starts in your system's language.
- **Project language:** **Manage > Project Language**: English, Português, Español, Svenska, Čeština, Français, Deutsch,
  Nederlands, Italiano, Polski or Tiếng Việt. It decides what the **drawings print** (UP/DN on stairs, SCALE in the title block,
  schedule headings) and how **new** levels, views, sheets and rooms are named. What's already named stays.

## Technical standard

**Manage > Technical Standards**: NBR, ISO, ANSI, EU or JIS. See [[Line Weights and Object Styles]].

## Coordinates and location

BIMCraft separates three things Revit mixes up:

- **Project Base Point:** a reference you can put anywhere; it never moves geometry.
- **Survey Point:** a control point with **map coordinates** (east, north, elevation) given by the active **location**. Moving it keeps
  the building where it is in the world (or, with *move: system*, carries the shared system with it).
- **Locations (sites):** named positions of the building, each with east, north, elevation, **angle to true north** and a
  grid-to-ground **scale**. The active one is the **georeference** IFC writes; it needs no map system.

The whole story, with the Location window, map systems and spot coordinates: **[[Coordinates and Location]]**.

Geometry stays near the internal origin. **Rotate Project North** turns the whole model. **Specify Coordinates at a Point** sets
the site so a point reads given map numbers. **Convert Coordinates** converts points between internal, base, shared and WGS84.

### In pictures

**The Manage tools: the Tools palette (BIMCraft look) and the ribbon (Rev look)**

| Tools palette | Ribbon |
|---|---|
| ![The Manage tools: the Tools palette (BIMCraft look) and the ribbon (Rev look)](images/palette-manage.png) | ![The Manage tools: the Tools palette (BIMCraft look) and the ribbon (Rev look)](images/ribbon-manage.png) |

![Manage > Technical Standards](images/dlg-technical-standards.png)

*Manage > Technical Standards.*

---

## For agents

```text
units {"length": "ft-in"}
units {"length": "mm"}
language {"code": "pt"}
language {"code": "en"}
standard {"set": "iso"}
georeference {"crs": "EPSG:31983", "eastings": 333000000, "northings": 7394000000, "rotation": 0}
location {"name": "Site A", "east": 333000000, "north": 7394000000, "elevation": 760000, "angle": 0}
coordinates {}
```

| Command | Params |
|---|---|
| `units` (UN) | `{length?: mm\|cm\|m\|in\|ft\|ft-in}` |
| `language` | `{code?: en\|pt\|es\|sv\|cs\|fr\|de\|nl\|it\|pl\|vi}` |
| `standard` | `{set?: nbr\|iso\|ansi\|eu\|jis, adapt_*?}` |
| `georeference` | `{crs?, eastings?, northings?, height?, rotation?, scale?, description?, …, clear?}`: IFC's map conversion; `crs` an EPSG code. Lengths mm. |
| `location` | `{name?, east?, north?, elevation?, latitude?, longitude?, angle?, scale?, crs?, rename?, activate?, delete?, shift?}` |
| `coordinates` | `{base?, survey?, move?: point\|system, acquire?, reset?}` |
| `specify_coordinates` | `{at, on?, level?, east, north, elevation, angle?}` |
| `rotate_project_north` | `{angle?, true_north?, about?}` |
| `convert_coordinates` | `{points, from, to, location?}` with `internal\|base\|shared\|wgs84` |

Related: [[Tags and Spot Elevations]] (spot coordinates), [[Linked Models]] (`by: shared`).
