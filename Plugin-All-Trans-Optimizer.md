# Plugin: All-Trans Optimizer

**All-Trans Optimizer** is a geometric conformation utility that straightens alkyl chains, linkers and polymer segments into the extended all-trans (zigzag) conformation without force-field energy minimization.

| | |
| :--- | :--- |
| Repository | Bundled in [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) (`plugins/All-Trans_Optimizer`) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `3D Edit ▸ All-Trans Optimizer` |
| Extra dependencies | None (uses RDKit from the MoleditPy environment) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Chain straightening

2D-to-3D conversion or rough sketching often leaves long chains with gauche kinks or folds. **3D Edit ▸ All-Trans Optimizer** straightens them in one step. It needs a molecule with 3D coordinates.

- It works on rotatable (single, non-ring) backbone bonds in chains of C, N, O, P, S and Si.
- Each dihedral is set to $180^\circ$ (trans). The longest chain is straightened first. A branch that would touch the rest of the molecule gets a staggered 60° angle instead.
- The change is geometric only; no energy minimization is run. It can be undone.
- If close contacts remain, a message reports the shortest one. Optimize the structure before using it.

-----

## 2. When to use

- **Preparing extended lipid tails**: Rapidly prepare fully extended hydrocarbon tails prior to building membrane bilayers, monolayers, or micelles.
- **Polymer oligomers**: Straighten polyolefin or polyethylene glycol spacer chains.
- **Pre-optimization cleaning**: Untangle coiled chains before feeding the geometry to high-level DFT or semi-empirical optimizers.

-----

## 3. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: Complex Molecule Untangler](./Plugin-Complex-Molecule-Untangler) — resolve severe steric clashes
- [Plugin: Conformational Search](./Plugin-Conformational-Search) — sample full conformational landscapes
- [Plugin: Step Optimizer](./Plugin-Step-Optimizer) — step-by-step force-field relaxation

-----

*This page documents **All-Trans Optimizer v2026.12.24**, and was last updated on 2026-12-24. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
