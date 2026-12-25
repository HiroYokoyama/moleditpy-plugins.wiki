# Plugin: Complex Molecule Untangler

**Complex Molecule Untangler** uses a Monte Carlo search over bond rotations to relieve steric clashes in crowded or poorly built 3D structures.

| | |
| :--- | :--- |
| Repository | Bundled in [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) (`plugins/Complex_Molecule_Untangler`) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `Plugin ▸ Complex Molecule Untangler` |
| Extra dependencies | None (uses RDKit from the MoleditPy environment) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. What it does

Rough sketches and 2D-to-3D conversion can leave parts of a flexible molecule pushed into each other. The Untangler looks for better rotations about its single bonds, giving a better starting geometry for force-field or DFT optimization.

-----

## 2. How to use it

1. Load a molecule with 3D coordinates.
2. Choose **Plugin ▸ Complex Molecule Untangler**.
3. Set **Force Field** (MMFF94 or UFF; starts from MoleditPy's global setting) and **Max Iterations** (100–10000, default 500).
4. Press **Untangle Molecule**.

Each iteration turns one random bond to a random angle and keeps the change only if the force-field energy goes down. A short optimization follows. The result can be undone and reports the final energy as "Final Score". It is discarded if you change the molecule during the run.

If MMFF94 has no parameters for the molecule, choose UFF.

-----

## 3. Limits

Only rotatable bonds are turned. Ring bonds, and amide, ester and amidine bonds, stay as they are. Separate molecules that overlap are not moved apart, and knotted or interlocked rings cannot be undone this way. The search is random, so results differ between runs.

-----

## 4. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: All-Trans Optimizer](./Plugin-All-Trans-Optimizer) — straighten aliphatic chains
- [Plugin: Step Optimizer](./Plugin-Step-Optimizer) — step-by-step interactive force-field relaxation
- [Plugin: Conformational Search](./Plugin-Conformational-Search) — systematic conformer generation

-----

*This page documents **Complex Molecule Untangler v2026.12.24**, and was last updated on 2026-12-24. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
