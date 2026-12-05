# Plugin: Tblite Calculator

**Tblite Calculator** runs single-point GFN-xTB calculations through the [tblite](https://github.com/tblite/tblite) library. It never moves the atoms: geometry optimization with the same engine is the separate [xTB Optimizer](./Plugin-xTB-Optimizer); this plugin covers the rest of what tblite gives for one geometry.

| | |
| :--- | :--- |
| Repository | [`moleditpy_tblite_calculator`](https://github.com/HiroYokoyama/moleditpy_tblite_calculator) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9, <3.15` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `Extensions ▸ Tblite Calculator...` |
| Extra dependencies | `tblite` — on Windows install it from conda-forge (`mamba install -c conda-forge tblite-python`); PyPI ships no Windows wheels |

See [Official Plugins](./Official-Plugins) for the full catalogue.

![Tblite Calculator](https://raw.githubusercontent.com/HiroYokoyama/moleditpy_tblite_calculator/main/docs/screenshot.png)

-----

## 1. Features

- **Methods**: GFN2-xTB, GFN1-xTB, IPEA1-xTB.
- **Properties**: total energy, forces (max / RMS), Mulliken charges, per-atom energies, dipole and quadrupole moments, orbital energies with HOMO/LUMO and gap, Wiberg bond orders.
- **Vertical IP / EA**: IPEA1-xTB following the xtb program's `--vipea` protocol (ΔSCC energy differences minus the empirical IPEA shift of 4.8455 eV).
- **Solvation**: ALPB and GBSA, with an editable solvent list (any solvent name tblite knows can be typed in). CPCM/COSMO/PCM need a ddX-enabled tblite build that the standard packages do not ship, so they are not offered.
- **Charge and spin**: read from the molecule (RDKit formal charge and radical electrons) or set by hand; a uniform electric field and spin polarisation are under Advanced.
- Calculations run on a background thread; the dialog stays responsive.

-----

## 2. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [xTB Optimizer](./Plugin-xTB-Optimizer) — geometry optimization with the same engine

-----

*This page documents **Tblite Calculator v0.1.2**, and was last updated on 2026-12-05. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
