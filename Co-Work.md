# Co-Work

**Co-Work** lets several people edit **one project at the same time**. One person **hosts** the project; the others **join**.
Everyone sees the others' edits, cursors, cameras and selections.

**On this page:** [Host a session](#host-a-session) · [Join a session](#join-a-session) · [While you work](#while-you-work) · [Network](#network) · [For agents](#for-agents)

---

## Host a session

1. Open the project. **Collaborate > Co-Work (CW).**
2. Click **Host**. You get a **16-letter code**. Tell it to the others.

## Join a session

1. **Collaborate > Co-Work (CW).** On the same network, the session appears in the **Join** list.
2. Type the **code**. From another network, also type the host's **address and port**.
3. Someone without the code can **ask to join**: both sides compare **six digits** first. A host can **hand the session** to a guest.

## While you work

- A guest's edits go to the host, and everyone's edits reach everyone. A guest's window keeps the host's project **read-only** and
  keeps it so when the session ends (save it as a file of your own).
- **Undo** takes back **your own** edits, and tells you who changed the same thing after you when it can't.
- Everyone sees the others' **cursors, cameras and selections** in their colours (plans, sections, sheets, 3D).
- A guest's **Run Script and imports** go to the host. File commands are refused for guests, so nobody reaches the host's disk.
- The **AI chat is shared**: whoever has an AI key uses their own; one with none is lent the host's (or a guest's who agrees). **A
  key never leaves its owner's machine.**
- A host can let guests **only look**.

## Network

Everything between the windows is **encrypted under the code**. The window listens on **0.0.0.0, port 41730** by default
(**File > Settings > Co-Work**). From another network you need to **forward the port** or use a **VPN**: that's yours to set up.

### In pictures

**The Collaborate tools: the Tools palette (BIMCraft look) and the ribbon (Rev look)**

| Tools palette | Ribbon |
|---|---|
| ![The Collaborate tools: the Tools palette (BIMCraft look) and the ribbon (Rev look)](images/palette-collaborate.png) | ![The Collaborate tools: the Tools palette (BIMCraft look) and the ribbon (Rev look)](images/ribbon-collaborate.png) |

![The Co-Work window: host a session or join one](images/dlg-cowork.png)

*The Co-Work window: host a session or join one.*

---

## For agents

`cowork::run_for_guest` runs a guest's command on the host as that guest, in the guest's phase and design option. While it runs,
`Session::execute` refuses every command that reads or writes a file (a command's `files` field, or any `path`/`save` parameter),
including a plugin's nested commands. With `edit` off, edits are refused with a message and reads still answer. Undo takes
the caller's **own** edits (`undo {count?}`), and is refused saying who changed the same elements after. Design: `COWORK-PLAN.md` and
`docs/areas/cowork.md` in the repository. Related: [[Working with Agents]], [[Undo and Redo]].
