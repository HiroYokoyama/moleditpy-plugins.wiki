# Plugin: ReShiki Importer

**ReShiki Importer** opens [ReShiki](https://reshiki.com/) drawings (`.rsk`) in MoleditPy's 2D editor, and pastes structures copied in ReShiki, keeping their atoms, bonds, charges, radicals and wedge/hash stereo. Draw a structure in ReShiki, bring it into MoleditPy, and carry on to 3D conversion and input generation. Stereocentres of Haworth and Fischer projections arrive as R/S labels (0.5.2).

> [!NOTE]
> **ReShiki is a separate application by another author.** It is developed by Ameyanagi ([reshiki.com](https://reshiki.com/), source at [Ameyanagi/ReShiki](https://github.com/Ameyanagi/ReShiki)) and licensed MIT OR Apache-2.0. This plugin is not part of ReShiki: it only reads ReShiki's file and clipboard formats and contains none of its code. Please report problems with the importer to the plugin's repository, not to ReShiki.

> [!WARNING]
> **Upgrade to v0.5.2 if you used v0.5.1 or earlier.** In earlier versions sugars drawn as Haworth or Fischer projections arrived without any stereocentre and without a message, so the 3D conversion built an arbitrary diastereomer. Import them again and redo their 3D structures and calculations.

| | |
| :--- | :--- |
| Repository | [`moleditpy_reshiki_importer`](https://github.com/HiroYokoyama/moleditpy_reshiki_importer) |
| Author (plugin) | HiroYokoyama |
| Original application | [ReShiki](https://reshiki.com/) by Ameyanagi |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `File ▸ Import ▸ Import .rsk (ReShiki Importer)...` and `Edit ▸ Paste from ReShiki` (Ctrl+Alt+V) |
| Extra dependencies | None (uses RDKit and PySide6 from the MoleditPy environment) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Opening and pasting

- **Open a `.rsk` file**: `File ▸ Import ▸ Import .rsk (ReShiki Importer)...`, drag the file onto the MoleditPy window, or open it from the command line (`moleditpy drawing.rsk`). The drawing replaces the current 2D structure as one undo step, and the status bar says what was imported and what was left out.
- **Paste from ReShiki**: copy in ReShiki (Ctrl+C), then choose `Edit ▸ Paste from ReShiki` or press **Ctrl+Alt+V** (**Cmd+Option+V** on macOS). The structure is added to the current drawing at the centre of the view, as one undo step. It reads ReShiki's own clipboard data: its native format on Windows, macOS and Linux, and its text copy where no native clipboard is available.

-----

## 2. What is imported

| ReShiki | MoleditPy |
| :--- | :--- |
| Atoms, charges, radicals | Same |
| Single, double, triple bonds | Same |
| Aromatic bonds (including circle rings) | Kekulé structure, assigned with RDKit |
| Wedge, hollow wedge, bold single bond | Wedge |
| Hash, hashed single bond | Dash |
| Abbreviations (Ph, OMe, …) | Their full structures |
| Dative, partial bonds | Single bond (reported) |
| Quadruple bonds | Triple bond (reported) |

Coordinates are scaled to MoleditPy's bond length and centred in the view.

**Left out, and reported:** reaction arrows, text, shapes, reaction schemes, isotope labels, centroid atoms of π-complexes and their bonds, hydrogen-interaction bonds, generic-structure sites (atom lists, link-node ranges, repeat units) and 3D models. Bonds ReShiki inferred from crystal distances are imported, with a note that their chemistry was never validated. The editor holds molecules, not figures. MoleditPy's 2D editor has no field for the number of hydrogens; from 0.5.3 the message counts the atoms that get another number than in ReShiki. Check metal hydrides imported earlier.

**Format support:** written against ReShiki document format version 62 (ReShiki 0.18.0) from 0.5.1. A newer file still imports, with a note that its version is newer than the importer knows.

-----

## Usage notes

Supports ReShiki document format 62 (ReShiki 0.18.0). Newer formats are imported on a best-effort basis, with messages identifying unsupported content. From 0.5.0, an atom with more than 2 radical electrons (possible since format 37) is imported unchanged and counted in the status-bar note, rather than passed through silently. From 0.5.1, each connected aromatic ring system is kekulized on its own, so one ring that cannot be kekulized no longer turns every aromatic ring in the drawing into single bonds; a ring with an odd electron count, such as a neutral cyclopentadienyl, gets the one radical electron its count implies.

-----

## 3. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: Paste from ChemDraw](./Plugin-Paste-from-ChemDraw) — paste structures copied in ChemDraw
- [ReShiki](https://reshiki.com/) — the drawing application itself, with its own [visual manual](https://reshiki.com/guide/first-molecule/)

-----

*This page documents **ReShiki Importer v0.5.3**, and was last updated on 2026-12-24. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
