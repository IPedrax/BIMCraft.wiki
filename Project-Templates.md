# Project Templates

Start every project from the levels, types, materials, view settings and sheets you always use. A template is a `.bimt` file;
**New** lists the ones you use and starts a fresh project from the one you pick.

> Project templates as described here come with [pull request #503](https://github.com/IPedrax/BIMCraft/pull/503), after 0.12.

**On this page:** [What a template is](#what-a-template-is) · [Start a project from a template](#start-a-project-from-a-template) ·
[Make a template](#make-a-template) · [Manage your templates](#manage-your-templates) · [For agents](#for-agents)

---

## What a template is

A `.bimt` holds what a `.bimc` project holds: levels, grids, wall, floor and roof types, materials, families, view templates, line
styles, title blocks and sheets, project parameters, and any elements you leave in it. The difference is how it opens:

- BIMCraft **reads the template and lets the file go**. What it holds becomes a **new, unsaved project**, with nothing to undo.
- **Save** asks where to put the new project. The template is never written over, however many projects start from it.

## Start a project from a template

**File > New > Project**, **Ctrl+N**, or **New Project** on the start page opens a small window:

| Choice | What it does |
|---|---|
| A template, by its file name | A new project with the template's content. Two templates with the same name show their folder too. |
| **Empty Project** | The empty project New always made: Level 1 and Level 2, named in your interface's language. |
| **Browse…** | Pick any `.bimt` in the system's file dialog. It opens, and is listed first from then on. |
| **Cancel** | Nothing changes. |

New lists your **first ten** templates. When you keep more, a line under the list says how many more are in
**File > Settings > Templates**. Move one up there to list it in New.

If the project you have open has unsaved changes, BIMCraft asks about them first, as Open does. A template whose file was moved
or deleted is reported and taken off the list.

Opening a `.bimt` by other ways (**File > Open**, a double-click in the file manager, dropping it on the window) does the same:
a new, unsaved project from it, and the template is added to your list.

![File > New: the New Project window](images/dlg-new-project.png)

*New Project, with twelve templates kept: the first ten listed, Empty Project and Browse….*

## Make a template

1. Set up a project the way you want new ones to begin: levels, types, materials, view templates, title blocks, sheets.
2. **File > Save As > Template…** and give it a name. BIMCraft writes a `.bimt` and adds it to your list.

The project you were working on **keeps its own file**: the next **Save** writes the `.bimc` as before, and the project is still
unsaved if it was before. Typing a `.bimt` name in **Save As > Project…** saves a template the same way.

To change a template, start a project from it, make the changes, and **Save As > Template…** over the old `.bimt`.

![File > Save As: Project… and Template…](images/menu-save-as-template.png)

*File > Save As: a project or a template.*

## Manage your templates

**File > Settings > Templates** shows every template you keep, in the order New lists them:

| Button | What it does |
|---|---|
| **Add…** | Adds a `.bimt` from the file dialog, at the end of the list. |
| **Remove** | Takes the selected template off the list. The file is left where it is. |
| **Move Up**, **Move Down** | Change the order. A line marks where New's ten end: move a template above it to list it in New. |

A template whose file can't be found is marked *(not found)*. Up to 200 templates are kept.

The list is yours, not a project's: it is kept in `templates.json` in your BIMCraft settings folder, beside the recent files
list. Projects carry no list of templates, and a template you share is just a file the other person adds.

![File > Settings > Templates](images/dlg-settings-templates.png)

*Settings > Templates: all twelve, the two below the line not listed by New.*

---

## For agents

```text
open {"path": "Office.bimt"}
open {"path": "house.bimc", "as_template": true}
save {"path": "Office.bimt"}
```

| Command | Params |
|---|---|
| `open` | `{path, as_template?}`: a `.bimt`, or any project with `as_template: true`, opens as a new project with no file. The reply says `template: true`; `save` then needs a `path`. |
| `save` | `{path}` ending in `.bimt` writes the project as a template. The session keeps its own file; the reply says `template: true`. |

The list New shows belongs to the desktop, not the engine, so the CLI and MCP open templates by path. See [[Projects and Files]].
