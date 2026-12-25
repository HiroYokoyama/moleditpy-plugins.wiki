# Plugin: Quantum ESPRESSO Result Analyzer

**Quantum ESPRESSO Result Analyzer** reads Quantum ESPRESSO `pw.x` output (`.out`, `.log`, `.pwo`) and presents it in modeless analysis windows beside MoleditPy's 3D view: structure and unit cell, supercell display, SCF trace, band structure and band gap, DOS, forces, optimization/MD trajectories, and post-processing outputs (`projwfc.x`, `dos.x`, `bands.x`, `matdyn.x`, `ph.x`/`dynmat.x`, `epsilon.x`). The parsers and displays are checked against real Quantum ESPRESSO 7.0 and 7.4.1 outputs.

| | |
| :--- | :--- |
| Repository | [`moleditpy_quantum_espresso_result_analyzer`](https://github.com/HiroYokoyama/moleditpy_quantum_espresso_result_analyzer) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `.out` / `.log` / `.pwo` opener + `Extensions ▸ Quantum ESPRESSO Result Analyzer` |
| Extra dependencies | RDKit, PySide6-Essentials, matplotlib, Pillow |

See [Official Plugins](./Official-Plugins) for the full catalogue.

![MoleditPy with the analyzer open on a silicon vc-relax run, shown as a 3 x 3 x 3 supercell](https://raw.githubusercontent.com/HiroYokoyama/moleditpy_quantum_espresso_result_analyzer/main/img/main.png)

-----

## 1. Analyses

- **Structure, unit cell and supercell**: loads the final structure and unit cell box into MoleditPy's 3D view, stores `moleditpy_cell` on the molecule (**File ▸ Attach Unit Cell**), and repeats up to `10 × 10 × 10` as a supercell (`1x1x1` / `2x2x2` / `3x3x3` shortcuts; the box stays the original cell, and **Box: cell / Box: whole** switches to one box around the whole supercell).
- **Properties**: calculation type, QE version, termination status, MPI processes / OpenMP threads, energies, BFGS steps, k-points, Fermi energy / highest occupied level, timing, and the space group (with the optional spglib).
- **SCF trace**: total energy, estimated accuracy, and magnetization per SCF iteration across every SCF in the run.
- **Bands, band gap and DOS**: eigenvalues along the k-path (with automatic high-symmetry labels from the sibling `.in` `K_POINTS` `!` comments or cubic `ibrav` defaults), direct/indirect band gap with VBM/CBM markers (spin-polarized runs also get the spin-flip gap), effective masses at the VBM and CBM of a `bands` run from the band curvature on each side of the edge, and broadened spin-resolved DOS.
- **Forces**: per-atom forces in Ry/Bohr (respecting `if_pos` fixed components) and a convergence threshold graph (`etot_conv_thr`, `forc_conv_thr`, `press_conv_thr`).
- **Optimization / MD**: energy against step for `relax`, `vc-relax`, `md`, and `vc-md` with 3D playback and GIF export; **Cell** tab (lengths, angles, volume) for `vc-relax`; **MD** tab (temperature, kinetic/potential/conserved energy, drift per ps) and **RDF / MSD** tab (g(r) of any pair of species with the coordination number; mean squared displacement per species with a diffusion coefficient) for MD runs.
- **Post-processing**: auto-discovers sibling files from `projwfc.x` (PDOS, fat bands, Löwdin charges), `dos.x` (DOS + integrated DOS), `bands.x` (band symmetry representations), `matdyn.x` (phonon dispersion, phonon DOS, and `flvec`/`fleig` supercell mode animation with `exp(iq·R)` phase across all QE `ibrav` Bravais lattices), `ph.x`/`dynmat.x` (Γ-point IR/Raman modes), `epsilon.x` (dielectric function and EELS, and from 1.3.0 the refractive index, absorption coefficient and reflectivity calculated from it, against energy or wavelength), `ph.x` with `fpol` (polarizability at imaginary frequencies, as printed; 1.3.0), `pp.x` cube / XSF grids (planar average, integral, vacuum levels and work function of a slab, charge difference, cube export), and `neb.x` runs (energy of each image along the reaction coordinate, joined by straight lines; the barrier from the highest image; each image in the 3D view).
- **Export**: CSV from tables and plots, PNG graphs, GIF animations, and CIF (P1) / POSCAR (preserving `if_pos` as Selective dynamics along the lattice vectors; the export says when the two cannot match) via **File ▸ Export Structure** or **Save Frame**.
- **Command line (headless)**: `moleditpy -r quantum_espresso_result_analyzer parse FILE [--json] [-s SECTION]` and `xyz FILE [--all] [-o PATH]` inspect outputs or extract XYZ trajectories without opening a GUI window.

Large outputs load on a background thread behind a progress dialog that can be cancelled. `.out` and `.log` are shared with other programs, so the header is checked first and another program's output goes on to the plugin that handles it.

-----

## 2. Usage notes

There is no molecular orbital window: `pw.x` uses a plane-wave basis and does not print orbital coefficients. Generate volumetric orbitals/densities as `.cube` files with `pp.x`: the Post-processing window analyzes them, and Cube File Viewer draws them.

-----

## 3. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Quantum ESPRESSO Input Generator](./Plugin-Quantum-ESPRESSO-Input-Generator), [Cell Editor](./Plugin-Cell-Editor), [Large System Viewer](./Plugin-Large-System-Viewer)

-----

*This page documents **Quantum ESPRESSO Result Analyzer v1.3.2**, and was last updated on 2026-12-25. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
