# PyAddins

**PyAddins** are your own tools, written in **Python**: a script that numbers rooms, swaps wall types, lays out a grid of desks,
or anything else the commands can do. Like pyRevit's buttons and Dynamo Player's scripts in Revit, you run a PyAddin from the
**Script Automation** palette (the **Player**) with a form built from the script, or turn it into a **button** on the **PyAddins**
ribbon tab. An AI agent can write one for you.

**On this page:** [Before you start](#before-you-start) · [The PyAddins tab](#the-pyaddins-tab) · [The Player](#the-player) ·
[Make a button](#make-a-button) · [Write a script](#write-a-script) · [The form](#the-form) · [Have an agent write one](#have-an-agent-write-one) ·
[Safety](#safety) · [For agents](#for-agents)

---

## Before you start

PyAddins run in **your own Python**, **3.9 or newer**. BIMCraft doesn't bundle one: most people who script already have it, and
your scripts can then use the packages you have installed (pandas, openpyxl…).

- **Windows:** install Python from python.org (BIMCraft finds `py -3`).
- **macOS:** the system's `python3` is enough.
- **Linux:** your distribution's `python3`.

**PyAddins > Python** says which Python was found, lets you pick another, and sets the **editor** scripts open in. Without a
Python, a run says how to get one.

## The PyAddins tab

The **PyAddins** tab comes after Manage (in BIMCraft's own profile, it is on the Tools palette's rail).

| Button | Shortcut | What it does |
|---|---|---|
| **Player** | PY | Opens the Script Automation palette. |
| **Reload** | LS | Reads the scripts folder, and looks for Python, again. |
| **Python** | | The interpreter, the editor, where the scripts are, and **Install Skill** for agents. |
| **New Script** | NS | A new script from the **Dummy Script**, which has one field of every kind to copy from. |
| **Stop** | XS | Stops the script that is running. |
| **Restart** | | Runs the last script again with the same values. |
| *Your buttons* | | One panel for each ribbon panel your buttons name (**PyAddins** when they name none). |

![The PyAddins tab and the Script Automation palette](images/palette-pyaddins-player.png)

*The PyAddins tab and the Script Automation palette.*

## The Player

The **Script Automation** palette docks on the right. It has a **search** and a row for each script.

- **▶** runs a script with its form's values; **■** stops it.
- Click a row to open it: its **description**, its **form**, **Advanced Settings** (Make Button, Edit, Delete Script, and where
  the file is), and a full-width **Run Script** (RS). Below, the last run's **log** and **result**.
- The status bar says how a run ended. A failure names the script's line.
- A **whole run is one undo step**: **Ctrl+Z** takes back everything the script did.

The palette watches the folder: a script you (or an agent, or a synced folder) save there shows up a moment later.

![A script opened in the Player: its description, its form and Run Script](images/palette-pyaddins-script.png)

*A script opened in the Player: its description, its form and Run Script.*

### Where scripts live

| System | Folder |
|---|---|
| Linux | `~/.config/bimcraft/pyaddins/scripts/` (or under `$XDG_CONFIG_HOME/bimcraft`) |
| macOS | `~/Library/Application Support/BIMCraft/pyaddins/scripts/` |
| Windows | `%APPDATA%\BIMCraft\pyaddins\scripts\` |

`BIMCRAFT_PYADDINS` puts the folder elsewhere. A new folder starts with a sample, **Change Wall Type** (two lists of the project's
wall types); delete it and it stays deleted.

**Edit** opens a script in your editor to change it, never to run it: the editor set in PyAddins > Python, else your system's
text editor.

## Make a button

Open a script in the Player, fill in its form, then **Advanced Settings > Make Button**: give it a label, a ribbon panel and a
tooltip. The button appears on the PyAddins tab and runs the script **with the values you gave it** (the rest at their defaults).
Click a running button to stop it. Right-click a button: **Show in Player**, **Remove Button**.

## Write a script

A PyAddin is one `.py` file. It imports `bimcraft` and changes the model through BIMCraft's **commands**, the same ones agents use
([[All Commands]]):

```python
"""Number the rooms of a level, left to right."""
__title__ = "Number Rooms"
from typing import Annotated, Literal
import bimcraft as bc


def main(level: bc.Level,
         prefix: str = "R",
         start: Annotated[int, bc.Range(1, 9999)] = 101,
         order: Literal["left to right", "top to bottom"] = "left to right"):
    """Number each room of a level in order.

    prefix: what goes before each number
    start: the first number
    """
    rooms = bc.query(category="room", level=level)
    key = (lambda r: r["point"][0]) if order == "left to right" else (lambda r: -r["point"][1])
    with bc.batch():  # together: one round trip, all or nothing
        for n, room in enumerate(sorted(rooms, key=key), start):
            bc.modify(id=room["id"], number=f"{prefix}{n}")
    bc.select([r["id"] for r in rooms])
    return f"{len(rooms)} rooms numbered"
```

- **Every command is a function**, its parameters keyword arguments: `bc.wall(points=[[0, 0], [4000, 0]])`, `bc.door(at=[2000, 0])`,
  `bc.modify(id=..., ...)`, `bc.delete(ids=[...])`. `bc.execute("wall", {...})` does the same. Lengths are millimetres.
- **Reading:** `bc.query(category, level)` gives the elements, with their fields and derived values (a wall's `length`, a room's
  `area_m2`). Also `bc.inspect()`, `bc.schedule(category=...)` and `bc.selection()`.
- **Results:** what `main` returns is shown in the Player; `print` goes to the run's log; `bc.select(ids)` selects elements
  when the run ends.
- **Errors:** a refused command raises `bc.CommandError`, saying what to change. What ran before it stays done.
- **Speed:** wrap many commands in `with bc.batch():` to send them together, all or nothing.
- A script **without `main`** runs from top to bottom and asks for nothing.

## The form

The Player builds the form from **`main`'s parameters** (read without running anything):

| Write | The field | The script gets |
|---|---|---|
| `bool` | a check box | `True` / `False` |
| `int`, `float` | a number | the number |
| `str` | text | the text |
| `Literal["a", "b"]` | a list | one of them |
| `bc.Length` | a length in the project's units | millimetres |
| `bc.Level` | the project's levels | the level's name |
| `bc.Selection = bc.SELECTION` | "N selected" | the ids selected |
| `Annotated[str, bc.Library("type:wall")]` | the library's names of that kind (`material`, `family`, `type:door`…) | the name |
| `Annotated[float, bc.Range(lo, hi)]` | a number, checked | the number |

- A **default** must be written out (`1200`, `"R"`, `True`), not worked out (`2 * 600`).
- `name: hint` lines in `main`'s docstring are each field's **tooltip**; its first paragraph says what the script does;
  `__title__` names its row.
- Values are checked before the run: a missing one, or one out of range, is an error naming it.

## Have an agent write one

Claude Code, Codex or any MCP client can write, test and publish PyAddins for you:

1. **PyAddins > Python > Install Skill** (or `bimcraft-cli skill install`) writes the **bimcraft-pyaddins** skill where Claude Code
   (`~/.claude/skills`) and Codex (`~/.agents/skills`) read skills, and shows the `claude mcp add` / `codex mcp add` lines that give
   the agent BIMCraft's tools.
2. Ask it: *"Make me a BIMCraft script that…"*. It saves the script, tries it on a scratch model, undoes, and can make a button.
3. The script appears in your Player as it is saved.

See [[Working with Agents]].

## Safety

- **Projects never carry code.** Scripts live in your own folder, never in a project file, so opening someone's project runs
  nothing.
- A script changes the model **only through commands**: each change is checked and rolled back when it fails, and it can't replace
  your project (`new`, `open` are refused).
- A script runs in a **process of its own**: a crash in it can't take the window down, and **Stop** ends it (and what it started).
- But a script is ordinary Python on your machine: it can read and write your files. **Run only scripts you trust.**

### If something goes wrong

| Message or problem | What to do |
|---|---|
| *No Python* when running | Install Python 3.9 or newer, then **Reload**, or set it in **PyAddins > Python**. |
| The script isn't in the Player | Is it in the scripts folder, named with letters, digits, spaces, `_` or `-`? Press **Reload**. |
| The form says it can't read the script | Fix what it names: often a default that is worked out rather than written. |
| *line N: CommandError: …* | A command the script sent was refused: the message says what to change. |
| **Edit** does nothing, or runs the script | Set an editor in **PyAddins > Python**. |
| A script runs forever | **Stop (XS)**. |

---

## For agents

The MCP server's tools write the PyAddins folder, so they work with or without a window open (`mcp --connect` runs a script on the
window's project).

| Tool | Params | Returns |
|---|---|---|
| `pyaddin_list` | `{describe?}` | The scripts and buttons; with `describe`, each one's inputs. |
| `pyaddin_read` | `{name}` | Its code and inputs. |
| `pyaddin_save` | `{name, code}` | The inputs read, or `problem`: fix it before going on. |
| `pyaddin_delete` | `{name}` | |
| `pyaddin_button` | `{label, script, panel?, tip?, inputs?, remove?}` | Puts a button on the PyAddins tab (its values checked against the script); `remove: true` takes it off. |
| `pyaddin_run` | `{name, inputs?, selection?, timeout?}` | `ok`, `message` (what `main` returned), `log`, `select`, or `error` with the script's line. Timeout 120 s by default. |

- On the server's own session a run is one undo step (`undo`); on a window's (`--connect`), each command is one.
- With `mcp --read-only` only `pyaddin_list` and `pyaddin_read` answer: a script is Python and could write anything.
- `bimcraft-cli skill` prints the skill; `bimcraft-cli skill install [DIR]` installs it.
- The protocol: `bimcraft.py run SCRIPT` speaks JSON a line at a time on its standard input and output; each request is a command
  through the same bridge as MCP. Scripts are at most 1 MB, and the folder lists 500 at most.

Related: [[Plugins]] (sandboxed WebAssembly plugins), [[Working with Agents]], [[All Commands]].
