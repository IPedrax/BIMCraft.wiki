# Plugins

**Plugins** add your own tools to BIMCraft. (For quick tools of your own in Python, with a form and a ribbon button, see
[[PyAddins]].) A plugin is a **WebAssembly** module that runs in a **sandbox**: it has no files,
clock, randomness or network, and reaches the model **only through commands**, so validation and rollback apply to it too.

**On this page:** [Install a plugin](#install-a-plugin) · [What a plugin can do](#what-a-plugin-can-do) · [Write one](#write-one) · [For agents](#for-agents)

---

## Install a plugin

Put the plugin's **folder** (it holds `plugin.json` and a `.wasm` module) in the plugins folder, and restart BIMCraft:

| System | Folder |
|---|---|
| Linux | `~/.config/bimcraft/plugins` (or `$XDG_CONFIG_HOME/bimcraft/plugins`) |
| Windows | `%APPDATA%\BIMCraft\plugins` |
| macOS | `~/Library/Application Support/BIMCraft/plugins` |

`BIMCRAFT_PLUGINS` points somewhere else; set it empty to turn plugins off. **Manage > Plugins** lists them, shows why a broken one
was skipped (a broken plugin never stops the others), and turns them on and off. Each plugin's **ribbon tab and panel** appear after
a restart.

## What a plugin can do

Its functions take JSON parameters and call BIMCraft commands: make elements, change them, read the model. **One call is one undo
step** named after it; a failing call leaves no step and no change. Limits: **64 MB** of memory, about **a second** of fuel, **1000**
commands a call, **16 MB** of reply. Commands that read or write files need a **permission** you grant.

## Write one

Build a module for `wasm32-unknown-unknown` with **`bimcraft-plugin-sdk`** (a Rust crate), and describe it in `plugin.json`: its id,
version, author, the **host ABI** (1), its functions with their JSON parameters, and the ribbon tab and panel each sits on. The
manifest is read **strictly**: an unknown key is an error. The full reference and a sample are in the repository
(`docs/areas/plugins.md`, `crates/plugin-sdk`).

---

## For agents

A plugin's functions register as **commands** in the session (`Session::register`, `engine::ExternalCommand`), so they appear in
`bimcraft-cli commands` and run like any other. Nested commands a plugin makes are subject to the same rules (a guest in Co-Work
can't reach files through one). The WASM interpreter, limits and manifest checks live in `crates/plugin`; the core knows nothing of
WASM. Related: [[All Commands]], [[Co-Work]].
