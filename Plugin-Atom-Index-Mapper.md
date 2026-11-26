# Plugin: Atom Index Mapper

**Atom Index Mapper** renumbers the molecule loaded in MoleditPy into the atom order of another structure file, for NEB or IRC calculations whose two endpoints must share one atom order. Reactant and product optimised separately almost never do: atom 7 in one file is atom 12 in the other. The plugin works out which atom is which through the bonds the two structures share, so every bond the reaction leaves alone is kept, and can superimpose the result onto the reference at minimum RMSD.

| | |
| :--- | :--- |
| Repository | [`moleditpy_atom_index_mapper`](https://github.com/HiroYokoyama/moleditpy_atom_index_mapper) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.10, <3.15` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `3D Edit ▸ Atom Index Mapper...` |
| Extra dependencies | none (SciPy is used for the assignment when installed) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

![Atom Index Mapper](https://raw.githubusercontent.com/HiroYokoyama/moleditpy_atom_index_mapper/main/img/main.png)

-----

## 1. Features

- **Match Indices** renumbers the loaded molecule into the reference file's order.
  - *Connectivity* (default) pairs atoms through the largest common bonded framework, piece by piece, so a reaction that joins or splits fragments keeps each fragment's bonds. Among symmetric choices (a ring flip, a tert-butyl group) the one that superimposes best is used.
  - Hydrogens follow the heavy atom they sit on and are matched by geometry; a proton that moves between atoms is paired by distance.
  - *Distance* pairs each atom with the nearest one of the same element, for structures already on top of each other (frames of one path).
  - *Pinned pairs* (`1:3, 5:8`, reference:loaded) settle an ambiguous choice.
  - The report lists the bonds found only in one structure (the bonds the reaction forms and breaks), the RMSD after superposition and every atom's deviation.
- **Change one number by hand**: select an atom in the 3D view, type its new number and apply. *Swap* exchanges numbers with the atom that had it; *Move* puts the atom there and shifts the atoms between by one.
- **Superimpose** rotates and moves the loaded molecule onto the reference, atom *i* onto atom *i*, by the Kabsch algorithm, fitted on all atoms, heavy atoms or the selected atoms. The shape is never changed; the RMSD before and after is shown.
- Reads XYZ (multi-frame too, defaulting to the last frame), MOL, SDF, MOL2 and PDB. XYZ bonds come from the geometry; other formats use the file's bonds unless *Take bonds from the geometry* is ticked.
- Both actions are single undo steps. The renumbered order is what MoleditPy exports, saves and passes to input generators.

-----

## 2. Typical workflow

1. Load one endpoint in MoleditPy with 3D coordinates.
2. Open `3D Edit ▸ Atom Index Mapper...` and choose the other endpoint with **Browse...**.
3. Click **Match Indices**. The two structures must contain the same atoms (same count of every element); otherwise the difference is shown and nothing changes. Fix single numbers by hand if needed.
4. Optionally click **Superimpose** to bring it into the reference's frame, which keeps an interpolated NEB path short.
5. Export the structure (for example `File ▸ Export ▸ XYZ`) for the calculation.

-----

## 3. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [ORCA Input Generator Pro](./Plugin-ORCA-Input-Generator-Pro), [Reaction Energy Diagram](./Plugin-Reaction-Energy-Diagram)

-----

*This page documents **Atom Index Mapper v0.0.1**, and was last updated on 2026-11-26. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
