# Classification

**Classification** gives each element a **code** from a system the industry uses, so cost plans, specifications, asset registers
and clients' standards can read the model: *Ss_25_10_30_35, Brick and block wall systems* in Uniclass, *23-17 11 00* in
OmniClass, *3E 14 02* in NBR 15965. **Manage > Classification Manager (CI)** does it by hand, or with your **AI assistant**,
and checks what is left.

**On this page:** [Systems](#systems) · [1. Load a table](#1-load-a-table) · [2. Load the parameters](#2-load-the-parameters) ·
[3. Classify by hand](#3-classify-by-hand) · [3. Classify with the AI](#3-classify-with-the-ai) · [Check what's left](#check-whats-left) ·
[IFC](#ifc) · [For agents](#for-agents)

---

## Systems

| System | Where it is used |
|---|---|
| **Uniclass 2015** | UK (NBS) |
| **OmniClass** | North America |
| **UniFormat**, **MasterFormat** | North America (CSI): elements, and specifications by work result |
| **NBR 15965** | Brazil |
| **CoClass** | Sweden |
| **CCI** | Denmark and others |
| **NL-SfB** | The Netherlands |
| **COBie 2.4** | Asset data for facility managers: maker, model, warranty, serial numbers… |
| **Custom** | Any table of your own, under a name you give it |

**BIMCraft ships no table.** Their publishers own them: you load the edition you hold, from its `.csv` or `.xlsx`. The project
then keeps it, so it opens without the file.

## 1. Load a table

1. **Manage > Classification Manager**, **System** tab. Pick the **classification system**.
2. Each of its tables has a row. Click **Load Table…** and choose the file.
   - Columns are found by their headings, in the systems' languages (Code, Number, Código, Kod…; Title, Description, Descrição,
     Benämning…). With no heading it knows, the first two columns are the code and the title.
   - A file holding several tables (all of Uniclass in one sheet) is cut to the one asked for.
   - Codes are compared by their letters and digits: `Ss_25_10` is `SS 25 10`.
3. Loading a **newer edition** replaces the table and says what it adds, removes and retitles.

![The Classification Manager's System tab: a row for each table, with Load Table…](images/dlg-classification-systems.png)

## 2. Load the parameters

Click **Load Parameters**. For each table, the project gets two parameters, such as **Uniclass Ss Number** and **Uniclass Ss Title**.
They have the same GUIDs in every project, so schedules, dictionaries and IFC line up across projects.

**Whose code is it?** Decided table by table (the window's tooltip says why), and you may change it before loading:

- **What a thing is** (a product, a system, an element's function, a work result) is the same for every element of a type, so it
  is a **type** parameter: classify a type once and all its elements have the code.
- **A space's** code (Uniclass SL, OmniClass 13, NBR 4A) is **each room's**.
- **COBie**: the Type sheet's fields (maker, model, warranty, expected life) are the type's; the Component sheet's (serial
  number, installation date, warranty start, tag, bar code, asset identifier) are each element's; the Space sheet's each room's.
  COBie's Category fields take another system's codes, written `code: title`.

## 3. Classify by hand

The window stays open beside the views and **follows the selection**.

1. Select an element (or several of one type). The **By Hand** tab shows what you selected, with its codes now.
2. It lists the **candidate codes** for its category. **Search** by code or title, or switch to the **Whole table** as a tree.
3. Click a code: the selection has it, and its title, written from the table.
4. **Next Unclassified** selects the next type (or element) with no code. A count says how much is classified.

![By Hand: the selection's candidate codes, and how many are classified](images/dlg-classification-by-hand.png)

## 3. Classify with the AI

The **AI Agent** tab asks the **AI assistant's** model ([[Assistant]]): the provider, model and key of **File > Settings >
Assistant**.

1. Choose the tables and what to classify (what has no code, or everything).
2. **Ask the Agent.** The first time, the tab says exactly **what leaves your machine** (each type's category, family, type name,
   materials, levels, hosts and sizes, and the candidate codes), to which provider and on whose key; the button reads **Agree
   and Ask the Agent**. Nothing is sent before that click.
3. It runs in batches, with **Cancel**. Each proposal comes back with its **confidence** and its **reason**.
4. Every answer is checked against your tables: a code that isn't in them, or a row that isn't in the project, is left out, and
   said so.
5. Review: proposals over the confidence threshold are ticked (**Tick by Confidence**, **Accept from confidence**). Untick any you
   disagree with, then **Apply**: the ticked ones are written as **one undo step**.

With no key, the button isn't there; the tab says why and **Assistant settings** opens the page.

**A chat window instead:** **Copy Brief** copies the instructions and the brief; paste the AI's answer under **Or paste an answer:**
and **Read Answer**. It is reviewed the same way.

## Check what's left

The window's count, and **Next Unclassified**, show what has no code. After loading a new edition, codes the table no longer holds
are listed too. A **schedule** with the Number and Title parameters as fields shows every code at once ([[Schedules]]).

## IFC

- **Export:** each system goes out as an `IfcClassification`, each code held as an `IfcClassificationReference`, tied to its
  elements by `IfcRelAssociatesClassification`. IfcOpenShell reads them back.
- **Import:** codes in an IFC file come back into the system's own parameters (Uniclass Pr Number for `Pr_…`, OmniClass 23 Number
  for `23-…`), with the same GUIDs, even with no table loaded. A project classified here survives going out to IFC and back.

### Good to know

- No table is bundled, and nothing is sent anywhere unless you click **Agree and Ask the Agent** with your own key.
- Text from the project (type and material names) is treated as data by the AI, never as instructions.
- Not yet: COBie's Job, Floor and Facility sheets, and codes on IFC type objects (they go on the occurrences).

### If something goes wrong

| Message or problem | What to do |
|---|---|
| *Load a system's table and its parameters first* | On the **System** tab, **Load Table…** and **Load Parameters**. |
| A code you typed is refused | It isn't in the loaded table, or is written another way. Pick it from the list. |
| No **Ask the Agent** button | Give a key in **File > Settings > Assistant**. |
| *That holds no JSON answer.* | The pasted text has no answer in it. Ask the chat again for the JSON the brief describes. |
| Stairs and ramps get no type code | They have no types here: type tables leave them out. |

---

## For agents

The MCP server and the CLI reach no network: the agent is the AI. Load tables and parameters, read the brief, answer it, check the
answer, write it.

```text
classification_systems {"system": "uniclass"}
classification_table {"path": "Uniclass2015_Ss.csv", "system": "uniclass", "table": "Ss"}
classification_parameters {"system": "uniclass", "tables": ["Ss"]}
classification_brief {"tables": ["Uniclass Ss"], "rows": "unclassified"}
classification_answer {"answer": {"rows": [{"key": "<type GUID>", "table": "Uniclass Ss", "code": "Ss_25_10_30_35", "confidence": 0.9, "reason": "brick exterior wall"}]}}
classify {"assign": [{"target": "<type GUID>", "table": "Uniclass Ss", "code": "Ss_25_10_30_35"}]}
classification_check {}
```

| Command | Params |
|---|---|
| `classification_systems` | `{system?: uniclass\|omniclass\|uniformat\|masterformat\|nbr15965\|coclass\|cci\|nlsfb\|cobie}`: the systems, their tables, which parameters each fills, whose value each is and why, how a code is written; also the tables loaded and the parameters bound. |
| `classification_table` | `{path, system, table?, name?, edition?, prefix?, dry_run?}` reads a table from `.csv` or `.xlsx`. `system: custom` with a `name` loads your own. `dry_run` says what a new edition adds, removes and retitles. `{name, remove: true}` takes one out. |
| `classification_parameters` | `{system, tables?, scopes?: {key: instance\|type}, categories?: {key: [...]}, cobie?: {Type: table, Space: table}, sheets?: [Type, Component, Space], dry_run?}` makes and binds a system's parameters. |
| `classification_brief` | `{tables?, rows?: unclassified\|all, elements?, candidates?: 60, files?: true}`: one row per type (or element) with category, family, type, materials, levels, hosts, sizes and count, the candidate codes, the instructions and the answer's JSON Schema. `files` points at the full tables as `.csv` instead. |
| `classification_answer` | `{answer}`: an answer (`{rows: [{key, table, code, confidence, reason}]}`, JSON or text holding it) checked against the project: what can be applied and what can't, and why. Writes nothing. |
| `classify` | `{assign: [{target, table? \| parameter?, code \| null}], dry_run?}`: all or none. `target` is an element's id or GUID, or a type's GUID; the code must be in its table, and its title is written with it. |
| `classification_check` | `{table?}`: for each bound parameter, how many are classified, which aren't, and which hold a code the table doesn't. |

Related: [[Project Parameters]], [[Schedules]], [[IFC]], [[Assistant]].
