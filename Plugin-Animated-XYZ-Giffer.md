# Plugin: Animated XYZ Giffer

**Animated XYZ Giffer** provides multi-frame trajectory playback and animated GIF export for multi-structure XYZ files (such as molecular dynamics simulations, IRC paths, or conformational relaxation trajectories).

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

## 1. Loading a trajectory

Open `File ▸ Animated XYZ Giffer...`. If the file open in the main window is `.xyz` or `.extxyz`, it is loaded at once. Otherwise click **Load XYZ**.

A file holds frames one after another: an atom count, a comment line, then the atom lines. The files can be up to 256 MiB. The player shows frames in the main 3D view, one at a time. It asks before it replaces the molecule of the main window. When you close the player, the shown frame stays.

-----

## 2. Playback

- The slider and the `<<` / `>>` buttons move between frames. **Play** / **Pause** runs the animation.
- **FPS**: 1 to 60 (10 by default). **Loop Animation** is on by default.
- The comment line of each frame, such as an energy, is shown under the frame number.

-----

## 3. Bonds

- **Dynamic Bonds** (on by default) finds the bonds again in every frame. Use it for reactions and isomerizations.
- With it off, the bonds of the first frame are kept.
- **Charge** is the total charge used to find double and aromatic bonds. If no bond orders fit, single bonds are drawn and the player says so.
- Labels that name no element are shown as dummy atoms (`*`) and listed.

-----

## 4. Saving a GIF

Click **Save GIF**. Set **FPS**, **Transparent Background** and **Loop Animation**, then choose the file. The picture has the size of the 3D view. A GIF stores its speed in steps of 1/100 s, up to 50 FPS; the dialog shows the real speed. Saving needs Pillow; without it the button is disabled.

-----

## 5. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: Rotation Giffer](./Plugin-Rotation-Giffer) — export 360-degree rotation animations as GIF
- [Plugin: XYZ Editor](./Plugin-XYZ-Editor) — inspect and edit raw XYZ geometry
- [Plugin: High Resolution Imager](./Plugin-High-Resolution-Imager) — capture still high-res images

-----

*This page documents **Animated XYZ Giffer v2026.12.24**, and was last updated on 2026-12-24. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
