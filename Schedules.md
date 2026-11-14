# Schedules

A **schedule** is a table of elements and their values (a door schedule, a room schedule) that **stays up to date** with the
model. Click a row to select the element; select elements and their rows light up.

**On this page:** [Make a schedule](#make-a-schedule) · [Fields, formulas, filters, sorting](#fields-formulas-filters-sorting) · [On a sheet and exported](#on-a-sheet-and-exported) · [For agents](#for-agents)

---

## Make a schedule

**View > Schedules > Schedule/Quantities:** pick a **category** and a **name**. The **Room, Door, Window, Wall, Floor and Level
Schedules** are in the Project Browser; they become the project's own once changed. Categories: rooms, doors, windows, walls,
floors, ceilings, roofs, columns, structural columns, footings, beams, strip footings, pipes, conduits, cable trays, wires,
down conductors, earthing conductors, cables, components, stairs, ramps, railings, levels, rebar, masses, mass floors and
sheets; or a **multi-category** schedule.

![A schedule](https://raw.githubusercontent.com/IPedrax/BIMCraft/main/docs/images/schedule.png)

A schedule open in its own tab, with the Door Schedule in the Project Browser:

![A schedule in the window](images/window-schedule.png)

## Fields, formulas, filters, sorting

In Properties, **Fields**, **Filter** and **Sorting/Grouping** open **Schedule Properties**:

- **Fields:** add the category's fields (Area, Width, Count…), project parameters and, for components, the family's parameters;
  order them; give one a **heading** or **Calculate totals**.
- **Calculated Value:** a formula over the row's other fields (`Area * 120`, `Perimeter * Finish Height / 1e6`). Lengths are mm,
  areas m².
- **Filter:** equals, greater than, contains, begins with, has a value… A row stays only if all filters hold.
- **Sorting/Grouping:** sort by fields; untick **Itemize every instance** for a row per group, with Count and totals summed.

## On a sheet and exported

Place a schedule on a sheet as a ruled table ([[Sheets]]). Export it as **CSV** or a one-sheet **XLSX** workbook.

### In pictures

![A door schedule in the window](images/view-schedule.png)

*A door schedule in the window.*

![Schedules placed on a sheet](images/sheet.png)

---

## For agents

```text
wall {"points": [[0,0],[0,6000],[8000,6000],[8000,0]], "closed": true, "type": "Exterior - 300mm"}
door {"at": [2000, 0]}
window {"at": [8000, 3000]}
room {"point": [4000, 3000], "name": "Living"}
schedule {"name": "Doors", "category": "doors", "fields": ["Mark", "Width", "Height", "Level"], "sort": ["Mark"]}
schedule {"name": "Room areas", "category": "rooms", "fields": ["Name", "Area", {"name": "Cost", "formula": "Area * 120", "kind": "number", "total": true}], "filters": [{"field": "Area", "op": "greater", "value": 5}]}
schedule {"name": "Everything", "category": "multicategory", "categories": ["walls", "doors", "windows"]}
```

`schedule {name?, category?, categories?, fields?, filters?, sort?, grouped?, path?}` returns `columns`, `rows`, the `elements` of
each row (ids), `totals` and `available` (every field you can add). A new schedule needs `name` and `category`. `fields`:
a name, or `{name, formula?, kind?: number|length|area|yesno, heading?, total?}`. `filters`: `[{field, op, value}]`. `sort`:
fields or `{field, descending?}`. `grouped`: a row per set of sort values. Each argument replaces the last; `fields: []` goes back to
the category's default. `path` writes `.csv` or `.xlsx`. MCP: `schedule {...}`.

Other schedules: `panel_schedule {panel, name?, template?: branch|list, …}` for a distribution board; `schedule {category:
"massfloors"}`; rebar ([[Reinforcement]]).

Related: [[Project Parameters]], [[Sheets]].
