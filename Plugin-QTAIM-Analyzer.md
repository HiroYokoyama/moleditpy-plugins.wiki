# Plugin: QTAIM Analyzer

**QTAIM Analyzer** analyzes the topology of the electron density (QTAIM, atoms in molecules) from a wavefunction file (`.wfn` or `.wfx`) written by ORCA or Gaussian. It finds the bond, ring and cage critical points, lists their properties, and draws them with the bond paths in the 3D view of the main window. It also draws 2D maps of ρ and ∇²ρ and integrates atomic charges and shared electrons over the atomic basins. No external program is needed.

| | |
| :--- | :--- |
| Repository | [`moleditpy_qtaim_analyzer`](https://github.com/HiroYokoyama/moleditpy_qtaim_analyzer) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `Extensions ▸ QTAIM Analyzer...` |
| Extra dependencies | None beyond MoleditPy (NumPy, Matplotlib, PySide6, PyVista, RDKit) |

![QTAIM Analyzer](https://raw.githubusercontent.com/HiroYokoyama/moleditpy_qtaim_analyzer/main/img/qtaim_analyzer.png)

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Usage

1. Write a wavefunction file. ORCA: run `orca_2aim name` after the calculation. Gaussian: put `Output=WFN` in the route and the file name at the end of the input. With an effective core potential, use `Output=WFX` (see §6).
2. Choose `Extensions ▸ QTAIM Analyzer...` and open the file with **Open WFN/WFX File...** or drop it on this window. Its molecule replaces the open document; MoleditPy asks first if there are unsaved changes. The file does not become the current file of MoleditPy.
3. Check what you want and press **Calculate**. **Critical points and bond paths** is on at first; **Atomic charges and shared electrons** takes longer and is off. Either can be added later, and what is calculated already is grayed out.
4. Select a row of the table to mark that critical point in 3D; **Unselect** removes the mark. **Export CSV...** saves the table that is shown.

A longer calculation shows its progress and can be cancelled. The critical points of small molecules take less than a second, those of 60 atoms about 12 s.

-----

## 2. Critical points

| Column | Meaning (atomic units, path length in Å) |
| :--- | :--- |
| CP, Atoms | Name of the critical point; the atoms that its bond path joins |
| rho, Laplacian | Electron density ρ and its Laplacian ∇²ρ |
| Ellipticity | λ₁/λ₂ − 1, for bond critical points |
| G, V, H | Kinetic, potential and total energy density |
| \|V\|/G | Ratio of potential and kinetic energy density |
| Path / A | Length of the bond path |

The line under the table says whether the numbers of critical points satisfy the Poincaré–Hopf relation *n* − *b* + *r* − *c* = 1. If they do not, some points are missing.

-----

## 3. Atomic charges and shared electrons

The molecule is divided into atomic basins, bounded by the surfaces that no gradient path of ρ crosses, and the density is integrated over each. Water takes a few seconds and benzene about 12 s.

| Column | Meaning |
| :--- | :--- |
| Electrons, Charge | Electrons in the basin; nuclear charge minus electrons |
| Localization | Electrons that stay in the basin (localization index) |
| Integral of Laplacian | Zero for an exact basin; shows the error of its surface |
| Delocalization | Electrons shared by two atoms (delocalization index), from 0.01 on |

Charges are accurate to about 0.002. The line under the table compares the sum of the electrons with the molecule.

-----

## 4. 2D maps

**2D Map...** draws ρ or ∇²ρ on a plane through three atoms. **From Selected Point** chooses the atoms around the critical point selected in the table, and **Offset** moves the plane along its normal. By default, in a map of ∇²ρ, red with solid lines is positive, and blue with dashed lines is negative, where the density is concentrated.

Critical points and bond paths near the plane are marked once they are calculated. **Show in 3D view** puts the map on its plane in the main window. **Export CSV...** saves the values, **Save Image...** a PNG, SVG or PDF.

-----

## 5. Display and projects

**Model** shows the molecule as the AIM model (small atoms, thin sticks), as usual, translucent or not at all. **Drawing Settings...** sets the colors, sizes, opacity and labels of the 3D view, the colors, line widths and sizes of the 2D map, and the ρ below which a bond path is dashed. **Atom labels** there names the atoms in 3D as in the tables and the 2D map (C1, H2, ...). **Save As...** keeps the values of that window as a preset. The settings are saved when the window closes.

If you move atoms in the main window, the drawing is hidden, because the results belong to the geometry of the file. Undo brings it back.

A project saved while the window is open keeps the results and the full path of the wavefunction file. Opening the project shows the results again without calculating and without the file. Maps are not saved.

Exported CSV files start with comment lines (`#`) with the version of the plugin and the name of the wavefunction file, and the version that calculated the results if it was another one. pandas skips them with `comment="#"`. Images hold the version in their metadata.

-----

## 6. Limits

- Basis functions up to g. Files with higher functions are refused.
- With an effective core potential, only `.wfx` files of Gaussian contain the density of the replaced core electrons. ORCA writes it to neither format. Without it, the values near that atom are unreliable, and the window says so. If the density then has no maximum at the atom, as for iodine with LANL2DZ, the atoms cannot be integrated.
- Delocalization indices of DFT use the formula for a single determinant. With correlated methods they are approximations.
- Very diffuse densities, such as anions, lose a small part of their electrons beyond 9 bohr from the nuclei. The sum of the electrons shows it.

The calculation, its verification and the literature are described in [AIM_CALCULATION.md](https://github.com/HiroYokoyama/moleditpy_qtaim_analyzer/blob/main/docs/AIM_CALCULATION.md). The results were carefully verified, but please check them yourself before you rely on them.

-----

## 7. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: Multiwfn Console](./Plugin-Multiwfn-Console) — runs the analyses of an installed Multiwfn
- [Plugin: ORCA Result Analyzer](./Plugin-ORCA-Result-Analyzer) — the other results of an ORCA calculation
- [Plugin: Gaussian Result Analyzer](./Plugin-Gaussian-Result-Analyzer) — the other results of a Gaussian calculation

-----

*This page documents **QTAIM Analyzer v0.6.0**, and was last updated on 2026-12-26. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
