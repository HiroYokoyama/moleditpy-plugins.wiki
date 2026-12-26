# Plugin: Molden Analyzer

**Molden Analyzer** reads Molden files (`.molden`, `.molden.input`, `.mold`, `.molf`) and shows them beside the MoleditPy window: molecular orbitals as isosurfaces, vibrational modes as arrows and animation, and optimization geometries step by step. Molden files are written by many programs — ORCA (`orca_2mkl name -molden`), Psi4, PySCF, Molpro, xtb, Turbomole and others — so this is one viewer for all of them. It started as a copy of the [ORCA Result Analyzer](./Plugin-ORCA-Result-Analyzer) and shares its orbital engine and analysis windows.

| | |
| :--- | :--- |
| Repository | [`moleditpy_molden_analyzer`](https://github.com/HiroYokoyama/moleditpy_molden_analyzer) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `.molden` / `.molden.input` / `.mold` / `.molf` file opener (drag-and-drop or `File ▸ Import`) + `Extensions ▸ Molden Analyzer` |
| Extra dependencies | none (RDKit, matplotlib and Pillow from the MoleditPy environment) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

![Molden Analyzer](https://raw.githubusercontent.com/HiroYokoyama/moleditpy_molden_analyzer/main/img/mo.png)

-----

## 1. What it reads

| Section | Used for |
| :--- | :--- |
| `[Atoms]` (Angs or AU) | Structure in the 3D view |
| `[Pseudo]` | Effective nuclear charges with a core potential, for the ESP |
| `[GTO]`, `[5D]`, `[5D7F]`, `[5D10F]`, `[7F]`, `[9G]`, `[11H]`, `[13I]` | Basis set, spherical (`s`–`i`) or Cartesian (`s`–`g`) |
| `[MO]` | Orbital list, energy diagram, cube generation and isosurfaces; density and ESP |
| `[FREQ]`, `[FR-COORD]`, `[FR-NORM-COORD]`, `[INT]` | Normal modes and IR spectrum |
| `[GEOCONV]`, `[GEOMETRIES]` (XYZ) | Optimization steps and energy profile |

Orbitals are computed from the basis set and coefficients in the file. The conventions of different writers, such as `orca_2mkl`, Turbomole, CFOUR and Psi4, are handled automatically.

A Molden file records neither the charge nor the multiplicity, and the plugin does not guess them: both are shown as unknown, and no bond orders are assigned for an invented charge.

-----

## 2. Windows

- **MO Analysis**: orbital list and energy diagram; isosurfaces drawn in the MoleditPy 3D view. MO presets also save the grid resolution and boundary margin.
- **Density / ESP**: the electron density, the spin density, or the electrostatic potential colored on a density isosurface (see below).
- **Frequencies**: normal modes with IR intensities, displacement arrows and animation.
- **Geometry Steps**: the energy profile across an optimization, with each step's structure.

![Frequencies](https://raw.githubusercontent.com/HiroYokoyama/moleditpy_molden_analyzer/main/img/freq.png)

### Density / ESP

![Density / ESP](https://raw.githubusercontent.com/HiroYokoyama/moleditpy_molden_analyzer/main/img/density.png)

- The density is the sum of the orbitals in the file, weighted by their occupations. A file without all occupied orbitals, or without occupations, is refused.
- The spin density needs separate alpha and beta orbitals.
- The ESP needs the effective nuclear charges. With a core potential they are read from `[Pseudo]` (`orca_2mkl`) or from `[Atoms]` (PySCF). When the core electrons are missing and the file does not say how many, the ESP is refused; the density can still be drawn.
- The molecular charge shown with the ESP follows from the nuclear charges and the occupations. Check that it is the one you calculated.

-----

## 3. Command line

```bash
moleditpy -r molden_analyzer parse file.molden          # summary
moleditpy -r molden_analyzer parse file.molden --json   # the parsed data
moleditpy -r molden_analyzer xyz file.molden --all      # every geometry step
```

-----

## 4. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [ORCA Result Analyzer](./Plugin-ORCA-Result-Analyzer), [Gaussian Result Analyzer](./Plugin-Gaussian-Result-Analyzer), [GAMESS Result Analyzer](./Plugin-GAMESS-Result-Analyzer)

-----

*This page documents **Molden Analyzer v1.3.0**, and was last updated on 2026-12-26. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
