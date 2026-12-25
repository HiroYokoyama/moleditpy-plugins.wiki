# Plugin: Structural Updater

**Structural Updater** applies changes made to the 2D drawing to the existing 3D structure, without re-embedding the whole molecule.

| | |
| :--- | :--- |
| Repository | Bundled in [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) (`plugins/Structural_Updater`) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `Settings ▸ Structural Updater...` (also integrates with the main "Convert 2D to 3D" button) |
| Extra dependencies | None (uses RDKit, NumPy, PySide6 from MoleditPy) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Applying changes

1. Convert a drawing to 3D. The button changes to **Apply 2D Changes to 3D**.
2. Edit the 2D drawing.
3. Press **Apply 2D Changes to 3D**.

- Unchanged atoms keep their positions, so adjusted dihedral angles and placements are kept. Only new or changed parts are built and relaxed with MMFF (or UFF).
- If every atom already has a position (for example, after drawing a metal-ligand bond between atoms at bonding distance), the coordinates stay as they are and no force field runs.
- A full conversion is done instead when too few atoms match, the optimization fails, or the old positions do not fit the new bonds or stereochemistry. The status bar says so.
- 3D constraints on deleted atoms are removed.
- To force a full conversion, pick a mode from the convert button's right-click menu.

-----

## 2. Settings

`Settings ▸ Structural Updater...` has one option, **Enable Plugin**. When it is off, the button converts the whole molecule as usual.

-----

## 3. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: Step Optimizer](./Plugin-Step-Optimizer) — interactive step-by-step force-field minimization
- [Plugin: Bond Editor](./Plugin-Bond-Editor) — direct 3D bond manipulation
- [Plugin: Group Template](./Plugin-Group-Template) — attach functional groups directly to 3D models

-----

*This page documents **Structural Updater v2026.12.24.1**, and was last updated on 2026-12-24. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
