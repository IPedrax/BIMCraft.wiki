# 3D View

An interactive 3D view of the whole model: orbit, pan, zoom, cut with a section box, look through a camera, paint faces.

**On this page:** [Moving around](#moving-around) · [Fly mode](#fly-mode) · [Visual style](#visual-style) · [Section box](#section-box) · [Perspective and cameras](#perspective-and-cameras) ·
[Work plane and drawing in 3D](#work-plane-and-drawing-in-3d) · [Paint](#paint) · [For agents](#for-agents)

---

## Moving around

Open it with the **cube** on the title bar, **View > 3D View**, or **{3D}** in the Project Browser.

| To | Do |
|---|---|
| Orbit | **Shift** + middle mouse button, drag |
| Pan | Middle mouse button, drag |
| Zoom | Mouse wheel |
| Back to the default view | **Home** in the navigation bar |
| Select | Click; or drag a box, as in a plan |

The **navigation triad** (a small axis cube) turns the view to look along an axis. A 3D mouse (SpaceMouse) works too.

![The sample house in 3D](https://raw.githubusercontent.com/IPedrax/BIMCraft/main/docs/images/sample-3d.png)

![The 3D view in the window](images/window-3d-view.png)

## Fly mode

Fly through the model as in a game. **Fly Mode (FY)**, or the **wing** on the 3D view's control bar, turns it on and off.

| To | Do |
|---|---|
| Fly forward / back | **W** / **S** (where the view looks) |
| Fly left / right | **A** / **D** |
| Rise / fall | **Q** / **E** |
| Look around | Move the mouse: the view turns about your eye |
| Faster / slower | Mouse **wheel** (it starts at a speed that crosses the model in about eight seconds); hold **Shift** for 4× |
| Stop flying | **Esc**, **FY** or the wing again |

- A banner over the view says you are flying, your speed (m/s, or ft/s in imperial units) and the keys.
- While flying the window holds the pointer, hidden, and clicks do nothing. **Ctrl+S** still saves and **Alt**+drag still turns the view.
- A parallel view turns to **perspective** when you start, since only a perspective view has an eye.
- In a **camera** view, where you flew to is saved to the camera when you stop: the whole flight is one step to undo.
- Fly mode ends by itself when you leave the 3D view, open a family, open a dialog that takes the keys, or switch to another window.
- It is for the 3D view only: elsewhere, FY says so.

![Fly mode: the banner over the 3D view with the speed and the keys](images/fly-mode.png)

*Fly mode: the banner over the 3D view with the speed and the keys.*

## Visual style

View control bar, **Visual Style**: **Shaded** (lit, in materials' colours and textures), **Hidden Line** (paper-white with edges),
**Wireframe** (every edge). Shortcuts **SD**, **HL**, **WF**. **Graphic Display Options (GD)** adds **edges**, **silhouettes**
(an outline 1 to 10 px wide) and **ambient shadows** (soft shadows in corners).

## Section box

**Section Box:** six planes that cut the view to a box. What is cut away isn't drawn or picked. Drag the faces' grips. Great for
looking inside, or cutting a point cloud's floors and ceilings away.

## Perspective and cameras

- **Perspective:** toggles between parallel (axonometric) and perspective; set the **lens** (focal length, 10 to 600 mm, 35 by default).
- **Camera:** click where the camera **stands**, then what it **looks at**. A new named 3D view (*Camera 1*…) is made, with its
  mark on the plan. Change Eye, Target and Focal Length in Properties and the mark moves.

## Work plane and drawing in 3D

The 3D view draws on its **work plane**: a **level**, a **face** of the model, or **three points**, at any angle. Walls, beams,
columns, pipes, ducts, conduits, trays and components draw in 3D on the face under the cursor, snapping as a plan does. Sketches of
floors, ceilings, roofs and shafts use the same plane.

## Paint

<img src="images/icons/paint.png" width="32" height="32" alt="Paint icon">

**Modify > Paint (PT):** pick a material in the Options Bar, click a face. **Remove Paint** takes it off. The colour and texture
show in 3D over what the type is made of.

### In pictures

![The 3D view of the sample house](images/view-3d.png)

*The 3D view of the sample house.*

![The section box (BX): grips trim the model](images/view-3d-section-box.png)

*The section box (BX): grips trim the model.*

![Graphic Display Options: edges, silhouettes, shadows](images/dlg-display.png)

*Graphic Display Options: edges, silhouettes, shadows.*

![Shaded, with edges, silhouettes and ambient shadows](images/house-shadows.png)

![Hidden line](images/house-hidden.png)

![Wireframe](images/house-wire.png)

---

## For agents

```text
wall {"points": [[0,0],[0,6000],[8000,6000],[8000,0]], "closed": true, "type": "Exterior - 300mm"}
floor {}
roof {}
visual_style {"style": "hidden_line"}
section_box {"on": true}
perspective {"on": true, "lens": 28}
camera {"eye": [-5000, -4000, 1600], "target": [4000, 3000, 1200], "lens": 35, "name": "Street view"}
graphic_display_options {"edges": true, "silhouette": 2, "ambient_shadows": true}
work_plane {"level": "Level 2", "offset": 0}
```

| Command | Params |
|---|---|
| `render` | `{view: "{3D}", azimuth?, elevation?, width?, height?, path?}` → PNG. |
| `visual_style` | `{view?, style?: shaded\|hidden_line\|wireframe}` |
| `section_box` | `{view?, on?, min?, max?}` (mm; each at least 10 mm past the other). On with none: fitted 300 mm round the model. |
| `perspective` | `{view?, on?, lens?}` |
| `camera` | `{eye?, target?, lens?, view?, name?}` makes a named perspective view; with `view` it re-aims that one. |
| `graphic_display_options` (GD) | `{view?, edges?, silhouette?: 0-10, ambient_shadows?}` |
| `work_plane` | `{view?, level? \| points?: [3 points] \| surface?: {point, normal}, offset?}` |
| `paint` (PT) | `{id\|ids, face?, material}`: `null` removes. |
| `save` | a `.glb` path exports the scene as glTF 2.0 (metres, y up). |

Fly mode is the desktop's alone, with no command: an agent moves the eye with `camera {view, eye, target}`.

Related: [[View Settings]], [[Visibility and Graphics]].
