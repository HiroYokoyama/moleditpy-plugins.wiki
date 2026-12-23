# Plugin: Atom Index Mapper

**Atom Index Mapper** renumbers the molecule loaded in MoleditPy into the atom order of another structure file, for NEB or IRC calculations whose two endpoints must share one atom order. Reactant and product optimised separately almost never do: atom 7 in one file is atom 12 in the other. The plugin works out which atom is which through the bonds the two structures share, so every bond the reaction leaves alone is kept, superimposes the result onto the reference, and animates the path between the two in the 3D view.

> [!WARNING]
> **Upgrade to v0.3.1 if you used v0.3.0 or earlier.** The badge "Order matched" compared only the elements, so two files with the same elements but different atoms at equal numbers looked matched. Build a path again if you made it from such files without pressing **Match Indices**. A renumbering also left the saved constraints on the old atom numbers: check them in the Constrained Optimization dialog.

| | |
| :--- | :--- |
| Repository | [`moleditpy_atom_index_mapper`](https://github.com/HiroYokoyama/moleditpy_atom_index_mapper) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.10` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `3D Edit ▸ Atom Index Mapper...` |
| Extra dependencies | none (SciPy is used for the assignment when installed) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

![Atom Index Mapper](https://raw.githubusercontent.com/HiroYokoyama/moleditpy_atom_index_mapper/main/img/main.png)

-----

## 1. Features

- **Match Indices** renumbers the loaded molecule into the reference file's order. Constraints saved in MoleditPy take the new numbers (0.3.1).
  - *Minimal change* (default) looks for the order that crosses the fewest energy barriers. Mappings are ranked by bonds formed or broken, then stereo inversions (tetrahedral centres, cis/trans double bonds), then the change in bond lengths and angles, and only then the overall RMSD. Rotations about single bonds and other conformational differences cost nothing, so a CH2 or methyl never ends up with inverted handedness and the two oxygens of a COOH are never swapped into a fake proton transfer.
  - The cheapest alternatives are listed as candidates; double-click one to use it.
  - *Closest shape* (the earlier behaviour) and *Distance* (frames already on top of each other) remain available, and *Pinned pairs* (`1:3, 5:8`, reference:loaded) force a choice.
  - The report lists the bonds found only in one structure (the bonds the reaction forms and breaks), every stereo change, the RMSD, the maximum-deviation atom and each atom's deviation.
  - An optional *Superimpose after matching (Kabsch)* checkbox (off by default) renumbers and superimposes in a single undo step using the *Fit on* choice from the Superimpose tab.
- **Renumber by hand in the 3D view**: turn on picking and click atoms in the order you want them numbered, or give one picked atom a new number (*Swap* or *Move*). With *Hydrogens follow their atom* (default), a heavy atom's hydrogens are renumbered with it and placed right after it.
- **Superimpose** rotates and moves the loaded molecule onto the reference, atom *i* onto atom *i* (Kabsch), fitted on all atoms, heavy atoms or the picked atoms. The shape is never changed.
- **Compare in 3D**: overlay the reference as the same model as the loaded molecule (one scene, as in Molecule Comparator) or as thin translucent sticks. Only each molecule's carbon skeleton is recoloured by default, so heteroatoms keep their element colours. Atom numbers for both structures, dotted lines joining atom *i* to atom *i* with pairs beyond a threshold shown in red and counted, and an option to leave hydrogens out.
- **Path animation**: build 3-500 frames by IDPP or linear interpolation in the background (progress bar, cancel), with selectable pre-alignment (*All atoms*, *Heavy atoms*, *Selected atoms* or *None* to keep the current coordinate frame) and bond lengths and angles held so no atom drifts away. Play them between the start (green) and end (orange) with bonds forming and breaking, scrub with a slider, export a multi-frame XYZ as a NEB initial path, or take any frame as the new coordinates (a transition-state guess). Before matching, the path follows the files' own numbering, showing what a NEB program would do with them.
- **Status badges** show whether the reference is loaded, the atom order matches, the molecule is fitted (with its RMSD) and a path is built. The atom-order badge is orange when equal numbers hold the same element but differ in bonds or stereo (0.3.1).
- Reads XYZ (multi-frame too, defaulting to the last frame), MOL, SDF, MOL2 and PDB, chosen with **Browse...** or dropped on the window. XYZ bonds come from the geometry; other formats use the file's bonds and bond orders unless *Take bonds from the geometry* is ticked.
- Every change is a single undo step. The renumbered order is what MoleditPy exports, saves and passes to input generators.

-----

## 2. Typical workflow

1. Load one endpoint in MoleditPy with 3D coordinates.
2. Open `3D Edit ▸ Atom Index Mapper...` and choose the other endpoint with **Browse...**, or drop the file on the window.
3. Click **Match Indices**. The two structures must contain the same atoms (same count of every element); otherwise the difference is shown and nothing changes. Check the bond and stereo changes, and pick another candidate or fix numbers in **Renumber by Hand** if needed.
4. **Superimpose** to bring it into the reference's frame, and tick **Overlay reference** (and **Connect corresponding atoms**) to compare the two by eye.
5. **Path Animation**: **Build Path**, then **Play**, or **Export XYZ...** for the NEB input.
6. Export the structure (for example `File ▸ Export ▸ XYZ`) for the calculation.

-----

## 3. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [ORCA Input Generator Pro](./Plugin-ORCA-Input-Generator-Pro), [Reaction Energy Diagram](./Plugin-Reaction-Energy-Diagram)

-----

*This page documents **Atom Index Mapper v0.3.1**, and was last updated on 2026-12-24. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
