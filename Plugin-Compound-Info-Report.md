# Plugin: Compound Info Report

**Compound Info Report** generates comprehensive compound characterization sheets containing 2D structure diagrams, IUPAC identifiers, physicochemical descriptors, and mass spectrometry adduct tables, exportable as styled HTML, PDF, or text reports.

> [!WARNING]
> **Upgrade to v2026.12.23 if you used v2026.10.24 or earlier.** After a 2D edit without a new 3D conversion, earlier versions showed the new picture with the formula, masses, adducts, LogP and CAS number of the old compound. Compare the formula with the picture in such reports.

| | |
| :--- | :--- |
| Repository | Bundled in [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) (`plugins/Compound_Info_Report`) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `Analysis ▸ Compound Info Report...` |
| Extra dependencies | None (uses RDKit, PySide6 from the MoleditPy environment) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Generated compound properties

Compiles comprehensive chemical information for synthesized or studied compounds:
- **Identifiers**: Canonical SMILES, Standard InChI, Standard InChIKey, and formula.
- **Molecular metrics**: Exact monoisotopic mass, average molecular weight, heavy atom count, chiral center count.
- **Physicochemical descriptors (Lipinski & Veber rules)**:
  - Calculated $\log P$ (Wildman-Crippen CrippenLogP).
  - Topological Polar Surface Area (TPSA in $\mathrm{\AA}^2$).
  - Hydrogen Bond Donors (HBD) and Acceptors (HBA).
  - Rotatable bond count and Fraction Csp3.
- **Mass Spectrometry Adduct Table**: Precomputed theoretical $m/z$ values for common ionization adducts:
  - Positive mode: $[M+H]^+$, $[M+\mathrm{Na}]^+$, $[M+\mathrm{K}]^+$, $[M+\mathrm{NH_4}]^+$, $[2M+H]^+$.
  - Negative mode: $[M-H]^-$, $[M+\mathrm{HCOO}]^-$, $[M+\mathrm{CH_3COO}]^-$, $[2M-H]^-$.

-----

## 2. Report formatting and export

- **Embedded 2D structure rendering**: Embeds a vector or high-resolution 2D chemical diagram of the compound. The numbers come from the same 2D drawing (2026.12.23); a line in the window says so when the 3D structure is a different compound.
- **Multi-format output**: Export reports directly to print-ready HTML (styled with modern typography), PDF, or plain text for lab notebook integration.

-----

## Usage notes

Reports include validated identifiers and charged/isotopic masses. PubChem responses support up to 8 MiB. Use Cancel to stop a pending report. CAS numbers keep the order of PubChem, main number first; with 2026.12.23 or earlier the main one could be missing.

-----

## 3. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: MS Spectrum Simulation Neo](./Plugin-MS-Spectrum-Simulation-Neo) — mass spectrometry molecular ion isotopic pattern simulation
- [Plugin: PubChem Structure Identifier](./Plugin-PubChem-Structure-Identifier) — identify compound names online

-----

*This page documents **Compound Info Report v2026.12.24**, and was last updated on 2026-12-24. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
