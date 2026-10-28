# Plugin: 3D Molecule on 2D

**3D Molecule on 2D** brings realistic 3D depth perception and interactive 3D rotation into MoleditPy's 2D canvas, allowing users to rotate molecules freely in three dimensions while sketching or preparing complex structures.

| | |
| :--- | :--- |
| Repository | [`moleditpy_3d-molecule-on-2d`](https://github.com/HiroYokoyama/moleditpy_3d-molecule-on-2d) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9, <3.15` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `Settings ▸ 3D Molecule on 2D...` |
| Extra dependencies | None (uses RDKit, PySide6 from the MoleditPy environment) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Integrated 3D depth cues

- **Distance fading**: Atoms and bonds are dynamically shaded based on their $z$-coordinate relative to the viewing plane. Foreground atoms retain their sharp element colors, while background atoms gradually fade, providing an immediate visual cue for 3D orientation directly within the 2D sketcher.
- **Adjustable fade strength**: Configure the depth cue intensity in the settings dialog to match your monitor contrast or publication style preferences.
- **Scene-wide and per-molecule modes**: Apply depth shading uniformly across all molecules on the canvas, or normalize depth independently within each separate chemical entity.

-----

## 2. Interactive 3D rotation on the 2D canvas

- **Direct manipulation**: Rotate molecules around their center of mass directly on the 2D canvas by dragging an atom or bond.
- **Molecule-wise rotation**: Rotating a single molecule in a multi-component sketch leaves the surrounding molecules undisturbed, ideal for positioning reactants, transition-state complexes, or co-crystals.
- **Trackball-style orbiting**: Natural rotation mechanics following horizontal and vertical cursor movements.

-----

## 3. Workflow and compatibility

- **Compatible with Reaction Sketcher**: Works seamlessly alongside Reaction Sketcher arrows, annotations, and brackets.
- **Project persistence**: Rotation states and depth-cue settings are automatically saved in the project file via registered save/load handlers.
- **Exporting**: When exporting the 2D view as PNG, SVG, or vector graphics, depth fade shading is preserved.

-----

## 4. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: Reaction Sketcher](./Plugin-Reaction-Sketcher) — 2D reaction drawing tools
- [Plugin: Camera Position Setter](./Plugin-Camera-Position-Setter) — precise camera angles for the 3D viewer
- [Plugin: Auto Rotator](./Plugin-Auto-Rotator) — continuous 3D viewport spinning

-----

*This page documents **3D Molecule on 2D v4.0.2**, and was last updated on 2026-10-28. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
