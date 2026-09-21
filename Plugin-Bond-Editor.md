# Plugin: Bond Editor

**Bond Editor** provides a table-based interface to create, modify, or delete chemical bonds, change bond orders, and adjust bond lengths interactively with 3D viewport pick tools.

| | |
| :--- | :--- |
| Repository | Bundled in [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) (`plugins/Bond_Editor`) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9, <3.15` |
| Menu location | `3D Edit ▸ Bond Editor...` |
| Extra dependencies | None (uses RDKit, NumPy, PyVista, PyQt6 from MoleditPy) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Key Features

- **Bond table**:
  - Displays all bonds in the molecule with Atom 1, Atom 2, Bond Type (Single, Double, Triple, Aromatic), and current Bond Length ($\text{\AA}$).
  - Changing the bond type in the dropdown instantly updates the RDKit molecular topology.
  - Editing the bond length numerically moves one end of the bond (or connected fragment) along the interatomic vector.
- **Interactive 3D viewport picking**:
  - **Pick Bond Mode**: Click directly on any bond cylinder in the 3D viewport to select and highlight the corresponding row in the table.
  - **Create Bond Mode**: Sequentially click two atoms in the 3D viewport to instantly create a new bond between them.
- **Bond deletion & management**:
  - Delete selected bonds from the table or press `Delete` to break connectivity without deleting the constituent atoms.
  - Visual halo highlights the selected bond in the 3D view.

-----

## 2. Typical Workflow

1. Open `3D Edit ▸ Bond Editor...`.
2. To modify an existing bond, click the bond in the 3D view (or select it in the table).
3. Change its order using the **Type** dropdown (Single, Double, Triple, Aromatic) or type a target length in $\text{\AA}$.
4. To create a new bond, switch to **Create Bond** mode and click the two atoms you want to connect.

-----

## 3. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: XYZ Editor](./Plugin-XYZ-Editor) — atomic coordinate table editor
- [Plugin: Charge Editor](./Plugin-Charge-Editor) — formal charge and radical electron editor
- [Plugin: Structural Updater](./Plugin-Structural-Updater) — propagate 2D bond updates into 3D

-----

*This page documents **Bond Editor v2026.09.21**, and was last updated on 2026-09-21. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
