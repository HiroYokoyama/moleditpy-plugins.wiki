# Plugin: OpenMolcas Input Generator

**OpenMolcas Input Generator** writes one [OpenMolcas](https://gitlab.com/Molcas/OpenMolcas) `.input` file from the molecule in the editor, with a live preview before you save. Settings are remembered with the project.

> [!WARNING]
> **Upgrade to v0.1.5 if you used v0.1.4 or earlier.** Earlier versions wrote the ghost atoms of the XYZ Editor (`H:`, `H-Bq`, `Bq`) as real atoms with nucleus and electrons, without a warning. Redo counterpoise and NICS calculations made that way.
>
> **Upgrade to v0.1.4 if you used v0.1.3 or earlier.** In earlier versions, MP2 with 0 frozen orbitals still had a frozen core; a window left open while the molecule was edited saved the old structure; and on the command line an XYZ file whose atom count did not match was read wrongly. HF and RASSCF frequencies in a PCM solvent are wrong in OpenMolcas itself (seen with 23.10) and are refused now. Check or redo such results.
>
> **Upgrade to v0.1.3 if you used v0.1.2 or earlier.** OpenMolcas could not read the inputs of earlier versions, because the comment line after the atom count was missing. If you added that line by hand, check the charge and multiplicity of ions and open shells (they came from the last settings, not from the molecule), all open-shell MP2 results, and optimizations or frequencies with more than one CI root (they followed the highest root).

| | |
| :--- | :--- |
| Repository | [`moleditpy_openmolcas_input_generator`](https://github.com/HiroYokoyama/moleditpy_openmolcas_input_generator) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `File ▸ Export ▸ OpenMolcas Input (.input)...` |
| Extra dependencies | none (OpenMolcas is needed only to run the input) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. What it writes

| Job | Modules |
| :--- | :--- |
| Single point | `&GATEWAY` → `&SEWARD` → `&SCF` / `&RASSCF` (+ `&MBPT2` for MP2, `&CASPT2` / `&RASSI` after RASSCF) |
| Optimization | `&GATEWAY`, then a `>>> Do While` loop over `&SEWARD` → wavefunction → `&SLAPAF` |
| Frequencies | single point, then `&MCKINLEY` |

- Coordinates inline in `&GATEWAY`, symmetry C1; ANO-RCC, ANO-S, ANO-L, ANO-R1, cc-pVXZ, aug-cc-pVXZ and Pople basis presets (free text accepted).
- DFT with the native KSDFT functionals (B3LYP, PBE, PBE0, M06 family, ...); UHF + ZSpin for open shells; optional RICD (Cholesky).
- PCM solvent (the manual's 21 solvents); MP2 with frozen core. MP2 is refused for open shells. **Root to optimize** sets the CI root that an optimization or frequency job follows, the lowest by default (0.1.3). **MP2: correlate all electrons** switches the frozen core off (0.1.4).
- CASSCF/RASSCF active spaces and state averaging; single-state or MS-CASPT2 with IPEA and imaginary shifts; spin-orbit RASSI; transition-state search in `&SLAPAF`. `FindTS` was removed in 0.1.5, because it needs constraints that the plugin does not write. Ghost atoms of the XYZ Editor cannot be written: the plugin says so and saves nothing (0.1.5).

Only keywords checked against the program's official manual are written; the repository's `design.md` lists the verified keywords, their sources and what was deliberately left out.

-----

## 2. Typical workflow

1. Load or draw a molecule and open `File ▸ Export ▸ OpenMolcas Input (.input)...`. The coordinates and formal charge come from the molecule. The window follows later edits of the molecule; coordinates you edited by hand are kept until **Reload from editor** (0.1.4).
2. Choose the job and method; the preview updates as you go.
3. Save (`molcas.input` by default). From a terminal: `moleditpy -r openmolcas_input_generator generate water.xyz --method DFT --job OPT`.

-----

## 3. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Job Manager](./Plugin-Job-Manager) — submit the saved input to a cluster or a Job Server

-----

*This page documents **OpenMolcas Input Generator v0.1.5**, and was last updated on 2026-12-24. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
