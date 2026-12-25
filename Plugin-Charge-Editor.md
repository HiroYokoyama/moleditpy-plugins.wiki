# Plugin: Charge Editor

**Charge Editor** provides a dedicated table and 3D picker to assign per-atom formal charges and radical electron counts, automatically calculating net molecular charge and spin multiplicity for DFT and quantum chemical calculations.

| | |
| :--- | :--- |
| Repository | Bundled in [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) (`plugins/Charge_Editor`) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `3D Edit ▸ Charge Editor...` |
| Extra dependencies | None (uses RDKit, NumPy, PyVista, PySide6 from MoleditPy) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Key Features

- **Per-atom charge and radicals**:
  - Set the formal charge of each atom (from $-4$ to $+4$) and its number of radical electrons (from $0$ to $4$) with the spin boxes in the table. Each change is applied at once and can be undone.
  - A charge that the atom cannot carry with its present bonds and hydrogens is refused. For example, to turn NH4+ into NH3, remove a hydrogen first.
  - An unpaired electron needs a free valence. If there is none, a warning appears.
- **Summary line** below the table:
  - **Total charge** is the sum of the formal charges.
  - **Multiplicity** is the number of unpaired electrons plus one.
- **3D viewport pick**:
  - Click an atom in the 3D view to select its row. Hold `Ctrl` to add or remove atoms from the selection.
  - Selected atoms are marked with a translucent yellow halo.
- **Clear buttons**: **Clear All Charges**, **Clear All Radicals** and **Unselect**.

-----

## 2. Typical Workflow

1. Open `3D Edit ▸ Charge Editor...`.
2. Click an atom (for example an ionized nitrogen or oxygen, or a metal center) in the 3D view.
3. Change its **Formal Charge** or **Radical e⁻** in the highlighted row.
4. Check **Total charge** and **Multiplicity** below the table.

-----

## 3. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: ORCA Input Generator Pro](./Plugin-ORCA-Input-Generator-Pro) — prepares ORCA inputs with specified charge and multiplicity
- [Plugin: Gaussian Input Generator Pro](./Plugin-Gaussian-Input-Generator-Pro) — prepares Gaussian inputs with specified charge and multiplicity
- [Plugin: PySCF Calculator](./Plugin-PySCF-Calculator) — run in-app quantum calculations

-----

*This page documents **Charge Editor v2026.12.24**, and was last updated on 2026-12-24. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
