# Plugin: Compound Info Report

**Compound Info Report** makes a one-page characterization sheet for the current compound: a 2D structure drawing, basic properties, adduct ion *m/z* values and, on request, data from PubChem. The report can be printed or saved as PDF.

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

## 1. Report contents

- **Structure**: The 2D drawing. The numbers are calculated from the same drawing. If the 3D structure is a different compound, or the drawing cannot be read, a line in the window says which one the report describes. Without a 2D drawing (for example an XYZ file), the 3D structure is used.
- **Molecule Information**: Formula, molecular weight, exact (monoisotopic) mass and LogP (Crippen).
- **Adduct Ions**: $[M+H]^+$, $[M+\mathrm{Na}]^+$, $[M+\mathrm{K}]^+$, $[M-H]^-$ and $[M+\mathrm{Cl}]^-$. $[M-H]^-$ is left out for compounds without hydrogen. For a charged molecule only the $m/z$ of the ion itself is listed.
- **Online Data (PubChem)**: Tick **Fetch Online Data (CAS via PubChem)** to add the common name, physical state or color, density and up to five CAS numbers (main number first). This sends the compound's InChIKey to PubChem. **Cancel** stops a running request.

-----

## 2. Output

- **Print...** prints the report.
- **Save PDF...** writes it to a PDF file (default name `synthesis_report.pdf`).

-----

## 3. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: MS Spectrum Simulation Neo](./Plugin-MS-Spectrum-Simulation-Neo) — mass spectrometry molecular ion isotopic pattern simulation
- [Plugin: PubChem Structure Identifier](./Plugin-PubChem-Structure-Identifier) — identify compound names online

-----

*This page documents **Compound Info Report v2026.12.24**, and was last updated on 2026-12-24. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
