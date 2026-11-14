# Line Weights and Object Styles

How thick lines print. BIMCraft uses **pens**: numbers 0 to 16, where **0 is a hairline** (the thinnest line any screen or printer
draws, at any scale) and 1 to 16 are widths on paper from 0.10 to 4 mm.

**On this page:** [Line Weights](#line-weights) · [Object Styles](#object-styles) · [Technical Standards](#technical-standards) · [For agents](#for-agents)

---

## Line Weights

<img src="images/icons/line-weights.png" width="32" height="32" alt="Line Weights icon">

**Manage > Line Weights** sets what each pen draws, in mm on paper:

- **Model:** pens 1 to 16 at each **scale** (1 : 20, 1 : 100…). A view draws its walls, patterns and the rest of the model in
  the column of the scale nearest its own.
- **Annotation:** the 16 pens dimensions, tags, text, grids, levels and marks draw in, at any scale.

**Thin Lines (TL)** shows every line as a hairline, to see small detail. Each width is 0.01 to 20 mm. **Reset** goes back.

## Object Styles

<img src="images/icons/object-styles.png" width="32" height="32" alt="Object Styles icon">

**Manage > Object Styles:** for each **model category**, the pen of its lines where it is **seen** (**Projection**) and where a view
**cuts** it (**Cut**). A project starts with cut pen 10 and seen pen 4 (a door's and window's cut is 6). A view's
Visibility/Graphics overrides them. A compound wall's layer lines and a door's jambs keep their own pens.

## Technical Standards

<img src="images/icons/settings.png" width="32" height="32" alt="Technical Standards icon">

**Manage > Technical Standards** sets the project's standard: **NBR, ISO, ANSI, EU or JIS**. It adapts line weights, **sheet
layouts**, object styles and dimensioning conventions. NBR includes NBR 16861 (pen widths stepping by root 2), NBR 16752, NBR
17006, NBR 17067, NBR 17068 and NBR 6492. **The numbers each standard sets came from contributions and have not been checked
against the standards named**: verify them before issuing drawings.

### In pictures

![Manage > Line Weights](images/dlg-line-weights.png)

*Manage > Line Weights.*

![Manage > Object Styles](images/dlg-object-styles.png)

*Manage > Object Styles.*

![Manage > Technical Standards](images/dlg-technical-standards.png)

*Manage > Technical Standards.*

---

## For agents

```text
line_weights {"annotation": [0.05,0.1,0.13,0.18,0.25,0.35,0.5,0.7,1,1.4,2,2.5,3,3.5,4,5]}
object_styles {"categories": {"wall": {"cut": 12, "projection": 5}}}
standard {"set": "iso"}
```

- `line_weights {model?: [{scale, widths}], annotation?: [16 widths], reset?}`: pen 0 is always a hairline.
- `object_styles {categories?: {category: {projection?, cut?}}, reset?}`: a category given keeps the pen it isn't given.
- `standard {set?: nbr|iso|ansi|eu|jis, adapt_all?, adapt_line_weights?, adapt_object_styles?, adapt_units?}`; without `set`,
  reports the current and available standards.

Related: [[Detail Lines and Line Styles]], [[Visibility and Graphics]].
