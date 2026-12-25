# Plugin: Molden Analyzer

> [!WARNING]
> **Upgrade to v1.0.0 if you used v0.x.** Earlier versions had silent bugs ("Wrong results") that looked plausible on screen and could not be caught by eye — including wrong `f`/`g` spherical signs for `orca_2mkl` files, Cartesian convention mismatches for Turbomole/CFOUR/Psi4 files, wrong HOMO/LUMO detection on symmetry-ordered `[MO]` blocks, and ECP nuclear-charge element misidentification. Please upgrade to **v1.0.0** and regenerate any MO cubes or figures made with older versions. Full automated regression tests are now in place.
>
> **Upgrade to v1.2.1 if you used v1.2.0 or earlier** for any of these, which showed wrong results without an error: orbital cubes after a calculation was rerun under the same file name (the old orbital was shown); files with spherical functions but no `[5D]` / `[7F]` / `[9G]` flag, such as those written by cclib (scrambled orbitals); and files with unreadable `[FREQ]`, `[INT]` or `[GEOMETRIES]` entries (later values were shifted by one). Reopen such files in v1.2.1 and redo the affected pictures and exports.
>
> **Upgrade to v1.2.2 if you used v1.2.1 or earlier** for any of these, which showed wrong results without an error: files from other programs with the word "orca" in the title (signs of f to i functions turned); orbital cubes when the new file has an older date or two files share a name (another file's orbital was shown); a scale factor other than 1 in `[GTO]`; and `[INT]` lists shorter than `[FREQ]` (intensities given to the wrong modes). Reopen such files in v1.2.2 and redo the affected pictures and exports.

**Molden Analyzer** reads Molden files (`.molden`, `.molden.input`, `.mold`) and shows them beside the MoleditPy window: molecular orbitals as isosurfaces, vibrational modes as arrows and animation, and optimization geometries step by step. Molden files are written by many programs — ORCA (`orca_2mkl name -molden`), Psi4, PySCF, Molpro, xtb, Turbomole and others — so this is one viewer for all of them. It started as a copy of the [ORCA Result Analyzer](./Plugin-ORCA-Result-Analyzer) and shares its orbital engine and analysis windows.

| | |
| :--- | :--- |
| Repository | [`moleditpy_molden_analyzer`](https://github.com/HiroYokoyama/moleditpy_molden_analyzer) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `.molden` / `.molden.input` / `.mold` file opener (drag-and-drop or `File ▸ Open`) + `Extensions ▸ Molden Analyzer` |
| Extra dependencies | none (RDKit, matplotlib and Pillow from the MoleditPy environment) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

![Molden Analyzer](https://raw.githubusercontent.com/HiroYokoyama/moleditpy_molden_analyzer/main/img/mo.png)

-----

## 1. What it reads

| Section | Used for |
| :--- | :--- |
| `[Atoms]` (Angs or AU) | Structure in the 3D view |
| `[GTO]`, `[5D]`, `[5D7F]`, `[5D10F]`, `[7F]`, `[9G]`, `[11H]`, `[13I]` | Basis set, spherical (`s`–`i`) or Cartesian (`s`–`g`) |
| `[MO]` | Orbital list, energy diagram, cube generation and isosurfaces |
| `[FREQ]`, `[FR-COORD]`, `[FR-NORM-COORD]`, `[INT]` | Normal modes and IR spectrum |
| `[GEOCONV]`, `[GEOMETRIES]` (XYZ) | Optimization steps and energy profile |

Orbitals are evaluated from the basis set and coefficients in the file and were checked against cube files ORCA wrote for the same orbitals (restricted and unrestricted, up to `i` functions); they agree to the precision the cube is printed at. Writer conventions are handled automatically (1.0.0): contraction coefficients given for normalized primitives or with the primitive norm folded in (as `orca_2mkl` writes them), the inverted signs `orca_2mkl` uses for `l=3..6` (`f`–`i`), and Cartesian normalization/ordering conventions for Turbomole, CFOUR, and Psi4. Symmetry-ordered `[MO]` blocks sort by energy for HOMO/LUMO detection, `[FR-COORD]` is preferred over `[Atoms]` for normal modes, and ECP nuclear charges no longer misidentify elements.

A Molden file records neither the charge nor the multiplicity, and the plugin does not guess them: both are shown as unknown, and no bond orders are assigned for an invented charge.

-----

## 2. Windows

- **MO Analysis**: orbital list and energy diagram; isosurfaces drawn in the MoleditPy 3D view. From 1.2.0, multi-orbital cube generation uses shared-basis parallel evaluation and optimized cube writing (~3–3.5× faster with byte-identical output), and MO presets also save and restore Grid Resolution and Calc Boundary Margin.
- **Frequencies**: normal modes with IR intensities, displacement arrows and animation.
- **Geometry steps**: the energy profile across an optimization, with each step's structure.

![Frequencies](https://raw.githubusercontent.com/HiroYokoyama/moleditpy_molden_analyzer/main/img/freq.png)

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

*This page documents **Molden Analyzer v1.2.3**, and was last updated on 2026-12-25. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
