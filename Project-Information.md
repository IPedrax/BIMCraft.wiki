# Project Information

The project's name, number, client, address and more: the values title blocks and sheets print.

---

## Manage > Project Information

Fill in: **Name**, **Number**, **Client**, **Address** (several lines), **Status**, **Issue Date**, **Author**, **Organization**,
**Organization Description**, **Building**. Project parameters of the *Project* category appear too. Sheets' title blocks read these.

### In pictures

![Manage > Project Information](images/dlg-project-information.png)

*Manage > Project Information.*

---

## For agents

```text
project_info {"name": "Wiki House", "number": "2026-01", "client": "Acme", "address": "1 Main St\nTownsville"}
project_info {}
```

`project_info {name?, number?, client?, address?, status?, issue_date?, author?, organization?, organization_description?, building?, params?}`:
each field is text (`""` empties it; only `address` has lines, by `\n`). `params` sets values of project parameters for the `project`
category. With nothing, it answers what it holds. See [[Sheets]] (title block fields) and [[Project Parameters]].
