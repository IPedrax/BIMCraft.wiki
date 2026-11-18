# Glossary

The words this wiki uses, in plain English, A to Z. When a page uses one of these for the first time, it links here.

| Word | Meaning |
|---|---|
| **Agent** | An AI assistant or program that drives BIMCraft with commands, for example Claude Code. See [[Working with Agents]]. |
| **Annotation** | Things added to explain a drawing (dimensions, tags, text, detail lines). They belong to one view and are not part of the building. |
| **Attach (top/base)** | Making a wall's top follow the underside of a roof or floor above it, or its base stand on a floor below. See [[Walls]]. |
| **BIM** | Building Information Modeling: designing with a model of real building parts instead of lines. See [[Introduction]]. |
| **`.bimc`** | A BIMCraft project file. `.bimt` is a template ([[Project Templates]]), `.bimb` a backup or autosave, `.bimf` a family. Older versions used `.bimcraft`. |
| **Building code** | The rules a project's stairs and railings are held to: riser and tread limits, width, headroom, landings. See [[Stairs Ramps and Railings]]. |
| **Category** | The kind of an element: Walls, Doors, Rooms, Floors… Visibility, schedules and tags work by category. |
| **Ceiling plan** (reflected ceiling plan, RCP) | A plan of a level looking up at its ceilings, as if reflected in a mirror on the floor. |
| **Classification** | A code from a system such as Uniclass or OmniClass that says what an element is, for costs, specifications and asset data. See [[Classification]]. |
| **Command** | One action BIMCraft can do, with a name and values, like `wall {"points": …}`. Every button runs one. |
| **Component** | A placed instance of a family: a table, a WC, a luminaire. See [[Components and Families]]. |
| **Compound wall** | A wall type built of several layers (finish, insulation, structure…), each with its own material and thickness. |
| **Contextual tab** | The green *Modify \| …* ribbon tab that appears for the current tool or selection. |
| **Core** | The structural layers of a compound wall, between its core boundaries. |
| **Crop region** | A rectangle that limits how much of the model a view shows. |
| **Curtain wall** | A wall of glass panels hung on a grid of mullions. See [[Curtain Walls]]. |
| **Cut plane** | The height (1200 mm by default) at which a floor plan slices through the building. What is cut is drawn bold; what is below is drawn as seen. |
| **Design option** | One of several alternative designs kept in the same project. See [[Phasing and Design Options]]. |
| **Detail level** | Coarse, Medium or Fine: how much detail a view draws (for example, a wall's layers only at Medium and Fine). |
| **Detail line** | A 2D line drawn in one view only, not part of the model. |
| **Element** | Anything in the model: a wall, a door, a room, a level, a view, a dimension. |
| **Elevation** | A view looking straight at one side of the building (North, South, East, West…). Also: a height above zero. |
| **Exterior side** | The outside face of a wall. In BIMCraft it is on the **left** as you draw from start to end, so walls drawn **clockwise** face out. |
| **Family** | A parametric object with types and parameters, placed many times: a door, a chair, a luminaire. |
| **Floor plan** | A view of a level cut horizontally at its cut plane, looking down. |
| **Grid** | A labelled reference line (1, 2, 3… or A, B, C…) used to place columns and walls. |
| **Group** | A set of elements placed again and again as one; Edit Group changes every copy. Model groups hold model elements, detail groups a view's lines and notes. See [[Groups]]. |
| **GUID** | A long, unique code every element has, which never changes. Other elements point at an element by its GUID. In IFC it's the GlobalId. |
| **Host** | The element another lives in: a wall hosts its doors and windows. |
| **ID** | An element's six-digit number (100000 and up), for people. It can change when an element comes from another file; its GUID never does. |
| **IFC** | Industry Foundation Classes, the open standard (ISO 16739) for exchanging building models between programs. See [[IFC]]. |
| **Instance** | One placed element. Its **instance properties** belong to it alone. |
| **Landing** | A flat platform between two flights of a stair. |
| **Level** | A named height (Level 1 at 0 mm, Level 2 at 3000 mm) that elements stand on. Each has a floor plan. |
| **Location line** | The line of a wall you draw along: its centre, its core's centre, or one of its faces. |
| **Mark** | An element's label number, like a door's 1 or P3, shown in tags and schedules. |
| **Mass** | A rough volume of a building, used to plan it before drawing walls and floors. See [[Massing]]. |
| **MCP** | Model Context Protocol, the standard way AI agents connect to tools. `bimcraft-cli mcp` is an MCP server. |
| **Model** | The whole building and everything in it, saved in one project file. |
| **Mullion** | A frame bar of a curtain wall, along a grid line between panels. |
| **Options Bar** | The thin bar under the ribbon with the current tool's options. |
| **Parameter** | A named value of an element or type: Width, Height, Fire Rating. You can add your own: see [[Project Parameters]]. |
| **Phase** | A stage of construction (Existing, New Construction). Each element is created in one phase and may be demolished in a later one. |
| **Poché** | The solid fill of what a plan or section cuts through (a wall's cut, a column's). |
| **Project Browser** | The palette that lists every view, sheet, schedule and family. |
| **Properties** | The palette that shows and edits the values of what's selected. |
| **PyAddin** | A Python script of your own, run from the Player or a ribbon button. See [[PyAddins]]. |
| **Riser** | The upright part of a step; also its height. |
| **Room** | An area bounded by walls (and room separators) with a name, number, area and volume. |
| **Room separator** | A line that divides rooms where there is no wall. |
| **Run** | A straight element from one point to another with a cross-section: a beam, a pipe, a duct, a conduit, a wire. |
| **Schedule** | A table of elements and their values (a door schedule, a room schedule) that stays up to date. |
| **Section** | A view of the building cut vertically along a line. |
| **Sheet** | A printable page with a title block, holding views and schedules. |
| **Shortcut** | A two-letter key code for a tool, typed with Ctrl held (WA for Wall). |
| **Sketch** | Lines drawn to give an element its outline (a floor's, a roof's), finished with Finish Edit Mode. See [[Sketch Mode]]. |
| **Snap** | Where a click sticks to: an end, a middle, a crossing, a centre. |
| **Tag** | A label in a view that shows an element's value (a door's mark, a room's name and area) and follows it. |
| **Tread** | The part of a step you stand on; also its depth. |
| **Type** | A reusable recipe for elements of a category (a wall type, a door type). Change it and every element of that type changes. |
| **Type Selector** | The list at the top of Properties for picking a type. |
| **Underlay** | Another view shown faintly under a plan, section or elevation, to trace from. See [[Floor Plans]]. |
| **Undo step** | One change you can take back with Ctrl+Z. Every command is one. |
| **View** | A way of looking at the model: a plan, section, elevation, 3D view, schedule or sheet. |
| **View range** | A plan's Top, Cut Plane, Bottom and View Depth: what heights it shows and where it cuts. |
| **View template** | A saved set of view settings applied to many views at once. |
| **Visibility/Graphics (VV)** | The dialog that hides and restyles categories and elements in one view. |
| **Winders** | Treads fanned round a stair's turn in place of a landing. |
| **Work plane** | The surface the 3D view draws on: a level, a face, or a plane through three points. |
