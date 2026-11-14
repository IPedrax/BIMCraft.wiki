# Undo and Redo

Every change you make is one **undo step**. You can take back as many as you like, up to the last **200**.

**On this page:** [Undo and redo](#undo-and-redo-1) · [For agents](#for-agents)

---

## Undo and redo

- **Ctrl+Z** undoes, **Ctrl+Y** redoes, or use the buttons on the title bar.
- The **arrow beside Undo** lists the steps, newest first, named for what each did (*Create Walls*, *Delete Door*) or by its
  command (*Move*). Hover to see which steps would be undone; click to undo (or redo) all of them at once.
- A tool that places many things is **one step per click**; an agent's whole script can be one step.
- Views you open, the selection and temporary hide/isolate are **not** steps.
- In a **Co-Work** session, Undo takes back **your own** edits. If someone changed the same thing after you, it says who.

---

## For agents

```text
wall {"points": [[0,0],[4000,0]]}
undo {}
redo {}
```

- `undo {count?}` and `redo {count?}` (default 1). Reply: `{count, undone: "<step name>"}`.
- An `atomic` script (`script {text, atomic: true}`) is one step; a failed command changes nothing and makes no step.
- `inspect` lists the `history` of step names.
