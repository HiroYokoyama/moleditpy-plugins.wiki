# Plugin: Structural Updater

**Structural Updater** automatically detects when you modify the 2D molecular drawing and intelligently applies those changes to the existing 3D conformation without performing a full, destructive re-embedding.

> [!WARNING]
> **Upgrade to v2026.12.24 if you used v2026.12.23 or earlier.** When stereochemistry and something else were changed in one **Apply 2D Changes to 3D**, the 3D structure could be the wrong isomer, and a new bond between existing atoms was not closed. Constraints kept their old atom numbers after atoms were deleted. Check such structures and optimizations.
>
> **Upgrade to v2026.12.23 if you used v2026.10.27 or earlier.** In earlier versions, after an atom was deleted, the second **Apply 2D Changes to 3D** put atoms at their neighbours' positions. Convert such structures to 3D again.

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

## 1. Key Features

- **Preservation of carefully adjusted 3D geometries**:
  - In vanilla workflows, modifying a substituent on a 2D sketch and converting to 3D completely re-embeds and re-orients the entire molecule, wiping out customized dihedral angles or dockings.
  - Structural Updater tracks atom identity mappings (`_original_atom_id`) between 2D and 3D.
  - When the 2D sketch is modified, it fixes the coordinates of all unchanged atoms in space and embeds only newly added atoms or modified substituents. If all atoms already have their 3D position, also with a new metal-ligand bond at bond distance, the coordinates stay as they are and no force field runs (2026.12.24.1).
- **Constrained force-field relaxation**:
  - Runs constrained UFF/MMFF minimization holding the original scaffold fixed while relaxing newly attached groups into optimal bond lengths and angles.
- **Dynamic button state**:
  - The main conversion button dynamically transforms into **"Apply 2D Changes to 3D"** when an existing 3D structure is loaded and matched, giving visual clarity of what action will occur.
- **Graceful fallback**:
  - If a structural change is too drastic or causes severe topological strain, it automatically falls back to full 3D conversion to ensure structural validity.

-----

## 2. Configuration & Settings

Access the plugin configuration via `Settings ▸ Structural Updater...`:
- **Enable Plugin**: Toggle the partial structural updater on or off. When disabled, MoleditPy reverts to default full 3D embedding on every conversion.

-----

## 3. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: Step Optimizer](./Plugin-Step-Optimizer) — interactive step-by-step force-field minimization
- [Plugin: Bond Editor](./Plugin-Bond-Editor) — direct 3D bond manipulation
- [Plugin: Group Template](./Plugin-Group-Template) — attach functional groups directly to 3D models

-----

*This page documents **Structural Updater v2026.12.24.1**, and was last updated on 2026-12-24. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
