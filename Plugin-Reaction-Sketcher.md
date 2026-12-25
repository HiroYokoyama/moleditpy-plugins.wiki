# Plugin: Reaction Sketcher

**Reaction Sketcher** integrates chemical reaction drawing tools directly into MoleditPy's 2D canvas, enabling the creation of publication-quality reaction schemes with arrows, mechanism annotations, brackets, conditions, and chemical formulas.

| | |
| :--- | :--- |
| Repository | [`moleditpy_reaction_sketcher_plugin`](https://github.com/HiroYokoyama/moleditpy_reaction_sketcher_plugin) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `Extensions ▸ Reaction Sketcher...` (turns Reaction Mode on and off) |
| Extra dependencies | None (uses RDKit, PySide6 from the MoleditPy environment) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Reaction Mode

`Extensions ▸ Reaction Sketcher...` shows a tool bar on the left of the 2D canvas and a property bar at the top. Reaction items live on the same canvas as molecules. A project that contains reaction items opens in Reaction Mode.

-----

## 2. Arrows

- **Reaction arrows**: forward, dashed, "No Rxn", equilibrium, resonance and retrosynthetic.
- **Curved arrows**: double-headed for electron pairs, and fish-hook for single electrons. Drag the control points to shape them.
- Straight arrows and lines snap to 15° steps. Hold **Alt** to draw at any angle.

-----

## 3. Text and formulas

- Place text with **Text**, or **Plus** and **Minus** signs. Double-click a text to edit it.
- **Chem** formats a selected text as a formula, for example `H2SO4` becomes H₂SO₄. You can also write `_{...}` for subscripts and `^{...}` for superscripts.
- **Sub** / **Sup** set subscript and superscript (**Ctrl+=** / **Ctrl+Shift+=** while editing).
- Font, size, **B** / **I** / **U**, color and line width are on the property bar. **More...** opens the advanced settings.

-----

## 4. Brackets, shapes and lines

Right-click a tool button, or click a selected one again, to open its options.

- **Bracket**: square, round or curly brackets, as pairs or single sides.
- **Circle**: solid or dashed rectangles and ellipses. The same menu also switches to straight, dashed, curved and freehand lines.

-----

## 5. Editing

- **Right-click** an item to delete it. **Shift+Right-Click** opens its menu.
- **Ctrl+drag** copies the selection. **Shift+drag** moves it horizontally or vertically only. **Ctrl+A** selects all.
- **Ctrl+G** groups the selection and **Ctrl+U** ungroups it. **Ctrl+G** works only in Reaction Mode. While you edit text, **Ctrl+U** underlines instead.
- **Ctrl+Shift+→** adds a reaction arrow to the right of the selected structures and copies them beyond it.
- Align buttons line up items by top, bottom, left, right or center. Distribute buttons space them evenly.
- Flip buttons mirror the selection horizontally or vertically about its center. Single-sided brackets swap sides (`[` becomes `]`) and text stays readable.
- All drawing actions support Undo/Redo.

-----

## 6. Show C

**Show C** labels skeletal carbons with their implicit hydrogens. With carbons selected, it changes only those carbons. With nothing selected, it covers every carbon. The choice is saved in the project file.

-----

## 7. Export

- **Export PNG**, **Export SVG** and **Copy SVG** are on the property bar.
- **Copy 2D Image** is **Ctrl+Alt+C** (Ctrl+Shift+C is MoleditPy's Clear All). The shortcut is removed when you leave Reaction Mode.
- While Reaction Mode is active, `File ▸ Export ▸ 2D Formats` (PNG and SVG) includes the reaction items.

-----

## 8. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: Group Template](./Plugin-Group-Template) — substituent palette for the 2D editor
- [Plugin: 3D Molecule on 2D](./Plugin-3D-Molecule-on-2D) — overlay 3D models onto 2D canvas

-----

*This page documents **Reaction Sketcher v4.1.1**, and was last updated on 2026-12-26. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
