# Plugin: All-Trans Optimizer

**All-Trans Optimizer** is a geometric conformation utility that straightens alkyl chains, aliphatic linkers, and unbranched polymethylene segments into their extended all-trans (zigzag) planar conformations without requiring force-field energy minimization.

> [!WARNING]
> **Upgrade to v2026.12.24 if you used v2026.10.19 or earlier.** In branched molecules the side chains could be folded onto the main chain, with overlapping atoms. Check such structures.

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

## 1. Geometric chain straightening

When molecules with long alkyl chains (e.g. fatty acids, lipids, surfactant tails, alkylated conjugated polymers) are generated via 2D-to-3D embedding or rough sketching, the carbon chains often adopt random gauche kinks, tangled coils, or folded conformations.

All-Trans Optimizer:
- Identifies contiguous linear aliphatic carbon chains.
- Rotates dihedral torsion angles strictly to $180^\circ$ (anti-periplanar / trans). A branch that would touch the rest of the molecule gets a staggered 60° angle instead, and a remaining close contact is reported (2026.12.24).
- Straightens the chains into canonical planar zigzag geometries instantly.
- Operates purely through analytical coordinate geometry rather than stochastic minimization, completing in milliseconds even on large lipid molecules.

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
