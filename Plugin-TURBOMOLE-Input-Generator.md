# Plugin: TURBOMOLE Input Generator

**TURBOMOLE Input Generator** writes the `coord` and `control` files that make up a [TURBOMOLE](https://www.turbomole.org/) job directory for the molecule in the editor, with a preview of both before you save.

| | |
| :--- | :--- |
| Repository | [`moleditpy_turbomole_input_generator`](https://github.com/HiroYokoyama/moleditpy_turbomole_input_generator) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `File ▸ Export ▸ TURBOMOLE Input...` + Plugins menu |
| Extra dependencies | none (TURBOMOLE is needed only to run the input) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. What it writes

- **Methods**: HF (no `$dft` group) and DFT — SVWN, BLYP, BP86, B3LYP, BHLYP, PBE, PBE0, TPSS, TPSSh, including the `_Gaussian` B3LYP/SVWN variants.
- **Basis sets**: the def2 family (SV(P) to QZVPP) and the older def- and bare families.
- **Jobs**: single point, geometry optimization, frequencies.
- **Dispersion**: DFT-D3 (zero, BJ, BJ + three-body) and DFT-D4. **RI**: `$rij`, `$ricore`, `jbas`, MARI-J.
- **Correlated and excited states**: RI-MP2, CC2, ADC(2), CCS, CIS, CIS(D) via `$ricc2` (SCS/SOS, `$freeze`, `$maxcor`, `$excitations`); TDDFT via escf (RPA or TDA). A `$ricc2` model always uses a Hartree-Fock reference.
- **Open shells, SCF damping, COSMO** (with optional dielectric or COSMO-RS output), population analysis and grid/cube output.
- The SCF density convergence is tightened automatically before ricc2 and escf, as the manual recommends.

Only keywords checked against the program's official manual are written; the repository's `design.md` lists the verified keywords, their sources and what was deliberately left out.

`coord` is in bohr, so the plugin converts from Ångström. The plugin has not been run against a real TURBOMOLE executable: check a bond length in your first calculation's output against the editor before trusting it. For elements beyond Kr the def2 sets use ECPs, so check the `$closed shells` occupation for heavy elements.

-----

## 2. Typical workflow

1. Load or draw a molecule and open `File ▸ Export ▸ TURBOMOLE Input...`.
2. Choose method, basis and job; check the `control` and `coord` previews.
3. **Save Job Directory...** writes `coord` and `control` into the folder you choose. It asks before it replaces an existing one.
4. Run the programs for your job. The window lists the commands.

| Job | Run |
| :--- | :--- |
| Single point | `dscf`, or `ridft` with RI |
| Optimization | `jobex`, or `jobex -ri` with RI |
| Frequencies | SCF, then `aoforce` |
| RI-MP2 / CC2 optimization | `jobex -level cc2` |
| RI-MP2 / CC2 frequencies | SCF, `ricc2`, then `NumForce -central -level cc2` |
| Correlated or excited states | SCF, then `ricc2` or `escf` |

-----

## 3. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Job Manager](./Plugin-Job-Manager) — submit the saved input to a cluster or a Job Server

-----

*This page documents **TURBOMOLE Input Generator v0.1.4**, and was last updated on 2026-12-23. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
