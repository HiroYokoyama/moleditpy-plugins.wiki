# Plugin: Reaction Energy Diagram

**Reaction Energy Diagram** draws publication-quality reaction energy profiles in a window of its own. Collect the energies of the compounds as you open their calculations one after another, write each level as a sum of compounds, and export the figure as SVG, PDF, EPS, PNG or TIFF. Opening another file or **File ▸ New** in MoleditPy never clears the diagram, so values can be gathered across many output files.

> [!WARNING]
> **Upgrade to v0.3.4 if you used v0.3.3 or earlier.** Earlier versions could put wrong energies into a diagram without a message: output files with the same name in different folders became one compound with the energy of the last one, failed or unconverged calculations were read like good ones, and a barrier was measured from an earlier level when the level before the transition state had no energy. Check the values of such diagrams.
>
> **Upgrade to v0.3.3 if you used v0.3.2 or earlier.** Earlier versions read the last SCF energy from every Gaussian and GAMESS file. For MP2, coupled-cluster, double-hybrid, ONIOM, G4 and CBS-QB3 jobs that is not the energy of the method, and barriers could be off by many kcal/mol. Stored diagrams keep their numbers: read such files again.

| | |
| :--- | :--- |
| Repository | [`moleditpy_energy_diagram`](https://github.com/HiroYokoyama/moleditpy_energy_diagram) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.10` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `Extensions ▸ Reaction Energy Diagram...` + `.pmeedg` opener and drop handler |
| Extra dependencies | `matplotlib` |

See [Official Plugins](./Official-Plugins) for the full catalogue.

![Reaction Energy Diagram](https://raw.githubusercontent.com/HiroYokoyama/moleditpy_energy_diagram/main/img/main.png)

-----

## 1. Features

- **Compounds**: energies in Hartree read from ORCA, Gaussian and GAMESS output (electronic energy *E*, enthalpy *H* or Gibbs energy *G*; the last value in the file). **From Open Document** reads the output MoleditPy has open; reading a file again updates the compound of the same name. Energies can also be typed. For Gaussian and GAMESS the energy of the job's own method is read and named in the Source column; a correlated or composite job that stopped before printing it is refused (0.3.3). A failed or unconverged output is marked, and files with the same name are kept apart (0.3.4).
- **From Result Analyzer**: with the [ORCA](./Plugin-ORCA-Result-Analyzer), [Gaussian](./Plugin-Gaussian-Result-Analyzer) or [GAMESS](./Plugin-GAMESS-Result-Analyzer) Result Analyzer installed, pick any value it has read: final SCF energy, E + ZPE, U, H, G, or the ZPE, enthalpy and Gibbs corrections (for example a high-level single point plus a low-level `Gcorr`).
- **Levels**: a number in the input unit or an expression of compounds — `cat + sub`, `TS1 - cat`, `2*monomer`, `{Pd(PPh3)2} + L`. Values are shown relative to the first level of the first visible pathway (or, with **Style ▸ Zero ▸ First level of each pathway**, each pathway from its own first level), in kcal/mol, kJ/mol, eV or Hartree.
- **Pathways**: several, each in its own colour and shown or hidden. A new pathway copies the steps of the current one. Levels are minima or transition states, placed in order or at a chosen position so pathways can share or skip steps.
- **Mouse placement**: drag any label, value, structure or barrier value; right-click it to hide, edit or reset it; click a level to find it in the table.
- **No overlapping text**: when pathways have close energies, labels and values left in their default place step out of each other's way (a value moves above its bar, under its label), and a value printed twice by pathways sharing a level is shown once. Dragged items stay where they were put; the Style tab can switch this off.
- **Zoom**: Ctrl+wheel zooms the view around the mouse; **View ▸ Zoom In / Zoom Out / Actual Size / Fit to Window** (`Ctrl++`, `Ctrl+-`, `Ctrl+0`, `Ctrl+9`). Exports are unaffected. The mouse wheel scrolls the figure, and does not change a setting it passes over unless that field was clicked first.
- **Undo / Redo**: **Edit ▸ Undo** (`Ctrl+Z`) and **Redo** (`Ctrl+Y` / `Ctrl+Shift+Z`) for every edit, dragged labels included.
- **Copy Values as Table**: **Edit ▸ Copy Values as Table** copies every level's value and every compound's energy as tab-separated rows, ready for a spreadsheet or an SI table.
- **Style**: fonts, sizes and colours for every text element; IUPAC quantity symbols by default (Δ*G*, Δ*G*‡) and matplotlib math text in labels; number format; dashed, dotted, solid, smooth-curve or no connectors; barrier arrows from the minimum before each transition state; 2D structures drawn from SMILES (or from the molecule loaded in MoleditPy), with `A + B` (spaces around the plus) drawing several molecules on one scale with a plus between them; axes, legend, figure size and background. **Reset Style to Defaults** puts it all back. 2D structures are drawn at the size that is set (0.3.4); before, they were 1.39 times larger, so multiply "Structure size" by 1.39 to keep the look of an old diagram.
- The figure on screen has the exported size. SVG keeps text as text; PDF and EPS embed the fonts.
- **Files**: diagrams save as `.pmeedg`, which MoleditPy opens directly or when dropped on its window, and optionally inside the `.pmeprj` project. Dropping a `.pmeedg` on the diagram window opens it; dropping output files there adds them as compounds.
- **Own window**: the diagram window is independent of the main window, so either can be in front; it closes together with MoleditPy. The current diagram is kept between sessions even when never saved.

-----

## 2. Typical workflow

1. Open `Extensions ▸ Reaction Energy Diagram...`.
2. On the **Compounds** tab choose *G*, *H* or *E* and add the outputs with **From Output Files...**, or use **From Open Document** while going through the calculations.
3. On the **Levels** tab add a level per step, for example `cat + sub` for the start and `TS1` for the transition state.
4. Set the look on the **Style** tab, drag labels into place, and use **File ▸ Export Image...** or **Copy Image**.
5. **File ▸ Save** writes a `.pmeedg` file.

The window also runs on its own: `python -m energy_diagram [file.pmeedg]`.

-----

## 3. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [ORCA Result Analyzer](./Plugin-ORCA-Result-Analyzer), [Gaussian Result Analyzer](./Plugin-Gaussian-Result-Analyzer), [GAMESS Result Analyzer](./Plugin-GAMESS-Result-Analyzer), [Atom Index Mapper](./Plugin-Atom-Index-Mapper)

-----

*This page documents **Reaction Energy Diagram v0.3.4**, and was last updated on 2026-12-23. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
