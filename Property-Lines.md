# Property Lines

A **property line** is a named, closed plot boundary with survey bearings, area and perimeter. It is independent of terrain and
geographic coordinates.

---

## Using it

Plans draw it **dash-dot**, with its **name and area**. Schedules list name, area and perimeter. IFC writes it as a site footprint.
Its segments have a **length**, a **bearing** in survey quadrants (N 45° E) and an **azimuth** clockwise from north, turned by
the georeference's rotation; without one, +y is north. The outline must be **simple**: no crossings, spikes or repeated corners.

---

## For agents

```text
property_line {"points": [[-3000,-3000],[11000,-3000],[11000,9000],[-3000,9000]], "name": "Plot 12"}
```

`property_line {points, name?, level?}` returns `{id, name, area_m2}`. `elements {"category": "property_line"}` gives `area_m2`,
`perimeter_m` and `segments`. A repeated closing point is accepted. Related: [[Project Settings]], [[Schedules]].
