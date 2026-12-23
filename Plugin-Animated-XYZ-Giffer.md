# Plugin: Animated XYZ Giffer

**Animated XYZ Giffer** provides multi-frame trajectory playback and animated GIF export for multi-structure XYZ files (such as molecular dynamics simulations, IRC paths, or conformational relaxation trajectories).

> [!WARNING]
> **Upgrade to v2026.12.23 if you used v2026.10.31 or earlier.** Earlier versions drew atoms with labels such as `CL`, `FE`, `C1` or `6` as carbon without a message, and could give ions wrong bonds and formal charges. The wrong molecule was also put in the main window. Make GIFs and structures from such files again.

| | |
| :--- | :--- |
| Repository | Bundled in [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) (`plugins/Animated_XYZ_Giffer`) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `File ▸ Animated XYZ Giffer...` |
| Extra dependencies | `pillow` (optional, required for saving animated GIFs; playback works without it) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Features & Playback Controls

- **Multi-frame XYZ loading**: Reads concatenated `.xyz` or `.extxyz` files containing consecutive coordinate frames and comment lines.
- **Playback panel**:
  - **Frame navigation**: Slider and step buttons (`<<`, `>>`) to jump to any frame or step one-by-one.
  - **Real-time playback**: Play / pause toggle with configurable speed (1 to 60 FPS).
  - **Looping**: Optional continuous looping for presentation and inspection.
  - **Comment metadata**: Displays frame titles, energies, or comments parsed directly from the XYZ header line.
- **Dynamic bond recalculation**:
  - **Dynamic Bonds mode**: Uses RDKit distance thresholds to re-detect bonds on every frame, perfect for chemical reactions, bond breaking, or isomerization trajectories. **Charge** is the total charge used to find double and aromatic bonds; if none fit, single bonds are drawn and the player says so. Labels that name no element are shown as dummy atoms (`*`) and listed (2026.12.23).
  - **Static topology mode**: Retains initial connectivity while updating 3D atomic coordinates.
- **Animated GIF export**:
  - Exports the trajectory directly to an optimized `.gif` animation using Pillow.
  - Configurable FPS, resolution scaling, and loop counts.

-----

## 2. Typical Workflow

1. Open `File ▸ Animated XYZ Giffer...` (or load an XYZ file in MoleditPy and launch the tool).
2. Click **Load XYZ** if loading a separate trajectory file.
3. Adjust the **FPS** spinner and toggle **Dynamic Bonds** depending on whether chemical connectivity changes over time.
4. Click **Play** to preview the trajectory in MoleditPy's 3D viewport.
5. Click **Save GIF** to export an animated GIF file for slides or publications.

-----

## Usage notes

XYZ trajectories play one frame at a time in the 3D viewer. The player asks before it replaces the molecule of the main window. A GIF stores its speed in steps of 1/100 s, up to 50 FPS; the real speed is shown (2026.12.24).

-----

## 3. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: Rotation Giffer](./Plugin-Rotation-Giffer) — export 360-degree rotation animations as GIF
- [Plugin: XYZ Editor](./Plugin-XYZ-Editor) — inspect and edit raw XYZ geometry
- [Plugin: High Resolution Imager](./Plugin-High-Resolution-Imager) — capture still high-res images

-----

*This page documents **Animated XYZ Giffer v2026.12.24**, and was last updated on 2026-12-24. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
