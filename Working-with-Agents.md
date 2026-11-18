# Working with Agents

BIMCraft is built so that **AI agents and scripts can do everything you can do in the window**. This page explains, in
plain words first, how that works and how to set it up. The exact details for agents are at the bottom.

**On this page:** [The idea](#the-idea) · [Three ways to drive BIMCraft](#three-ways-to-drive-bimcraft) ·
[Connect an AI agent (MCP)](#connect-an-ai-agent-mcp) · [Let an agent work on the project you have open](#let-an-agent-work-on-the-project-you-have-open) ·
[Scripts](#scripts) · [The command line](#the-command-line) · [Safety](#safety) · [For agents](#for-agents)

---

## The idea

Every button in BIMCraft runs a **command**: a name and a few values. Drawing a wall from one corner to another runs:

```text
wall {"points": [[0,0],[8000,0]]}
```

An agent or a script can send the same command. BIMCraft checks it exactly as if you had clicked: if the wall would break
a rule, nothing changes and a message says what's wrong. So an agent can't leave your model broken, and everything it does
can be undone.

An agent can also **look**: list what's in the model, read a schedule, and render any view as a picture to check its work.

## Three ways to drive BIMCraft

| Way | Good for | Needs |
|---|---|---|
| **An AI agent over MCP** | Asking an assistant like Claude Code to design or check a building for you | An MCP-capable agent and `bimcraft-cli` |
| **A script** | Repeating the same steps, building a model from data | A text file and `bimcraft-cli` |
| **The command line** | Converting files, quick checks, automation on a server | `bimcraft-cli` |

There is also the **Assistant** inside the desktop app, a chat that uses your own AI key: see [[Assistant]].

## Connect an AI agent (MCP)

**MCP** (Model Context Protocol) is the standard way AI agents talk to tools. `bimcraft-cli mcp` is an MCP server.

**Claude Code:** in a terminal, run once:

```sh
claude mcp add bimcraft -- /path/to/bimcraft-cli mcp
```

Put the real path of `bimcraft-cli` in place of `/path/to/` (on Linux packages it's simply `bimcraft-cli`).

**Any other MCP client:** add this to its configuration:

```json
{ "mcpServers": { "bimcraft": { "command": "/path/to/bimcraft-cli", "args": ["mcp"] } } }
```

Now ask your agent in plain words, for example:

> Make a new project. Draw a 10 × 8 m house with 300 mm exterior walls, a door on the south side, two windows on the east,
> a living room and a bedroom, a floor and a hipped roof. Then render the Level 1 plan and the 3D view so I can see it,
> and save it as `house.bimc`.

The agent works on a project of its own (not the one in your window), and saves it where you tell it.

## Let an agent work on the project you have open

You can also let an agent change the project **in front of you**. What it makes appears in your window, and each change is
an undo step you can take back.

1. In BIMCraft, open **File > Settings > Agents** and turn the port on (or start BIMCraft with `bimcraft --control 0`).
2. Connect the agent with `--connect`:

   ```sh
   claude mcp add bimcraft -- /path/to/bimcraft-cli mcp --connect
   ```

3. Ask the agent to work. Save with Ctrl+S when you are happy.

To let an agent **look but not touch**, untick **Allow agents to edit this project** in the same settings page. It can still
inspect, read schedules, render views and export to new files, but every change it tries is refused. The view control bar
shows whether the port is off, listening, or how many agents are connected.

The port only listens on your own computer, and an agent needs a secret token that only you can read.

## Scripts

A script is a text file with **one command per line**. Lengths are in millimetres.

```text
# A small house
wall {"points": [[0,0],[0,6000],[8000,6000],[8000,0]], "closed": true, "type": "Exterior - 300mm"}
door {"at": [2000, 0]}
window {"at": [8000, 3000]}
room {"point": [4000, 3000], "name": "Living"}
floor {}
roof {}
```

Run it and save the result:

```sh
bimcraft-cli run --script house.txt --save house.bimc --save plan.png
```

Lines starting with `#` are comments. The script stops at the first line that fails and says which one.

**Using a result later.** Give a line a name with `@name =`, then use `"@name"` (its id) or a path into its result:

```text
@walls = wall {"points": [[0,0],[8000,0],[8000,6000]]}
door {"wall": "@walls.ids.1", "offset": 3000}
modify {"id": "$last", "mark": "Entry"}
```

`"$last"` is the result of the line before; `"$-2"` the one before that.

In the desktop app, **Run Script** runs a script on the open project.

For tools in **Python**, with a form, a ribbon button and loops and logic, see [[PyAddins]]: an agent writes them over MCP
(`pyaddin_save`, `pyaddin_run`, `pyaddin_button`) with the **bimcraft-pyaddins** skill (`bimcraft-cli skill install`).

## The command line

```sh
bimcraft-cli run --sample --save house.bimc --save house.ifc --save plan.png   # build the sample house and save it three ways
bimcraft-cli run house.bimc --cmd 'render {"view": "{3D}", "path": "3d.png"}' # open a project and render its 3D view
bimcraft-cli convert building.ifc building.bimc    # an IFC file from any BIM tool, as a project
bimcraft-cli convert building.rvt building.ifc     # a Revit project, as IFC4
bimcraft-cli convert house.bimc plan.svg           # a plan as SVG
bimcraft-cli info house.bimc                       # levels, counts, types and warnings
bimcraft-cli info building.rvt                     # a Revit file's release, levels and element counts
bimcraft-cli commands                              # every command and its parameters
```

`--save` picks the format from the extension: `.bimc` (project), `.ifc` (IFC), `.glb` (3D scene), `.svg` or `.png` (the
lowest level's plan), `.pdf` (every sheet).

## Safety

- An agent can only do what commands allow, and every command is checked. A refused command changes nothing.
- Everything is undoable. On the open project, an agent's changes are undo steps in your window.
- The MCP server and the command line never go on the internet.
- **Read-only** mode (`--read-only`, or the Agents setting) lets an agent look without changing anything.

### In pictures

![Run Script: commands one per line, tried before they run](images/dlg-run-script.png)

*Run Script: commands one per line, tried before they run.*

---

## For agents

### Connecting

| Mode | Command | Model it works on |
|---|---|---|
| Headless | `bimcraft-cli mcp [FILE]` | Its own project: `FILE` opened first, or an empty one. |
| Headless, read-only | `bimcraft-cli mcp --read-only FILE` | Opens `FILE`, then only reads. |
| The user's window | `bimcraft-cli mcp --connect [PORT]` | The project open in the desktop app. Without `PORT`, the last port from `bridge.json` (beside the favorites, with a token, readable only by the user). |
| The user's window, read-only | `bimcraft-cli mcp --connect --read-only` | Same, reads only. |

With `--connect`, `new_model` and `open` are not available (they would replace the user's project). The window answers
between frames, so a long command holds the window as a button would.

### MCP tools

| Tool | What it does |
|---|---|
| `execute {command, params}` | Runs any command with JSON params. |
| `script {text, atomic?, dry_run?}` | Several commands, one per line. `atomic: true`: all or nothing, one undo step. `dry_run: true`: tried and taken back; the reply lists what it would make, change and remove, side effects and warnings. A dry run refuses lines that touch files, save, undo, redo or replace the project. |
| `list_commands {filter?}` | The command catalog: ids, params docs, shortcuts. |
| `inspect_model` | Levels, counts, types, families, materials, phases, warnings, undo history. |
| `query_elements {category?, level?, field?, value?}` | Elements with derived values (wall length and height, room area, door position); `field`/`value` finds elements holding a value. |
| `schedule {name?, category?, fields?, filters?, sort?, grouped?}` | A schedule's columns, rows and totals, or a new or changed one. |
| `render {view?, ceiling?, width?, height?, azimuth?, elevation?}` | A PNG of a level's plan (or ceiling plan), a section or elevation by name, a sheet by number, or `view: "{3D}"`. |
| `new_model`, `open`, `save` | Projects. `open` imports `.ifc` (and `.rvt`); `save` writes by extension (`.bimc`, `.ifc`, `.glb`, `.svg`, `.png`, `.pdf`). |

### Script syntax

- One command per line: `id {json}`. Blank lines and `#` comments are ignored and don't count as results.
- `@name = id {json}` names a line's result. Names: ASCII letters, digits, `_`, `-`; unique within a script.
- References must be a **whole** JSON string value (anywhere in arrays or objects; no interpolation):
  `"@name"` / `"$last"` → that result's `id`; `"$-2"` → the second-earlier result; a path reads a field or index:
  `"@walls.ids.1"`, `"$last.id"`. Escape a literal leading `@`/`$` by doubling it: `"@@home"`, `"$$last"`.
- An unknown name, missing field or bad relative count stops the script at that line.
- Limits per line after expansion: a 16 MiB budget (128 bytes per JSON value plus string and key bytes) and 128 levels of
  nesting.
- Results and names are local to one script (one `--script` or `--cmd` argument).
- A plain script stops at its first failing line and names it; lines before it stay applied unless the script is `atomic`.

### Conventions every command shares

- **Millimetres** for every length, **degrees** for angles, **x east, y north, z up**. The project's display units never
  change a command.
- **Strict params:** unknown keys are errors (`deny_unknown_fields`). Read the params doc from `list_commands` rather than
  guessing.
- **Elements by id:** six-digit ids (from 100000). Results return the new element's `id` (or `ids` for several). Library
  entries (types, materials, families…) are mostly addressed by **name**; names follow the project's language
  (*Level 1* / *Nível 1*), so read them from `inspect` first.
- **Levels:** `level` params take a level's name or id; most model commands default to the lowest level (or the view's).
- **Validation:** after each command `Model::check` validates the whole model. On failure the model is rolled back and the
  tool returns an error saying what to fix, e.g. `door: no wall at [4000, 3000] on Level 1`.
- **Undo:** each command (or each `atomic` script) is one undo step; `undo {count?}`, `redo {count?}`.

### A good working loop

1. `inspect_model` to learn the levels, types and families that exist.
2. Build with `execute` or a `script` (use `dry_run` first for anything large).
3. Check with `query_elements`, `schedule` and `inspect_model` (`warnings`).
4. `render` the plan, a section and the 3D view, and look at them.
5. Fix what's wrong; `save` when done.
