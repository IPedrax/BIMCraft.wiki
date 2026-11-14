# Customizing the Desktop

Make BIMCraft look and work the way you like: the **BIMCraft** or **Rev** look, light or dark, your own colours, fewer tools
for a small project, your own keyboard shortcuts, and saved layouts you can switch between. None of this is stored in a project:
it's yours, in your settings file, and the same for every project.

**On this page:** [Settings](#settings) · [The two looks](#the-two-looks) · [Themes and colours](#themes-and-colours) ·
[Project scale](#project-scale-sketch-studio-team) · [Edit Tools](#edit-tools) · [Presets](#presets) ·
[Keyboard shortcuts](#keyboard-shortcuts) · [Find](#find-ctrlk) · [For agents](#for-agents)

---

## Settings

<img src="images/icons/settings.png" width="32" height="32" alt="Settings icon">

**File > Settings**, **Ctrl+,** or the cog. Its pages:

| Page | What's on it |
|---|---|
| **User Interface** | **Profile** (BIMCraft or Rev), **Theme**, accent and own colours, **Layout** (floating cards or flush, ribbon minimized), **Palettes**, **Presets**, **Plans** (the view's name in the corner, highlight under the cursor), **Title bar** (the system's own frame), **Interface scale**, show shortcut keys in tooltips, interface language. |
| **Files** | Folder for new projects, open the last project at start, reopen the views that were open, **autosave** (a recovery copy every N minutes), **compressed save**, undo steps kept. |
| **3D view** | Draw on the graphics card, resolution (full, half), smooth lines, background (plain, sky), fill what the section box cuts, selection and highlight colours. |
| **Performance** | Redraw views in the background. |
| **Updates** | Look for a new version at start ([[Updates]]). |
| **Agents** | The control port: let agents work on the open project, read-only or editing ([[Working with Agents]]). |
| **Assistant** | The AI chat's provider, model and key ([[Assistant]]). |
| **Co-Work** | Working together over the network ([[Co-Work]]). |

![File > Settings](images/dlg-settings.png)

## The two looks

| | **BIMCraft** (default) | **Rev** |
|---|---|---|
| Tools | The **Tools palette** on the left: a rail of tab icons, the tools in rows beside it. | Revit's **ribbon** across the top. |
| Right side | The **Inspector** (Properties) over the **Navigator** (Project Browser). | Properties over the Project Browser, on the left. |
| Find | A wide button on the title bar. | An icon. |

Both have **every** tool and feature; only the look differs. Switch in **Settings > User Interface > Profile**.

The rail's tabs: Architecture, Structure, Plumbing, Electrical, Lightning Protection, Data, Insert, Annotate, Massing,
Collaborate, View, Manage, Modify, and one per plugin.

| The Tools palette (BIMCraft) | The ribbon (Rev) |
|---|---|
| ![The Architecture tools in the palette](images/palette-architecture.png) | ![The Architecture tab of the ribbon](images/ribbon-architecture.png) |

More of each tab's tools: see each tool's page, and [[Tool Icons]].

## Themes and colours

**View > Dark Mode**, or Settings > User Interface > **Theme**:

- **As the System** (follows your computer), **Light**, **Dark**;
- **Dark UI, Light Canvas**: a dark interface around white drawings;
- dark presets: **Dracula**, **Midnight**, **AMOLED**.

Over any of them:

- **Accent colour**: the colour of what's selected, the open tab, buttons. Pick any colour: BIMCraft adjusts its lettering so
  it stays readable.
- **Panel colour**: the ground of the ribbon, palettes, bars and dialogs.
- **Canvas colour**: what views are drawn on. The drawing's lines turn light on a dark canvas and dark on a light one.
- **Text colour**: made darker or lighter where it wouldn't be readable.

Each has a **Reset**. Sheets always stay white paper.

![The sample house in the dark theme](images/dark.png)

## Project scale: Sketch, Studio, Team

A chip on the title bar sets how much of BIMCraft you see:

| Scale | Leaves out |
|---|---|
| **Team** (default) | Nothing. |
| **Studio** | Design options, links and inquiry. |
| **Sketch** | Also sheets, phasing and view templates. |

Hidden tools are still in **Find** (Ctrl+K). The chip's menu also lists your presets and **Edit Tools**.

## Edit Tools

To hide tools you never use:

1. Click **Edit Tools** (top of the Tools palette, or the scale chip's menu).
2. Every tool becomes a box: untick the ones to hide.
3. Click **Done**.

They're gone from the ribbon and the palette, but **Find** still has them. **Settings > User Interface > Presets** shows every
tool again.

## Presets

A **preset** saves, by name, where the palettes are, the tools shown, the scale and the layout: one for modelling, one for
documentation, one for a small laptop screen.

**Settings > User Interface > Presets**: **save** the layout you have now under a name, **use** one, **delete** one. The scale chip
lists them for a quick switch.

## Keyboard shortcuts

Shortcuts are two letters typed **with Ctrl held** (Cmd on a Mac): Ctrl, then **W A** for Wall.

**Manage > Shortcuts** (or **KS**) lists every shortcut by what it does.

![Keyboard Shortcuts](images/dlg-keyboard-shortcuts.png)

- **Add**: pick an action, type two letters or digits.
- **Edit**: change one. Yours are tried before the defaults.
- **Load File**: read shortcuts from JSON (`{"WA": "Wall"}`), from **Revit's own shortcut file**, or from `KEY - Name` lines.

A letter that is also a Ctrl key of its own (S save, O open, N new, K find, P export, D start page, Z undo, Y redo, 1 Properties)
waits half a second for a second letter: Ctrl+S then A is *Select All Instances*; Ctrl+S alone saves.

Every shortcut: [[Keyboard Shortcuts]].

## Find (Ctrl+K)

**Ctrl+K** opens **Find**: type any part of a tool's or a view's name. Enter takes the first, a click the one you want, Esc
closes it. It lists every tool, even ones hidden by the scale or Edit Tools, with its shortcut, and every view you can open.

![Find: type a few letters of a tool or view](images/dlg-find.png)

## The start page

**Ctrl+D** or **Home** on the Quick Access Toolbar shows the **start page** over the project: **New Project**, **Open**, the
**Sample Project**, recent files with pictures of them, and **New Family**. Click Home again to go back.

![The start page](images/start-page.png)

---

## For agents

These are the window's own settings, kept in `settings.json` in the user's settings folder; no command changes them, and no
project holds them. Agents working on the open window through the control port see the same project whatever the look
([[Working with Agents]]).

- The shortcut list as JSON: `bimcraft-cli commands` gives each command's `aliases` (its shortcuts).
- A shortcut file for **Load File**: `{"WA": "Wall", "QQ": "Measure"}`, up to 64 KiB.
