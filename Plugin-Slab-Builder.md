# Plugin: Slab Builder

**Slab Builder** cuts oriented surface slabs from 3D bulk crystal structures along arbitrary $(hkl)$ Miller indices and exports them as standard P1 CIF files, ready for periodic DFT calculations in VASP, Quantum ESPRESSO, or CP2K.

> [!WARNING]
> **Upgrade to v0.10.6 if you used v0.10.4 or earlier.** Earlier versions could cut wrong slabs without an error:
> - **An atomic plane split between both faces**, with coordinates rounded in the file (1/3 written as 0.33333) or relaxed structures.
> - **A bulk with missing atoms** (only the asymmetric unit read) was cut without a warning.
> - **(hkil) in a cell that is not hexagonal** cut a different plane.
> - **Save CIF and Copy CIF** wrote the previous crystal when the file had changed.
> - **Reduce the bulk to its primitive cell** removed real distortions of up to 0.1 Å.
> 
> Check such slabs and cut them again. v0.10.5 lost the warning about missing atoms on the way to an input generator.
>
> Versions before 0.10.4 read ICSD CIF files wrongly without any error. ICSD writes 0 as `.`, and those sites were dropped, so every atom at the origin or on a coordinate plane disappeared (KMnF3 came out as a lone K). A site labelled `Wat` was read as tungsten instead of oxygen. If you built an input from an ICSD CIF with an older version, load the CIF again in 0.10.4 or later and regenerate the input.

| | |
| :--- | :--- |
| Repository | [`moleditpy_slab_builder`](https://github.com/HiroYokoyama/moleditpy_slab_builder) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `Structure ▸ Slab Builder...` |
| Extra dependencies | None (uses NumPy, PyVista, RDKit from the MoleditPy environment) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Bulk crystal inputs

The plugin accepts bulk crystal inputs from two sources:

1. **CIF File**: Load a `.cif` crystal structure file from disk with full space-group symmetry expansion into a primitive or conventional bulk cell.
2. **CIF Viewer Panel**: Read the crystal currently open in the **CIF Viewer** plugin panel directly.

-----

## 2. Surface plane selection (Miller indices)

- **Arbitrary $(hkl)$ planes**: Specify any integer Miller index triplet $(h, k, l)$. The plugin constructs an oriented surface basis such that vectors $\mathbf{a}$ and $\mathbf{b}$ lie within the surface plane, and vector $\mathbf{c}$ stacks along the surface normal.
- **Hexagonal Miller-Bravais indices**: Accepts four-index notation $(h, k, i, l)$ for hexagonal systems, automatically enforcing and folding the redundant index $i = -(h + k)$ into standard $(h, k, l)$.

-----

## 3. Slab thickness, termination, and vacuum

- **Layer count**: Set the number of surface repeat layers to control the physical thickness of the slab.
- **Constant-thickness termination shift**: Slide the cut window continuously through the bulk unit cell along the surface normal to expose different atomic surface terminations. The cut window maintains a strictly constant thickness, guaranteeing that the total atom count remains invariant while scanning terminations.
- **Symmetric vacuum padding**: Add vacuum spacing along the surface normal. The vacuum is split symmetrically across the top and bottom faces, centering the slab in the periodic unit cell.
- **Orthogonal normal alignment**: By default, reorients $\mathbf{c}$ strictly perpendicular to the surface plane ($\alpha = \beta = 90^\circ$), ensuring an orthogonal vacuum gap for efficient DFT calculations. Straightening $\mathbf{c}$ slides the upper layers sideways, so their atoms are folded back inside the $\mathbf{a}$/$\mathbf{b}$ faces.

-----

## 4. Supercells and export

- **In-plane supercells**: Multiply the slab cell by integer factors ($n_a \times n_b \times n_c$) to create larger surface unit cells for adsorbate adsorption, defect studies, or surface reconstructions.
- **P1 CIF output**: Save the generated slab to a CIF file or copy it to the clipboard. The generated P1 CIF geometry round-trips exactly into MoleditPy's DFT input generators (**VASP**, **Quantum ESPRESSO**, **CP2K**).

-----

## Usage notes

Supercell repeats are applied after slab construction. Use integer Miller indices, a positive layer count and finite vacuum/termination-shift values. Termination previews reflect the current settings. Supercells support up to 100,000 atoms (the shared periodic limit, checked once). A supercell preview is never used as the source of the next build, so changing the repeats does not multiply an already expanded cell.

-----

## 5. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: CIF Viewer](./Plugin-CIF-Viewer) — visual crystal structure viewer
- [Plugin: VASP Input Generator](./Plugin-VASP-Input-Generator) — generate VASP POSCAR/INCAR for surface slabs
- [Plugin: Quantum ESPRESSO Input Generator](./Plugin-Quantum-ESPRESSO-Input-Generator) — generate pw.x inputs for surface slabs
- [Plugin: CP2K Input Generator](./Plugin-CP2K-Input-Generator) — generate Quickstep inputs for surface slabs

-----

*This page documents **Slab Builder v0.10.6**, and was last updated on 2026-12-23. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
