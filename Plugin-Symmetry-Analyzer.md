# Plugin: Symmetry Analyzer

**Symmetry Analyzer** detects molecular point-group symmetry using `pymatgen` and symmetrizes slightly distorted 3D molecular structures to their exact mathematical point group geometry.

| | |
| :--- | :--- |
| Repository | Bundled in [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) (`plugins/Symmetry_Analyzer`) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9, <3.15` |
| Menu location | `3D Edit ▸ Symmetrize...` |
| Extra dependencies | `pymatgen` (for PointGroupAnalyzer routines) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Point group perception

- **Schoenflies symbol identification**: Analyzes atomic coordinates and inertia tensors to detect point groups ($C_1, C_s, C_i, C_n, C_{nv}, C_{nh}, D_n, D_{nd}, D_{nh}, T_d, O_h, I_h$, etc.).
- **Symmetry tolerance slider**: Interactive tolerance threshold parameter ($\mathrm{\AA}$) to detect approximate symmetry in structures optimized without strict symmetry constraints.
- **Symmetry operations breakdown**: Lists identified symmetry elements (rotation axes $C_n$, mirror planes $\sigma$, inversion center $i$, improper axes $S_n$).

-----

## 2. Structure symmetrization

- **Coordinate projection**: Projects atomic coordinates onto the exact symmetry subspaces of the detected point group, averaging equivalent bond lengths and angles.
- **Pre-DFT preparation**: Essential for quantum chemistry programs (Gaussian, ORCA, GAMESS, PySCF) that exploit Abelian and non-Abelian symmetry to accelerate SCF iterations and assign irreducible representations to molecular orbitals.
- **Interactive apply**: Preview symmetrized coordinate diffs before committing the changes to MoleditPy's main 3D canvas.

-----

## 3. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: Molecule Comparator](./Plugin-Molecule-Comparator) — structural alignment and RMSD calculation
- [Plugin: Camera Position Setter](./Plugin-Camera-Position-Setter) — align viewing angles to principal axes

-----

## Current behavior and data handling

Analysis requires real elements and finite coordinates. Symmetrized coordinates must match the submitted atom count and remain finite before application. Scan cancellation retains workers through native completion, and symmetry rotation orders account for repeated powers of each rotation.

-----

*This page documents **Symmetry Analyzer v2026.10.13**, and was last updated on 2026-10-12. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
