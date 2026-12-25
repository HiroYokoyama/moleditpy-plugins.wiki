# Plugin: 3D Molecule on 2D

**3D Molecule on 2D** shows depth on MoleditPy's 2D canvas and lets you rotate molecules there in three dimensions.

| | |
| :--- | :--- |
| Repository | [`moleditpy_3d-molecule-on-2d`](https://github.com/HiroYokoyama/moleditpy_3d-molecule-on-2d) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `Settings ▸ 3D Molecule on 2D...` |
| Extra dependencies | None (uses RDKit, PySide6 from the MoleditPy environment) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Toolbar

The plugin adds three buttons to the plugin toolbar:

- **Clean Up 3D**: arranges the 2D drawing to match the 3D structure. If there is no usable 3D structure, it generates one first.
- **Rotate 3D**: while it is on, drag an atom or bond to rotate that molecule around its center. Other molecules stay where they are.
- **3D on 2D Settings...**: opens the settings.

-----

## 2. Depth display

Atoms and bonds fade toward white the farther back they are. The depth is judged within each molecule. The fade is also visible in exported 2D images.

-----

## 3. Settings

Open them with `Settings ▸ 3D Molecule on 2D...`.

| Setting | Default | Notes |
| :--- | :--- | :--- |
| Enable Plugin | on | |
| Show 3D Depth Cues (Whiting) | on | The fade described above |
| Strength | 80% | Strength of the fade |
| Embed without Hydrogens (Cleaner) | on | Builds the 3D structure from the heavy atoms |
| Force Direct Conversion | off | Uses the 2D coordinates directly; needs the option above |
| 3D-to-2D Scale | 50 | Size of the drawing made from 3D coordinates (10 to 200) |

-----

## 4. Saving and exporting

- The depth of each atom and the settings are saved in the project file, and Undo/Redo keeps the depth.
- MOL export from the drawing includes the Z coordinates.
- It can be used together with [Reaction Sketcher](./Plugin-Reaction-Sketcher).

-----

## 5. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: Reaction Sketcher](./Plugin-Reaction-Sketcher) — 2D reaction drawing tools
- [Plugin: Camera Position Setter](./Plugin-Camera-Position-Setter) — precise camera angles for the 3D viewer
- [Plugin: Auto Rotator](./Plugin-Auto-Rotator) — continuous 3D viewport spinning

-----

*This page documents **3D Molecule on 2D v4.0.2**, and was last updated on 2026-10-28. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
