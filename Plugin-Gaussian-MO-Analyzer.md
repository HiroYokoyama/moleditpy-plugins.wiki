# Plugin: Gaussian MO Analyzer

**Gaussian MO Analyzer** visualizes molecular orbitals (HOMO, LUMO, and arbitrary MO levels) from Gaussian Formatted Checkpoint (`.fchk`, `.fch`, `.fck`) files by generating 3D volumetric isosurfaces directly on the fly in MoleditPy's 3D viewer.

| | |
| :--- | :--- |
| Repository | Bundled in [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) (`plugins/Gaussian_MO_Analyzer`) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9, <3.15` |
| Menu location | Associated with `.fchk` files (via Gaussian FCHK Loader) and `Plugins ▸ Gaussian MO Analyzer...` |
| Extra dependencies | None (uses RDKit, NumPy, PyVista, PyQt6 from the MoleditPy environment) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. On-the-fly orbital isosurface generation

- **Direct volumetric calculation**: Unlike tools requiring external `cubegen` utilities, the plugin evaluates Gaussian contracted basis functions directly across a 3D Cartesian grid in Python, producing 3D isosurfaces on the fly.
- **Strict mathematical fidelity**: Accurately evaluates spherical harmonic and Cartesian S, P, D, F, and spherical G shells. Importantly, the plugin **explicitly rejects** files with unsupported exotic basis sets rather than risk rendering an incorrect orbital shape.

-----

## 2. Orbital energy diagrams and inspection

- **HOMO and LUMO identification**: Automatically identifies the Highest Occupied Molecular Orbital (HOMO) and Lowest Unoccupied Molecular Orbital (LUMO), highlighting the HOMO-LUMO gap in electronvolts ($\mathrm{eV}$) and Hartrees.
- **Interactive MO energy diagram**: Visual ladder plot of orbital energies with occupation indicators (doubly occupied, singly occupied SOMO, virtual/unoccupied).
- **Open-shell support**: Inspect $\alpha$ and $\beta$ spin orbitals independently for unrestricted (UHF / UDFT) calculations.

-----

## 3. 3D visualization and isosurface styling

- **Dual-lobe color rendering**: Standard positive (blue) and negative (red/yellow) wavefunction phase coloring.
- **Isovalue control**: Fine-tune the isosurface threshold value ($\mathrm{e/bohr^3}$) via a continuous slider.
- **Surface transparency and mesh modes**: Adjust surface opacity to see the underlying atomic skeleton inside the orbital lobes.

-----

## 4. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: Gaussian Freq Analyzer](./Plugin-Gaussian-Freq-Analyzer) — vibrational analysis from `.fchk` files
- [Plugin: Gaussian FCHK Loader](./Plugin-Gaussian-FCHK-Loader) — smart dispatcher for `.fchk` files
- [Plugin: Cube File Viewer](./Plugin-Cube-File-Viewer) — load precomputed Gaussian `.cube` files

-----

## Current behavior and data handling

Cube data is validated before rendering and uses the same 256 MiB / 2,000,000-point loading bounds as the Cube viewers. The grid control is capped at 125 points per axis. Calculation caches identify the source contents and grid settings so different FCHK inputs do not reuse another calculation's cubes.

-----

*This page documents **Gaussian MO Analyzer v2026.10.13**, and was last updated on 2026-10-12. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
