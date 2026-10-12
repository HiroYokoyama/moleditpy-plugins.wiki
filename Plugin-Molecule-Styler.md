# Plugin: Molecule Styler

**Molecule Styler** adds a dock panel to the right of the MoleditPy window that lists every disconnected molecule in the 3D scene and lets you give each molecule, or each individual atom, its own display style: CPK, Custom CPK, Ball & Stick, Stick, Wireframe or Hidden.

| | |
| :--- | :--- |
| Repository | [`moleditpy_molecule_styler`](https://github.com/HiroYokoyama/moleditpy_molecule_styler) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9, <3.15` |
| Menu location | `View ▸ Molecule Styler Panel`, and the **Molecule Styler** entry of the 3D Style selector |
| Extra dependencies | None (uses PyVista, PyQt6, NumPy from the MoleditPy environment) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. The panel

Open it from `View ▸ Molecule Styler Panel`, or simply choose **Molecule Styler** in the 3D Style selector — the panel opens by itself when the style is selected and never opens a second copy.

- Each disconnected molecule is one row (`Molecule 1  C2H4O2`) with a style combo box.
- Expand a molecule to style single atoms. Atoms are listed by the host's unique, 0-based atom id (`C  (id 0)`).
- A molecule row shows `(mixed)` when its atoms do not share one style.
- **All + Apply** sets every atom at once, **Reset styles** returns everything to Ball & Stick, **Refresh** rebuilds the list.

-----

## 2. Styles and bonds

| Style | Atoms | Bonds |
| :--- | :--- | :--- |
| CPK | van der Waals spheres | hidden inside the spheres |
| Custom CPK | 10–300% of the VDW radius (Size %) | thin sticks where shrunken spheres leave a gap |
| Ball & Stick | small spheres | cylinders (uniform grey between two Ball & Stick atoms) |
| Stick | spheres as thick as the bond | thick cylinders in the atom colours |
| Wireframe | none | thin lines in the atom colours |
| Hidden | none | none |

A bond is hidden if either end atom is Hidden. Between two atoms of different styles it takes the thinner of the two bond radii. Double and triple bonds are drawn as two or three parallel cylinders. Radii, resolutions, bond colour and lighting follow your normal MoleditPy settings, and colours set by other plugins (for example Atom Colorizer) are respected.

New molecules start at Ball & Stick: when a different molecule replaces the current one, the styles are cleared.

-----

## 3. Selecting rows highlights atoms

Selecting a molecule or atom row marks its atoms in the 3D view with a yellow translucent shell, the same look as the 3D Edit selection. The highlight is redrawn after every render. Clicking empty panel space or **Unselect** clears the selection and the highlight.

-----

## 4. Saving

Styles are stored in the project file against each atom's unique id, so they stay on the same atoms when the molecule is re-embedded or the project is reopened. When a project with styles (or with this style active) is opened, MoleditPy switches to **Molecule Styler** automatically and the 3D Style selector shows it as selected. File ▸ New clears the styles.

-----

## 5. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: Atom Colorizer](./Plugin-Atom-Colorizer) — per-atom colours
- [Plugin: Bond Colorizer](./Plugin-Bond-Colorizer) — per-bond colours
- [Plugin: Advanced Rendering](./Plugin-Advanced-Rendering) — PBR, shadows and other 3D styles

-----

## Current behavior and data handling

**Custom CPK** adds a per-molecule/per-atom **Size %** value, from 10–300% of the van der Waals radius (100% = CPK). Where smaller spheres leave a gap, a thin stick connects the atoms. Clicking empty panel space clears the selection; the selection shell is more transparent. Reloading deduplicates the panel on the main window and stops stale watchers.

-----

*This page documents **Molecule Styler v0.5.1**, and was last updated on 2026-10-12. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
