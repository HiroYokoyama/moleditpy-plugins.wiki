# Plugin: Group Template

**Group Template** provides a searchable palette of 310 common substituent abbreviations and functional groups for MoleditPy's 2D editor, allowing rapid molecular assembly with standard bond lengths, live previews, and atom-preserving attachment semantics.

| | |
| :--- | :--- |
| Repository | [`moleditpy_group_template`](https://github.com/HiroYokoyama/moleditpy_group_template) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `Plugin ▸ Editing ▸ Group Template` (also adds a **Groups** toolbar button) |
| Extra dependencies | None (uses RDKit, PySide6 from the MoleditPy environment) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Palette contents (310 substituents)

The library encompasses 310 widely used chemical fragments:
- **Alkyl & Aryl groups**: Me, Et, i-Pr, t-Bu, Ph, Bn, Mes, Tol, naphthyl, biphenyl.
- **Protecting groups**: Boc, Cbz, Fmoc, Ts, Ms, Tf, Ac, Bz, TBS, TBDPS, TMS, TIPS, PMB, Trityl.
- **Heterocycles**: Pyridyl, thienyl, furyl, oxazolyl, thiazolyl, indolyl, quinolyl, morpholinyl, piperidinyl.
- **Biomolecules**: Side chains of natural amino acids and the nucleobases (adenine, guanine, cytosine, thymine, uracil).
- **Borylation & Cross-coupling**: Bpin, Bneop, $-\mathrm{BF}_3\mathrm{K}$, stannyl fragments, phosphines ($\mathrm{PPh}_2, \mathrm{PCy}_2$).

-----

## 2. Attachment semantics: the `*` attachment point

Every group thumbnail clearly indicates an attachment point denoted by an asterisk (`*`):

- **Click an existing atom**: The group is bonded directly to the clicked atom, and the clicked atom **preserves its original element**. For example, clicking a nitrogen atom and selecting `Ph` creates an $\mathrm{N}-\mathrm{Ph}$ bond, rather than replacing the nitrogen with carbon.
- **Click empty space**: The group is deposited onto the canvas retaining its `*` dummy atom, keeping open valences explicitly marked until connected.

This differs intentionally from built-in User Templates (which overwrite the clicked atom with the template's first atom), avoiding accidental element mutation.

-----

## 3. Search and placement

1. Type a name, alias or category (for example `tosyl`, `tert butyl`, `silyl`) in the search box, or pick a category. `Enter` selects the first match.
2. Click a group, then click in the 2D editor. A preview follows the mouse, using the editor's standard bond length.
3. Undo a placement with **Ctrl+Z**.

The **Recently used** category lists the last groups you picked. Tick **Save history** to keep that list between sessions (off by default; unticking it erases the stored list). `Esc` clears the search, then closes the palette.

-----

## 4. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: Reaction Sketcher](./Plugin-Reaction-Sketcher) — 2D reaction drawing tools
- [Plugin: OPSIN Name to Structure](./Plugin-OPSIN-Name-to-Structure) — generate full structures from IUPAC names

-----

*This page documents **Group Template v2.0.2**, and was last updated on 2026-12-16. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
