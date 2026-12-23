# Plugin: Cell Editor

**Cell Editor** edits the current molecule as a crystal: unit-cell parameters, space-group symmetry, symmetry operations and elements, and direct dragging of atoms in MoleditPy's own 3D view. It is a MoleditPy port of CelleditPy. The generated full cell becomes the host's current molecule, with the cell recorded in the `moleditpy_cell` property, so the other cell-aware plugins (the periodic input generators, the Large System Viewer, the MD tools) pick it up.

> [!WARNING]
> **Upgrade to v0.5.7 if you used v0.5.6 or earlier.** Earlier versions could change a structure without a message: POSCAR files with a negative scale and Cartesian positions or with three scale factors, extended XYZ files with another column order, and CIF labels such as `HO1` or `CD1` without a type symbol were read wrongly; **Set Vacuum** tore a layer that crosses the cell boundary; left-handed cells and supercell matrices with a negative determinant gave the mirror image; and editing atoms or bonds removed charges, isotopes and aromatic bonds. Load such files again and redo what was exported.
>
> **Upgrade to v0.5.6 if you used v0.5.5 or earlier.** Earlier versions could show and export wrong crystals without an error: CIF files in a non-standard setting such as `P 21/n` were expanded with the operations of the standard one, atoms on special positions written with rounded coordinates (0.3333, 0.6667) were tripled, and opening the panel again put the editor's old structure over a molecule changed in MoleditPy. Load such files again and redo what was exported from them.

| | |
| :--- | :--- |
| Repository | [`moleditpy_cell_editor`](https://github.com/HiroYokoyama/moleditpy_cell_editor) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.10` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | GPL-3.0-or-later |
| Menu location | `3D Edit ▸ Cell Editor...` (toggles a panel docked on the right of the main window) |
| Extra dependencies | `spglib` (without it the editor works but only in P 1) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Features

- **Cell editing**: set a/b/c and α/β/γ directly; atoms keep their Cartesian positions. Auto-fit shrinks or grows the cell to the smallest size containing the atoms (van der Waals aware, angles kept). The van der Waals margin now also applies to the a, b and c axes, so the same button can give a larger cell than before (0.5.7).
- **Space groups**: all 230 groups from spglib. The editor holds the asymmetric unit and generates the full cell from it; the cell spin boxes enforce the crystal system's constraints (cubic a = b = c, hexagonal γ = 120°, ...). The symmetry operations of a CIF are used in the setting of the file, and that setting is kept in the saved CIF and the project (0.5.6).
- **Symmetry operations**: every operation in xyz notation. Selecting one highlights the atoms it generates; selecting a generated atom names the operation and source atom behind it.
- **Symmetry elements in 3D** (View tab, off by default): rotation and screw axes, mirror and glide planes, inversion centres and rotoinversion axes, clipped to the cell.
- **Direct dragging**: grab an atom in the main 3D view and move it in the camera plane. With a space group set, dragging a generated atom moves its source and every equivalent follows. Release commits one undo step; Esc cancels.
- **Structure operations**: shift or rotate into the cell, fit to an axis, wrap into the cell, complete molecules split by the boundary, delete atoms by clicking.
- **Atom, bond and group editing**: a table for the asymmetric unit (fractional or Cartesian, selecting a row highlights the atom and its symmetry equivalents in 3D from 0.5.0), element replacement (**Replace Element**), a bond editor with distance-based detection, and translation or rotation of one connected molecule.
- **Move atoms with the cell** is on by default in every space group but P 1 (0.6.0): when a lattice constant changes, the fractional coordinates stay and the atoms keep their special positions.
- **Build tab** (0.4.0): crystal prototypes (sc, fcc, bcc, hcp, diamond, rocksalt, zincblende, CsCl, fluorite, wurtzite, perovskite, rutile, graphene, h-BN), **Find Symmetry** (spglib), primitive/Niggli cells, integer supercell matrices, and `(hkl)` slabs with vacuum along any axis.
- **Supercell display**: tile na × nb × nc for display, or **Apply Supercell as New Cell** to make the tiled structure the working cell in P 1 (up to 10,000 atoms). More than 10,000 displayed atoms are refused (0.5.7).
- **Formats**: load CIF, POSCAR/CONTCAR and extended XYZ; export CIF (with space group and asymmetric-unit sites), POSCAR, Quantum ESPRESSO cards and extended XYZ (0.4.0).
- **Project persistence** (0.5.1): saves and restores the cell, asymmetric unit, space group and bonds inside MoleditPy project files (`.pmeprj`).
- **Undo/redo**: 50 steps in the panel; the host's Ctrl+Z still drives the host's history.

-----

## 2. Typical workflow

1. Open a molecule or crystal in MoleditPy and choose `3D Edit ▸ Cell Editor...`. A molecule that carries a `moleditpy_cell` record uses that cell; otherwise a vacuum cell is fitted around it.
2. Edit the cell, space group and atoms. Every change goes to the host at once, so the 3D view always shows the full cell.
3. **Apply to MoleditPy** records a host undo checkpoint and marks the project modified.
4. Hand the structure to a periodic input generator (VASP, Quantum ESPRESSO, CP2K, Gaussian PBC), which uses the recorded cell, or save it as CIF.

Bonds crossing the cell boundary are not drawn, and displayed positions are not wrapped unless you use **Wrap**. From 0.5.1 the cell and space group are saved inside MoleditPy project files (`.pmeprj`) and restored when the project is reopened.

-----

## 3. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [CIF Viewer](./Plugin-CIF-Viewer), [Slab Builder](./Plugin-Slab-Builder), [Large System Viewer](./Plugin-Large-System-Viewer)
- [VASP Input Generator](./Plugin-VASP-Input-Generator), [Quantum ESPRESSO Input Generator](./Plugin-Quantum-ESPRESSO-Input-Generator), [CP2K Input Generator](./Plugin-CP2K-Input-Generator)

-----

*This page documents **Cell Editor v0.6.0**, and was last updated on 2026-12-24. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
