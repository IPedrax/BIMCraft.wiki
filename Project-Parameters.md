# Project Parameters

**Project parameters** are values of your own that each element of chosen categories can hold: a fire rating on walls and doors,
a finish on rooms. They can be **scheduled**, **tagged**, **filtered**, used in **formulas**, and written to **IFC**.

**On this page:** [Manage > Project Parameters](#manage--project-parameters) · [Setting values](#setting-values) · [Dictionaries and shared parameters](#dictionaries-and-shared-parameters) ·
[For agents](#for-agents)

---

## Manage > Project Parameters

One window for project and shared parameters (BIMCraft makes no difference between them: every one has a **GUID**).

| Tab | What it does |
|---|---|
| **Parameters** | **Add Parameter**: name, type (text, whole number, number, length, area, volume, angle, yes/no), **instance** or **type**, group, description, editable. **Import/Export** and **Batch Actions** (duplicate, delete, merge, purge) work on what's ticked. |
| **Categories** | A table: tick a parameter and what it's for. |
| **Families** | Add parameters to many families at once, each a family's own or tied to a project or dictionary parameter. |
| **Transfer** | Copy a family's parameters to others. |
| **Dictionaries** | What the project takes from each dictionary and whether it is behind the file's revision; **Check**, **New**, **Open**, **Save as new revision**, **Update Project**. |

Making a parameter a **type** parameter wipes its elements' values; making it an **instance** one copies each type's value to its elements.
Importing shows every row first, lets you pick instance or type per row, and asks what it can't tell.

## Setting values

Select an element: its project parameters are in **Properties** (under their group), or use `modify`. A **type** parameter's value
is set in **Type Properties**. Parameters can be **read-only**, **hidden**, or **hidden when empty**.

## Dictionaries and shared parameters

A **dictionary** (`.bimparams`) is a file of definitions you share between projects: each parameter with its GUID, kind,
categories and scope. **Shared Parameters** reads and writes a plain-text shared parameters file.

### In pictures

![Manage > Project Parameters](images/dlg-project-parameters.png)

*Manage > Project Parameters.*

---

## For agents

```text
@w = wall {"points": [[0,0],[4000,0]]}
door {"at": [1000, 0]}
parameter {"name": "Fire rating", "kind": "text", "categories": ["wall", "door"], "scope": "instance", "group": "identity-data"}
modify {"id": "@w.ids.0", "params": {"Fire rating": "EI 60"}}
parameter_batch {"ops": [{"op": "duplicate", "name": "Fire rating", "as": "Acoustic rating"}], "dry_run": true}
parameter_list {}
```

| Command | Params |
|---|---|
| `parameter` | `{name, kind?, categories?, sets?, classification?, rename?, delete?, description?, group?, read_only?, scope?: instance\|type, dictionary?}` |
| `parameter_list` | `{}`: every parameter with id, GUID, whether shared, settings and what uses it. |
| `parameter_batch` | `{ops: [{op: set\|delete\|duplicate\|rename, …}], dry_run?}`: all or none, one undo step. |
| `parameter_import`, `parameter_export`, `parameter_merge`, `parameter_purge` | Files and cleanup. |
| `dictionary`, `dictionary_mount` | `{path, name?, version?, add?, names?, merge?, remove?, skip_conflicts?}` makes or loads a `.bimparams`. |
| `shared_parameters` | `{path, action?: list\|create\|add_group\|add\|load\|export, …}` |
| `family_parameter_add`, `family_parameter_transfer`, `type_parameter` | Family-level parameters. |

Values: `modify {id, params: {name: value}}` (`null` takes one away). IFC: written in a `Project Parameters` property set (or the
set each came from), typed as they were.

Related: [[Schedules]], [[Project Information]], [[Types and Materials]].
