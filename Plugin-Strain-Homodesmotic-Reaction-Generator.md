# Plugin: Strain Homodesmotic Reaction Generator

**Strain Homodesmotic Reaction Generator** detects the local bonding environments of a strained or highly constrained molecule and proposes small reference molecules for a draft homodesmotic or isodesmic reaction, balanced by mixed-integer linear programming. The equation is a draft for computing strain energies with quantum-chemical energies; the report says what is balanced and what still needs review.

> [!WARNING]
> **Upgrade to v0.12.2 if you used v0.12.1 or earlier.** The formula in exported TXT and CSV files, SE = sum(E_products) − sum(E_reactants), gives the stabilization energy, not the strain energy: strain energies calculated with it have the wrong sign (the size is right). **Load Species** also added the reference beside the open molecule without asking: check that input files made this way hold only the reference.
>
> **Upgrade to v0.12.1 if you used v0.12.0 or earlier.** Earlier versions called some reactions of conjugated molecules (cyclooctatetraene, 1,3-dienes, styrene, phenylacetylene) "Homodesmotic" although conjugation is lost in them, so their energy is not strain alone. Check the class of such reactions before you publish it. Equations and energies are unchanged.

| | |
| :--- | :--- |
| Repository | [`moleditpy_strain_homodesmotic_reaction_generator`](https://github.com/HiroYokoyama/moleditpy_strain_homodesmotic_reaction_generator) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `Analysis ▸ Strain Homodesmotic Reaction Generator` |
| Extra dependencies | `numpy`, `scipy` |

See [Official Plugins](./Official-Plugins) for the full catalogue.

![Strain Homodesmotic Reaction Generator](https://raw.githubusercontent.com/HiroYokoyama/moleditpy_strain_homodesmotic_reaction_generator/main/img/main.png)

-----

## 1. Features

- **Environments**: ketones, aldehydes, carboxylic acids, esters, amides and ureas, primary, secondary and tertiary amines, ethers and extended alkanes are detected and balanced.
- **MILP**: SciPy finds the optimal set of balance species. If no exact solution exists, the unresolved draft is reported; there is no silent elemental fallback.
- **One molecule, one species**: species are compared by canonical SMILES, so the same molecule written two ways cancels across the arrow. Reports still quote your SMILES as typed.
- **Your own species**: add balance species, mark one **Required**, override the reference molecule proposed for an environment, or exclude a species you cannot compute. The reaction type is re-derived from the resulting equation, so a substitution that breaks the balance is reported as broken.
- **Test Equation**: type or paste any reaction (a line copied from the report works) and have it graded by the same classifier; charge must balance as well as atoms. "Hypohomodesmotic" (0.12.1) means that the carbon groups match but the types of the C-C bonds do not, so the energy can also contain a change in conjugation.
- **One table** holds the whole draft: references, balance species and your entries. Sort by any column, load a species back into MoleditPy, and export as CSV, HTML or TXT. The HTML keeps the colour coding (target and reference cores, balancing cores, added species, your species, unresolved species). Loading a species asks whether to replace the open molecule or to add it beside; the report names alkenes without an E or Z label (0.12.2).

-----

## 2. Typical workflow

1. Open or draw the molecule and choose `Analysis ▸ Strain Homodesmotic Reaction Generator`.
2. Click **Analyze** and review the detected environments, the balance species and any unresolved entries.
3. To use different molecules, press **Add Species...** (a balance species, optionally **Required**, or a reference-molecule override). **Edit Selected...** and **Remove Selected** also work on the solver's own rows: substitute a reference, adopt or exclude a chosen species, or lift an exclusion.
4. Press **Analyze** again to apply the staged changes; the **Source** column shows where each row came from, including requests that could not be honoured.
5. Export the report, and compute the energies of every species before using the equation.

Reference: S. E. Wheeler, K. N. Houk, P. v. R. Schleyer, W. D. Allen, *J. Am. Chem. Soc.* **2009**, *131*, 2547–2560.

-----

## 3. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [ORCA Input Generator Pro](./Plugin-ORCA-Input-Generator-Pro), [Reaction Energy Diagram](./Plugin-Reaction-Energy-Diagram)

-----

*This page documents **Strain Homodesmotic Reaction Generator v0.12.2**, and was last updated on 2026-12-24. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
