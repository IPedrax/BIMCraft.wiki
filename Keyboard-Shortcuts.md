# Keyboard Shortcuts

BIMCraft uses Revit's **two-letter shortcuts**. **Hold Ctrl (Cmd on a Mac) and type the two letters** over a view: **Ctrl+W A**
starts Wall. A letter that is also a Ctrl key of its own (S saves, Z undoes) waits half a second for a second letter, and does its
own job if none comes or you let go of Ctrl. **Ctrl+K** finds any tool or view by typing its name.

**KS** opens the list: add your own, change one, load a file (JSON, Revit's `<Shortcut>` lines, or `KEY - Name` lines), restore
the defaults. They're kept in `settings.json`.

---

## Drawing and placing

| Keys | Tool | Keys | Tool |
|---|---|---|---|
| WA | Wall | CL | Column |
| DR | Door | CM | Component |
| WN | Window | RM | Room |
| LL | Level | GR | Grid |
| RP | Reference Plane | MS | Mass |
| MF | Mass Floors | WB / FB / RB | Wall / Floor / Roof by Face |
| UF | Update to Face | MH | Show Mass |
| BM | Beam | FI | Isolated Footing |
| FW | Wall Footing | RF | Reinforce |
| PI | Pipe | DU | Duct |
| PX / PF / PA | Plumbing Fixture / Fitting / Accessory | CN | Conduit |
| CT | Cable Tray | EW | Wire |
| EE / DV / LF | Electrical Equipment / Device / Lighting | DC / GC | Down / Earthing Conductor |
| AT / EG / IB | Air Terminal / Earthing Electrode / Inspection Box | CB | Cabling |
| DT / VO / RK / PB | Data Outlet / Voice Outlet / Rack / Patch Panel | LK | Link Model |

## Modify

<img src="images/icons/modify.png" width="32" height="32" alt="Modify icon">

| Keys | Tool | Keys | Tool |
|---|---|---|---|
| MV | Move | CO | Copy |
| RO | Rotate | MM / DM | Mirror (pick / draw axis) |
| AL | Align | TR | Trim/Extend to Corner |
| SL | Split | OF | Offset |
| DE | Delete | MA | Match Properties |
| PN / UP | Pin / Unpin | PJ | Join into Polyline |
| FL | Fillet | EX | Explode Polyline |
| PT | Paint | CS | Create Similar |
| SA | Select all of the same type | GP / UG | Create Group / Ungroup |

## Groups, curtain walls and stairs

| Keys | Tool | Keys | Tool |
|---|---|---|---|
| MG | Place Model Group | GE | Edit Group |
| EM | Exclude (a group's member) | RA | Restore All Excluded |
| CG | Add Curtain Grid | AS | Add/Remove Segments |
| PW | Replace Panel with Wall | BC | Building Codes |
| CK | Code Check (a stair) | TS | Convert Stair to Sketch |
| SY | Separate Storeys | | |

## Annotate

| Keys | Tool | Keys | Tool |
|---|---|---|---|
| DI | Aligned Dimension | TG | Tag by Category |
| TX | Text | EL | Spot Elevation |
| PC | Spot Coordinate | DL | Detail Line |
| FR | Filled Region | LW | Linework |
| ME | Measure | | |

## Views

| Keys | Does |
|---|---|
| CR | Section |
| DP | Duplicate View |
| VV / VG | Visibility/Graphics |
| FT | Filters |
| VT | View Templates |
| TB | Title Blocks |
| PH | Phasing |
| DO | Design Options |
| DW | Demolish |
| UN | Project Units |
| GD | Graphic Display Options |
| WF / HL / SD | Wireframe / Hidden Line / Shaded |
| TL | Thin Lines |
| ZF / ZE / ZA | Zoom to fit |
| PP | Show or hide Properties |
| KS | Keyboard Shortcuts |

## Hiding

| Keys | Does |
|---|---|
| EH | Hide Element |
| VH | Hide Category |
| EO | Override Graphics |
| EU | Unhide Elements |
| VU | Unhide Category |
| HH / HC | Temporarily hide elements / categories |
| HI / IC | Temporarily isolate elements / categories |
| HR | Reset temporary hide/isolate |
| RH | Reveal hidden elements |

## Snaps (while a tool asks for a point)

| Keys | Snaps to |
|---|---|
| SE | Endpoints |
| SM | Midpoints |
| SI | Intersections |
| SC | Centres |
| SP | Perpendicular |
| SN | Nearest |
| SQ | Quadrants |
| ST | Tangents |
| AG / OG | Alignment Guides / Orthogonal Guides |
| SO | Nothing |
| SS | All snaps back |

## Windows and other

| Keys | Does |
|---|---|
| 3D | Open the 3D view |
| MD | Modify |
| SB | Floor: Structural |
| BX | Section Box |
| LO | Location |
| AI | Assistant (chat) |
| CW | Co-Work |
| PP / VP | Properties |
| NP | Project Browser |
| UE | Unhide Elements |
| FY | Fly Mode (3D view) |
| UD | Underlay Settings |
| CI | Classification Manager |
| PY | PyAddins Player |
| RS | Run Script (the script open in the Player) |
| LS | Reload PyAddins |
| NS | New Script (PyAddins) |
| XS | Stop the running script |

## Plain keys

| Keys | Does |
|---|---|
| Ctrl+Z / Ctrl+Y | Undo / Redo |
| Ctrl+N / O / S | New / Open / Save |
| Ctrl+D | Home (start page) |
| Ctrl+, | Settings |
| Ctrl+K | Find |
| Esc | Cancel or clear |
| Enter | Finish a chain or sketch |
| Space | Flip or turn what you're placing; flip selected walls |
| Tab | Reach what's underneath |
| Delete | Delete |

Some shortcuts above are BIMCraft's own where Revit has none (UF, MH, EX, PN, AT, EG, IB, DT, VO, RK, PB…). The defaults are in
`shortcuts.rs`; yours override them.

### In pictures

![Manage > Shortcuts (KS)](images/dlg-keyboard-shortcuts.png)

*Manage > Shortcuts (KS).*

---

## For agents

A shortcut is an alias of a command: `bimcraft-cli commands` lists each command's `aliases`. [[All Commands]] shows them.
Shortcuts are a desktop convenience; scripts and MCP always use command ids.
