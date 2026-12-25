# Plugin: CIF Viewer

**CIF Viewer** is a visualization-only crystal-structure viewer for `.cif` files: unit-cell and supercell rendering, thermal-ellipsoid display, and disorder-aware bonding, built on [pymatgen](https://pymatgen.org/) for parsing (falling back to a built-in parser if pymatgen is unavailable).

| | |
| :--- | :--- |
| Repository | [`moleditpy_cif_viewer`](https://github.com/HiroYokoyama/moleditpy_cif_viewer) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `View ▸ CIF Viewer Panel` (dock panel) + `.cif` file opener + **Thermal Ellipsoids** 3D style |
| Extra dependencies | pymatgen, RDKit, PySide6, PyVista, NumPy |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Overview

Opening or dragging in a `.cif` file docks a control panel with five tabs: **Structure**, **Info**, **Supercell**, **Ellipsoids**, and **Cell / Axes**. The plugin registers its own 3D style ("Thermal Ellipsoids") so you can switch between standard ball-and-stick and ellipsoid rendering from the main app's style selector.

-----

## 2. Structure tab

- File loader showing the current filename.
- A structure-selector table for CIFs containing multiple structures.
- **Disorder Part** selector for disordered structures.
- **Display Mode**: **Whole Molecule** (default), **Asymmetric Unit** or **Packing**.
- **Display Style**: **Show hydrogen atoms** (including deuterium and tritium), **Show bonds**, and **Determine bond order (RDKit)** (off by default, not available with all disorder parts shown, limited to **Max number of atoms**, default 300).
- Bond detection uses the sum of covalent radii plus a 0.45&nbsp;Å tolerance, including for heavy-element solids. It accounts for occupancy, disorder group and disorder assembly.
- A summary box: unit-cell atom count, currently-rendered atom count, inferred bond count, and the current supercell repetition. View errors appear in the summary box.
- **Export Current View CIF...** writes the currently rendered supercell (including any duplicated/connectivity-fixed atoms) as a new `.cif` file. Occupancies are kept, and a mixed site (e.g. Fe 0.3 / Ni 0.7 on one position) is written as one line per element.
- A CIF needs positive cell lengths and angles between 0° and 180°. Limits are 64 MiB per file, 100,000 expanded atoms and 5,000 sites for periodic connectivity.
- **Occupancy and mixed sites** — partial occupancies are read from the file for every atom. When two elements share a position, the one with the higher occupancy is drawn, while the powder pattern and the export use the full composition.
- **Fallback reader** — if pymatgen cannot read a file, the built-in reader takes over. It follows CIF quoting rules, so primed labels such as `C1'` and `O5''` (nucleotides, sugars) load, and it finds the coordinate loop even when the anisotropic-displacement loop comes first. It applies the symmetry of the file, and a note under the file name says that it was used, or that something was left out or assumed.

-----

## 3. Info tab

Read-only, selectable crystallographic metadata parsed from the CIF file, grouped into three boxes:

| Group | Fields |
| :--- | :--- |
| Crystal & Unit Cell | space group (name and number), crystal system, cell a/b/c/α/β/γ, volume, Z, Z', density, μ, F(000) |
| Data Collection | temperature, wavelength, crystal size, θ range, hkl ranges, reflections collected/unique, R(int), completeness |
| Refinement | refinement method, number of reflections/parameters/restraints, GOOF, R1, wR2, R1 (all data), wR2 (all data), max shift, Flack parameter, difference peak/hole |

Any field the CIF does not provide reads `N/A`. A **Simulate Powder Pattern (XRD)...** button (enabled once a structure is loaded) opens a separate dialog that computes and plots a simulated powder X-ray diffraction pattern from the current structure — if a disorder variant is selected on the Structure tab, the simulation uses that variant. With all parts shown, each part scatters at its refined occupancy, and a mixed site scatters from every element it holds.

-----

## 4. Supercell tab

- Three spinboxes for a/b/c repetitions (range 0.1–8, default 1). The arrows step by 0.1, and the `+1`/`-1`/`+0.5`/`-0.5` buttons beside each box make larger steps. A **decimal** repetition produces a geometric slab clipped flush at both faces: a molecule straddling a cut face is cut along with it.
- **Keep molecules connected** (on by default) completes molecules that would otherwise be split across a cell boundary. Turn it off for large packing views.
- **Apply**, and the **1x1x1** / **2x2x2** / **3x3x3** presets.

-----

## 5. Ellipsoids tab

Controls for the **Thermal Ellipsoids** rendering style:

- **Show Circles** toggle, with a color picker (default black) and width spinbox (1–10, default 2) for the ellipsoid outline circles.
- **Probability %** spinbox (1.0–99.9%, default 50.0%) — the standard crystallographic displacement-ellipsoid probability level.
- **Fix Hydrogen Atom Size** toggle with an **H Scale (%VDW)** spinbox (1–100%, default 20%), since CIF files rarely refine anisotropic displacement parameters for hydrogen. An atom refined isotropically is drawn as a sphere; it never takes another atom's ellipsoid.
- **Switch to Ellipsoids Style** button, which also updates the main toolbar's style checkmark.

If a non-CIF molecule becomes active while the Thermal Ellipsoids style is selected, the viewer uses Ball-and-Stick.

-----

## 6. Cell / Axes tab

- **Show Unit Cell** toggle, and an opt-in **Scale Cell Box to Supercell** checkbox (by default the drawn box always represents a single 1×1×1 cell, even when the supercell is larger).
- Individual a/b/c **Axes** toggle, with axis width (1–12, default 5), a font dropdown (arial/courier/times), and font size (8–48, default 20).
- Five color pickers: axis A, axis B, axis C, cell edges, and the origin sphere.
- A 2×3 grid of view-direction buttons (a, b, c, -a, -b, -c) for one-click crystallographic camera alignment.

-----

## 7. Typical workflow

1. Open a `.cif` file (`File ▸ Import` or drag-and-drop — the `.cif` opener is registered automatically) — the CIF Viewer panel docks itself.
2. Check the Info tab for the parsed space group, cell parameters, and refinement statistics.
3. On the Supercell tab, set the a/b/c repetitions you need, toggle **Keep molecules connected** if working with a polymeric or extended structure, and adjust bonds and hydrogen visibility on the Structure tab.
4. Switch to the Thermal Ellipsoids style from the Ellipsoids tab if you want displacement-ellipsoid rendering, and tune the probability level and hydrogen scale.
5. Use Cell / Axes to show the unit cell box and align the camera along a crystallographic axis for a publication view.
6. Use **Export Current View CIF...** if you want to save the currently rendered supercell as a new file, or Simulate Powder Pattern (XRD) from the Info tab for a diffraction comparison.

-----

## 8. For plugin developers

Other plugins can read the loaded structure through `mw.moleditpy_cif_viewer` (`api_version` 1, `structure()`, `path()`). The contract is documented in `cif_viewer/api.py`. File > New (or opening another file) unloads the CIF, and `structure()` returns None.

-----

## 9. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [File Formats and Import/Export](https://github.com/HiroYokoyama/python_molecular_editor/wiki/File-Formats-and-Import-Export)

-----

*This page documents **CIF Viewer v2.1.6**, and was last updated on 2026-12-24. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
