# Coordinates and Location

Where is this building in the world? This page covers the three points every project has, **locations** (sites) with their
map coordinates and true north, finding the right **map system** (EPSG) by the city's name, **spot coordinates** on plans, and
how all of it goes out to IFC.

BIMCraft follows Revit's Project Base Point, Survey Point and shared coordinates, but takes out the traps: everything is in
one window, every number can be typed, and every change is one undo step.

**On this page:** [The three points](#the-three-points) · [The Location window](#the-location-window) ·
[Locations](#locations) · [Points](#points) · [Map system](#map-system) · [Manage](#manage) · [Convert](#convert) ·
[Rotate Project North](#rotate-project-north) · [Spot coordinates](#spot-coordinates) · [In other places](#in-other-places) ·
[For agents](#for-agents)

---

## The three points

| Point | What it is | Moving it |
|---|---|---|
| **Internal Origin** | The file's own 0, 0, 0. Geometry is kept near it. | Never moves. |
| **Project Base Point** | A reference you choose, often a corner of the building. Elevations, spot coordinates and links can measure from it. | Moves no geometry. |
| **Survey Point** | A control point with **map coordinates** (east, north, elevation), usually a benchmark near the site. | Either the point alone, or with the map system (see [Points](#points)). |

**Shared coordinates** are the map coordinates of any point, worked out from the **active location**.

> **Why geometry stays near 0, 0.** A map northing can be 7 500 000 m. Graphics cards and geometry maths lose precision that
> far out, so the model stays small and map numbers only pass through the location's transform. You never have to move the
> building to the map.

To see the points in a plan, turn on **Site** in [[Visibility and Graphics]]. Click one to see it in Properties.

## The Location window

**Manage > Project Location > Location** (shortcut **LO**). The window is meant to answer "where is this building?" at a glance.

![The Location window: the summary above, the Locations tab below](images/dlg-location-locations.png)

**The summary**, always at the top:

- a **dial**: project north straight up, true north as the coloured arrow at its angle;
- the **active location**, which you can switch right there;
- the Survey Point's **East, North and Elevation** in large figures, in the map's own unit;
- the **angle** to true north;
- the **map system** as a chip (`EPSG:31983`) with its name;
- with a map system, the **latitude and longitude**.

Below it are five tabs: **Locations**, **Points**, **Map System**, **Manage**, **Convert**.

Everything in the window is a **draft** until **OK** or **Apply**, which make it one undo step named *Coordinates*. If
something is refused, the window stays open and says why.

## Locations

A **location** (Revit's *site*) is one position of the building in the world: the same house placed on two different plots,
or "as designed" and "as surveyed".

Each row is one location: an **Active** radio, the **name**, **East**, **North** and **Elevation** of the Survey Point, the
**angle** to true north, and the **scale** (ground to grid: 1, or the map projection's factor such as 0.9996). Type straight
into the table.

- **Add Location** copies the active one.
- **Delete** is off for the active location and for the last one.

To move every location by the same amount (the surveyor says "everything is 5 m higher"), use **Shift every location** on
the [Manage](#manage) tab.

## Points

The three points, each with its internal X, Y, Z (typed in the project's units) and its shared coordinates beside them,
worked out as you type.

![The Points tab](images/dlg-location-points.png)

**Moving the Survey Point** has two named choices, each saying what it does to the building:

- **Move the point only** (the default): the building stays where it is in the world; the point's map numbers change.
- **Move the shared coordinates with it**: the point keeps its map numbers; the building moves in the world.

### Specify Coordinates at a Point

On the [Manage](#manage) tab. You know the map coordinates of one corner from the survey:

1. Type its **East, North, Elevation** (and the **angle**, if you know it).
2. Click **Pick Point and Specify** (or press **CP** in a view). The window steps aside.
3. Click the point in the plan or 3D view. It snaps, and shows the coordinates it will get at the cursor. In a plan its height
   is what you snapped to: a wall's base, a floor's or roof's top, or the level.
4. The window comes back with the result worked out. Check it, then **OK**.

**Esc** (or **Back to Coordinates** in the Options Bar) returns without changing anything.

## Map system

A **map system** (a coordinate reference system, an EPSG code such as `EPSG:31983`, *SIRGAS 2000 / UTM zone 23S*) says what
your east and north mean, and lets BIMCraft give latitude and longitude.

![The Map System tab: the world map with the search above](images/dlg-location-map.png)

**You don't need to know the code.** Click the map system button and type where the site is: `são paulo`, `paulo brasil`,
`Lyon`, `Alemania`. Accents and language don't matter.

- **Places** lists each country or city found, with the systems surveys there use under it: the first is tagged
  **Recommended**, and each says why (the national grid, the national datum's zone, or WGS 84's zone).
- **Systems** lists EPSG's projected systems whose code or name matches.

Picking a system under a place also flies the map there. **Clear** takes the map system away.

The **world map** works offline: drag to pan, scroll to zoom. Every location is a pin (the active one coloured). Click the map,
or type latitude and longitude, then **Place by latitude and longitude** to put the Survey Point there.

A location doesn't need a map system: without one, shared coordinates are just numbers you typed.

## Manage

Folded cards, each opened with a click:

![The Manage tab](images/dlg-location-manage.png)

- **Specify Coordinates at a Point**: see [above](#specify-coordinates-at-a-point).
- **Shift every location**: adds the same east, north and elevation to every location.
- **Acquire Coordinates**: take the coordinates from a **linked model** or a **CAD drawing** placed in the project. There's a
  button for each link and drawing, and **Pick in the View**. The location is worked out so the link's origin has the link's
  map coordinates here and its true north agrees.
- **Reset Coordinates**: put the active location back on the internal origin. Links placed by base points or shared
  coordinates are pinned where they stand, so none moves.
- **Rotate Project North**: see below.

## Convert

A calculator that changes nothing: type a point and convert it between **internal**, **base** (from the Project Base Point),
**shared** (map) and **WGS84** (longitude, latitude). **Swap** and **Copy** are beside it.

![The Convert tab](images/dlg-location-convert.png)

## Rotate Project North

Drawings are usually drawn square to the building, not to north. **Rotate Project North** (**TN**, or Location > Manage) turns
the whole model so its axes change and nothing moves in the world.

1. The tool starts on the Project Base Point (**Place Centre** moves the centre).
2. Click the angle's start, then its end. The plan turns as a ghost, with project north and true north drawn from the centre.
3. Or type an angle in the Options Bar and press Enter, or click **Align with True North**.

It's one undo step.

**True North views.** A plan's Properties have **Orientation**: **Project North** (the building square to the sheet) or **True
North** (the plan turned to the map). Dimensions, text and section heads stay readable either way.

## Spot coordinates

A **spot coordinate** writes a point's north and east (and its elevation) on a plan, with a leader.

1. **Annotate > Dimension > Spot Coordinate** (**PC**).
2. Click the point (it snaps), then where the leader ends.

![A spot coordinate on the corner of the house](images/spot-coordinate.png)

It reads from the **Survey Point** by default (map coordinates in metres to four places, as a surveyor's CAD reads them out);
the type **Spot Coordinate - Project Base Point** reads from the base point instead. Its elevation is the top of what it's on.

Select it to switch **Leader** and **Has Shoulder** in Properties, and drag the leader's end. **Edit Type** opens every setting
Revit has: arrowhead, symbol (cross, target), text font and size, the **Coordinate Origin**, which values go on top and bottom
(north/south, east/west), indicators (`N`, `E`), units, decimals, and alternate units.

![Spot Coordinate Type Properties](images/dlg-spot-coordinate-type.png)

## In other places

- **Properties of a point**: select the base point or survey point to see and type its internal and shared coordinates, the
  angle to true north, and (for the Survey Point) the clip: *move the point only* or *move the shared coordinates with it*.
- **Status bar**: once a location is set, the cursor's position is shown in shared coordinates too.
- **Levels** can show their elevation from the Project Base Point or the Survey Point (*Elevation Base*).
- **Spot elevations** can measure from either point too. See [[Tags and Spot Elevations]].
- **Schedules** of columns, footings and components offer **Shared East**, **Shared North** and **Shared Elevation**.
- **Link Model** asks how to place the file: **Origin to Origin**, **Project Base Point to Project Base Point**, or **By Shared
  Coordinates** (and which of its locations). See [[Linked Models]].
- **Import CAD**, **Link CAD** and **Point Cloud** can be placed **By Shared Coordinates**, and can **acquire** coordinates.
- **IFC** carries the location: see below.

### IFC

IFC export writes one **map conversion** (IFC4 and IFC4.3's `IfcMapConversion`, IFC2x3's property sets) from the active
location, and true north. You choose where the file's origin is: **internal** (the default), **base**, **survey** or
**shared**. IFC import reads a file's map conversion back as a location. See [[IFC]].

### If something goes wrong

| Message or problem | What to do |
|---|---|
| Latitude and longitude are missing | The location has no map system. Pick one in **Map System**. |
| A link moved after Reset Coordinates | Reset pins links placed by base points or shared coordinates, so they shouldn't. Undo, and check how the link was placed. |
| The building moved on the map when I moved the Survey Point | Its clip was *move the shared coordinates with it*. Undo, and move it with *the point only*. |
| *out of range* | Map numbers are capped at 10 000 km. Check the unit: they are millimetres for agents. |

---

## For agents

All lengths are **millimetres**, including map coordinates (`east: 333000000` is 333 000 m). Angles are degrees from project
north to true north, east positive.

| Command | Params | What it does |
|---|---|---|
| `coordinates` | `{base?, survey?, move?: point\|system, acquire?, reset?}` | No params: reports the three points (internal and shared, ids, GUIDs), the active location and every location. `base`/`survey` move the points. |
| `location` (LO) | `{name?, east?, north?, elevation?, latitude?, longitude?, angle?, scale?, crs?, rename?, activate?, delete?, shift?: [de, dn, dz]}` | Makes (a copy of the active), edits, activates, renames, deletes a location. `shift` without `name` shifts all. No params: lists them. |
| `georeference` | `{crs?, eastings?, northings?, height?, rotation?, scale?, description?, …, clear?, search?, limit?}` | The active location as IFC has it (the map point of the internal origin). `search` finds map systems and places, changing nothing. |
| `specify_coordinates` (CP) | `{at: [x,y] \| [x,y,z], on?, level?, east, north, elevation, angle?}` | Solves the active location so `at` has those shared coordinates. |
| `convert_coordinates` | `{points, from, to, location?}` | `internal`, `base`, `shared`, `wgs84` ([longitude, latitude, elevation mm]). |
| `rotate_project_north` (TN) | `{angle?, true_north?, about?}` | Turns the model, and each location back, so nothing moves in the world. |
| `spot_coordinate` (PC) | `{at, view?, type?, origin?: base\|survey\|internal, host?, end?, leader?, shoulder?}` | Returns `north`, `east`, `text`. |
| `spot_coordinate_type` | `{name?, like?, …, rename?, delete?}` | Lists, makes, changes, renames and deletes the types. |

```text
wall {"points": [[0,0],[0,6000],[8000,6000],[8000,0]], "closed": true, "type": "Exterior - 300mm"}
georeference {"search": "sao paulo", "limit": 3}
location {"name": "Site A", "crs": "EPSG:31983", "east": 333000000, "north": 7394000000, "elevation": 760000, "angle": 12}
location {"name": "Site A", "activate": true}
location {"shift": [0, 0, 5000]}
coordinates {"base": [8000, 0, 0]}
coordinates {"survey": [0, 0, 0], "move": "point"}
specify_coordinates {"at": [0, 0], "east": 333100000, "north": 7394200000, "elevation": 760000}
convert_coordinates {"points": [[0, 0, 0], [8000, 6000, 0]], "from": "internal", "to": "wgs84"}
spot_coordinate {"at": [8000, 6000], "end": [9500, 7500]}
rotate_project_north {"true_north": true}
coordinates {}
```

- IFC: `save {"path": "house.ifc", "ifc_origin": "shared"}` (or `export {…, "ifc_origin": …}`); `internal` by default.
- Links: `link {path, by: manual|base|shared, location?}`; `import_cad {…, position: "shared", acquire: true}`;
  `point_cloud {…, origin: "shared", acquire: true}`; then `coordinates {"acquire": <id>}`.
- Levels: `elevation_base: base|survey|internal` on `level` and `modify`; `elements` gives `elevation_shown`. Spots: `origin`.
- Every change is a command, so one undo step.

Related: [[Project Settings]], [[Linked Models]], [[CAD Import]], [[Point Clouds]], [[IFC]], [[Tags and Spot Elevations]].
