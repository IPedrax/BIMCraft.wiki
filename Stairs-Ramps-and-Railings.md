# Stairs, Ramps and Railings

Stairs and ramps climb from one level to the next. Railings run down their sides, or along a path you draw.

**On this page:** [Stair](#stair) · [Shapes of stair](#shapes-of-stair) · [Stair types: how it is built](#stair-types-how-it-is-built) ·
[In plan](#in-plan) · [Change a stair](#change-a-stair) · [Building codes](#building-codes) · [Ramp](#ramp) · [Railing](#railing) ·
[For agents](#for-agents)

---

## Stair

<img src="images/icons/stair.png" width="32" height="32" alt="Stair icon">

### What it is

A stair is made of **flights** (runs of steps) and **landings** (flat platforms between them). You draw where it goes, and
BIMCraft works out the risers and treads from the project's **building code** (180 mm risers and 280 mm treads with none), so
each riser is the same height and the stair arrives exactly at the level above.

### How to use it

1. Open the plan of the level the stair starts on.
2. Click **Stair** (Architecture tab). The ribbon shows the stair's **Draw**, **Segment** and **Modify Stair** panels.
3. In the **Options Bar** set the **Width** (1000 mm by default), the **Riser** and **Tread**, and whether to add **Railings**.
4. Click where the stair **starts** (the middle of its first riser), then click along its way:
   - With **Steps** on, the next stretch you draw is a **flight**; with **Landing** on, it is a **landing**, as long as you draw it.
   - **Straight** or **Arc** says how the next stretch runs. Where two flights meet at a corner, the corner becomes a landing.
   - You can change the **Width** between clicks: each flight and landing can have its own.
5. While you draw, the cursor says **Step k of n** and the height reached. When the stair would break a rule of the building
   code, it shows the nearest stair that fits: press **Tab** to take it.
6. The stair ends when it reaches the level above. Press **Esc** to stop.

![Drawing a stair: the step count and the height reached under the cursor](images/tool-stair-drawing.png)

*Drawing a stair: the step count and the height reached under the cursor.*

| On the ribbon while drawing | What it does |
|---|---|
| **Lock Tread Depth** | On: every tread is the same depth. Off: each flight stretches or squeezes its treads, within the rules, so it ends exactly where you click. |
| **Draw from Top** | Start where the stair arrives upstairs and draw it down: for a top landing that must sit in an exact spot. |
| **Riser** and **Tread** boxes (Options Bar) | Type the sizes a drawing asks for, to match it exactly. |

In plan, the risers up to the cut line are drawn solid, the rest dashed, and the walk line is marked **UP** (or **DN** seen
from the level above).

## Shapes of stair

| Shape | How |
|---|---|
| **Straight**, **L**, **U** | Click flights and landings; a landing can turn at **any angle**, not only 90° and 180°. |
| **Winders** | Instead of a landing, a turn of **winders**: treads fanned round the inside corner. **Balanced** winders run into the flights on each side so no tread comes to a point. |
| **Arc** | **Arc** on the Draw panel: the next stretch curves, carrying on smoothly from the one before. |
| **Spiral** | **Spiral**: click the centre first, then where the stair starts. Every tread winds round the centre; a spiral can have a post. |
| **By Risers** | Draw each riser yourself with two clicks, left end first, then **Enter**: for any odd shape. |
| **Multistorey** | **Connect Levels** carries a stair up to a level you pick, standing again on every level on the way, each storey with its own risers. |

Any stair, spirals included, can be turned into risers you drag by their ends (**Convert to Sketch**, TS), and **Convert Back**
makes it the stair it was.

## Stair types: how it is built

Select a stair and **Edit Type**. **Construction** says what carries the treads, and Type Properties shows only the sizes that
construction uses. Make new types with **Duplicate…**.

| Construction | What it is |
|---|---|
| **Monolithic** | Cast concrete: a slab (its **waist**) under the steps. |
| **Stringers** | A stringer down each side, treads and risers between. **Landing stringers** run them round the landings too. |
| **Centre stringer** | One carriage down the middle under the treads, unbroken through turns. |
| **Treads in a wall** | Treads fixed in a wall, standing free on the other side. |

A type also has:

- **Finishes** on treads and risers, with the tread's front edge **square**, **rounded**, **chamfered** or **bullnose**;
- **slanted risers**, a **start tread** and an **end tread**, a spiral's **post**, and the **materials**;
- its plan look (see below) and **tread numbers**.

## In plan

How a stair is drawn in plan comes from its type, and a plan view can override it for every stair in it (Properties of the view).

- **What shows** on the level below, its own level and the level above: nine displays, such as *break, visible then hidden*,
  *no break, all visible*, or *not shown*.
- The **walk line**: its head (filled, open, outlined, tick or none), its foot (none, dot or circle), and rounded corners at a
  landing if wanted.
- The **cut mark**: zigzag, double, straight or wave.
- Line styles for what shows and what is hidden, a fill, and tread numbers.

**Visibility/Graphics** has the stair's parts as subcategories, each hidden or changed on its own in plan, section and 3D:
**Runs**, **Risers**, **Landings**, **Stringers and Supports**, **Finishes**, **Walk Line and Arrow**, **Cut Marks**, **Tread
Numbers**, and **Headroom**: a see-through block over every tread and landing as high as the code asks, off until a view shows it.

Dimensions snap to every side, end, riser and landing edge of a stair, and 3D dimensions to its edges.

## Change a stair

Select a stair:

- **Grips** move its foot, its top, the points of its path, its width, its turns, a landing's depth and any free landing edge.
- **Tab** picks one **flight** or **landing**: Properties then gives it its own width.
- **Flip (Space)** makes it climb the other way over the same ground.
- **Connect Levels** / **Disconnect Levels**; **Separate Storeys (SY)** makes each storey of a multistorey stair its own stair.
- **Code Check (CK)** shows which rules of the building code the stair breaks, and what to change.

Select the stair and **Properties** has the riser, tread, width, top and the rest.

| Property | What it does |
|---|---|
| **Riser** | The most any riser may be. |
| **Tread** | Each tread's depth. |
| **Width** | The stair's width. |
| **Top** | The level or height it climbs to. |
| **Lock Tread Depth** | Every tread the same depth, or each flight stretched to where it ends. |

## Building codes

**Manage > Building Codes (BC)** is the code the project's stairs and railings are held to: riser and tread limits, the step rule
(two risers and a tread), width, headroom, when a landing is due, whether winders are allowed, handrail and guard heights.

![Manage > Building Codes: the code, and each rule with its source](images/dlg-building-codes.png)

| Code | What it is for |
|---|---|
| **Generic** | No code: wide ranges. |
| **NBR 9050** | Brazil: an accessible route. A project set to `nbr` uses it. |
| **NBR 9077** | Brazil: an emergency exit. |
| **IBC** | The International Building Code (USA). |
| **DIN 18065** | Germany. |
| **JIS** | Japan's Building Standards Law. |

- Each rule shows its number and where it comes from. Change any rule for a state's or a city's own numbers: the project then
  has a **custom** code you can save under a name, and **export** to XML for another project or office.
- A new stair starts with the code's riser, tread and landing length, and the landings it asks for.
- A stair outside the code is **still built**: it is never refused. Its Properties say how many rules it is outside of; click that
  line for **Building Code Check**, each rule broken with what the stair has, what the rule asks, and plain advice. Inside the rules
  again, the window goes.
- **Headroom** is checked against floors, ceilings, beams and roofs over every step. **Cut Opening** cuts a shaft through each
  floor that is too low over the stair.

![Building Code Check: each rule broken, with what to change](images/dlg-stair-code-check.png)

The NBR codes' numbers were checked against their texts by a contributor; the IBC's, DIN's and Japan's are unchecked, and each
rule says so.

## Ramp

<img src="images/icons/ramp.png" width="32" height="32" alt="Ramp icon">

A ramp is used like a stair: click where its foot starts, then where its run ends. Its runs are as long as the Options Bar's
**slope** makes them (8.33%, 1 in 12, by default), and as high as its **Height** says. A ramp has a **landing** at a height you
choose and turns as stairs do. It is solid down to its level.

## Railing

<img src="images/icons/railing.png" width="32" height="32" alt="Railing icon">

1. Click **Railing**.
2. **Click a stair or a ramp** for a railing down **each side**, 50 mm in from its edges, climbing with it.
3. Or click a **path's points** and press **Enter** for a railing along it on the plan's level.

Pick the railing's type in the Type Selector. **Edit Type** sets its **height** (1000 mm) and the **spacing of its balusters**
(120 mm).

### Good to know

- A railing goes wherever its stair or ramp goes: move the stair, the railing follows.
- In plan a railing is a line, dashed over the cut plane.
- Stairs and ramps cut through nothing by themselves: use **Cut Opening** in the code check, or make a **shaft** opening in the
  floor above ([[Shafts]]).
- In **IFC**, a stair goes out as its flights, landings, stringers (`IfcMember`) and finishes (`IfcCovering`), with
  `Pset_StairCommon` and its quantities. A BIMCraft stair read back from its own IFC is the same stair of the same type.
- Not yet: a full circle in one arc (an arc turns 340° at most: use two arcs, or a Spiral); a stair from another program's IFC is
  measured from its flights, not rebuilt; an opening cut for headroom stays where it is when the stair changes.

### If something goes wrong

| Message or problem | What to do |
|---|---|
| The stair is too short for the height | Drag the end further, or add a landing so a second run continues it. |
| *Outside N rules* in Properties | Click it for the Building Code Check, or press **Tab** while drawing to take the nearest stair that fits. |
| The floor above hits your head | **Code Check** > **Cut Opening**, or turn on the **Headroom** subcategory to see where. |
| The flights end short of where I clicked | **Lock Tread Depth** is on. Turn it off to let the treads stretch. |
| The railing is on the wrong side | Delete it and place it on one side with the Options Bar's side choice. |

### In pictures

![The Stair tool: width and railings in the Options Bar](images/tool-stair.png)

*The Stair tool: width and railings in the Options Bar.*

![Two stairs with railings: one straight, one with a landing that turns](images/stairs-3d.png)

![The same stairs in plan: UP marks the way](images/stairs-plan.png)

![Stair constructions: monolithic, stringers, a centre stringer, and a spiral](images/stairs-types-3d.png)

*Stair constructions: monolithic, stringers, a centre stringer, and a spiral.*

![A ramp with railings](images/ramp-3d.png)

---

## For agents

### `stair` (Architecture > Stair)

| Param | Type | Default | Meaning |
|---|---|---|---|
| `start` | `[x,y]` | required (not with `sketch`) | The middle of the first riser (or a point on `line`). |
| `end` / `angle` | `[x,y]` / degrees | | Where the run heads, or its direction from east, counter-clockwise. |
| `level` | name or id | lowest | |
| `top_level` / `height` | name or id / mm | the next level | What it climbs to. `top_offset`, `base_offset` stop it short or stand it lower. |
| `width` | mm | `1000` | |
| `riser`, `tread` | mm | the building code's (180, 280) | The most any riser is; each tread's depth. |
| `landings` | `[{at, turn?, winders?, balance?, length?, width?}, …]` or `"auto"` | `[]` | A landing after `at` risers; the next run turns `turn`: `0` straight, `±90`, any angle from 5 to 135, or `±180` back beside it. `winders` (1–30) fans treads round the turn instead; `balance` spreads them into the flights. `"auto"`: the landings the code says are due. |
| `line`, `offset` | `left`\|`centre`\|`right`, mm | `centre` | Which line of the stair `start` is on. |
| `path` | `[{to, landing?, arc?, winders?, width?}, …]` | | Drawn along a line, segment by segment: a flight, or with `landing` a landing; `arc` degrees turns it. |
| `lock_going` | bool | `true` | With a `path`: every tread `tread` deep; false, each flight's treads stretch so it ends where drawn. |
| `spiral` | `{radius, sweep?}` | | A spiral round a centre `radius` to the left of the first riser (negative: right). |
| `sketch` | `[{riser: [[x,y],[x,y]], outline?}, …]` | | A stair drawn riser by riser. |
| `multistorey` | bool | `false` | With a `top_level` several levels up, it stands again on each level on the way. |
| `edges` | `[{landing, normal, by}, …]` | | Moves free landing edges outward by `by` mm. |
| `type` | name | none (solid to its level) | Its stair type. |
| `railings` | bool | `false` | Railings down both sides. |

```text
@s = stair {"start": [1000, 1000], "end": [6000, 1000], "railings": true}
stair {"start": [1000, 4000], "angle": 0, "landings": [{"at": 8, "turn": 90}], "width": 1100}
stair {"start": [10000, 1000], "angle": 90, "landings": [{"at": 7, "turn": 90, "winders": 4, "balance": 2}]}
stair {"start": [16000, 1000], "path": [{"to": [16000, 3500]}, {"to": [16000, 5000], "landing": true}, {"to": [19000, 5000]}]}
stair {"start": [24000, 3000], "angle": 0, "spiral": {"radius": 900}}
```

Returns `{"id", "length", "risers", "railings": [ids]}`.

### Stair types (`type {category: "stair", name, …}`)

`construction`: `monolithic`, `stringers`, `carriage` or `treads`. Sizes: `waist`; `tread_thickness`, `riser_thickness`,
`nosing`, `stringer_width`, `stringer_depth`; `carriage_width`, `carriage_depth`; `post`; `profile` (`square`, `slanted`);
`start_tread`, `end_tread`; `landing_stringers`; finishes `tread_cover`, `riser_cover`, `cover_nosing`, `cover_side`,
`cover_material`, `finish_profile` (`square`, `rounded`, `chamfered`, `bullnose`); `material`. Plan: `numbers`, `line_visible`,
`line_hidden`, `fill`, `arrow` (`open`, `filled`, `hollow`, `tick`, `none`), `walk_start` (`none`, `dot`, `circle`), `cut_mark`
(`zigzag`, `double`, `straight`, `wave`), `walk_rounded`.

```text
type {"category": "stair", "name": "Steel Stringer", "construction": "stringers", "tread_thickness": 40, "stringer_width": 12, "stringer_depth": 250, "landing_stringers": true}
```

### More stair commands

| Command | Shortcut | Params |
|---|---|---|
| `stair_check` | | `{ids?}` → for each stair its `risers`, `riser`, `going`, `step` and `findings` (`rule`, `value`, `limit`, `message`); `count`. Reads only. |
| `stair_solve` | | `{id, lock?: [risers\|tread\|width\|landings…], apply?: n}` → the nearest stairs inside the code, least change first, each with its `changes` and remaining `findings`; `apply` makes the stair the nth. |
| `stair_opening` | | `{id, headroom?, margin?}` cuts a shaft through each floor over the stair that leaves less than the headroom. Returns `floors`, `shafts`. |
| `stair_sketch` | TS | `{id, back?}` converts a stair to a sketch of its risers; `back: true` makes a converted one the stair it was. |
| `stair_storeys` | SY | `{id}` makes a multistorey stair a stair for each storey. |
| `stair_display` | | `{view, below?, same?, above?, by_type?}` a plan view's stair display for the level below, its own and the level above: `break_visible_hidden`, `no_break_visible`, `below_visible`, `above_visible`, `no_break_hidden`, `above_hidden`, `below_hidden`, `break_all_visible`, `break_hidden_visible` or `not_shown`. `by_type: true` goes back to each type's. |
| `flip` | Space | `{ids: [stair]}` makes it climb the other way. |

A dimension reference may be `{"edge": n}` of a stair.

### Building codes

| Command | Menu | Params |
|---|---|---|
| `building_code` | Manage > Building Codes | `{set?: generic\|nbr-9050\|nbr-9077\|ibc\|din\|jis, keep_rules?, stairs?: {rule: value…}, reset?, save?: name, delete?: name}`. Without params, says the code in force, its rules (`stairs`), which the project `changed`, and `all` the codes. |
| `building_code_export` | | `{path, code?, name?}` writes a code as XML. |
| `building_code_import` | | `{path, name?, set?}` reads one back as a code of the project's own. |

Rules, in mm: `riser`, `going` (what a new stair starts with); `riser_min`, `riser_max`, `going_min`, `going_max`, `step_min`,
`step_max`, `width_min`, `headroom`, `flight_rise_max`, `flight_risers_max`, `landing_rule` (`width`, `fixed`, `step`),
`landing_length`, `winders`, `walk_line` (`centre`, `narrow_side`), `walk_line_offset`, `winder_going_min`, `winder_narrow_min`,
`nosing_min`, `nosing_max`, `open_risers`, `uniformity`, `handrail_min`, `handrail_max`, `guard_min`.

```text
building_code {"set": "nbr-9077"}
building_code {"stairs": {"riser_max": 175}, "save": "My City"}
stair_check {}
stair_solve {"id": "@s", "apply": 1}
```

### `ramp` (Architecture > Ramp)

Same as `stair`, but with `slope` (percent, default `8.33`), `width` default `1200`, no `riser`/`tread`; a landing's `at` is
mm **up**.

```text
@rp = ramp {"start": [1000, 8000], "end": [8000, 8000]}
```

### `railing` (Architecture > Railing)

Either `{host: <stair or ramp id>, side?: left|right, type?}` (both sides unless `side`), or
`{path: [[x,y], …], level?, base_offset?, type?}`.

```text
railing {"host": "@rp", "side": "left"}
railing {"path": [[10000,0],[10000,3000]]}
```

Returns `{"ids": [...]}`. Related: [[Shafts]], [[Floors]], [[Visibility and Graphics]], `elements {"category": "stair"}`.
