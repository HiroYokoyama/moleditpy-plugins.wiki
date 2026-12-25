# Plugin: Rotation Giffer

**Rotation Giffer** saves an animated GIF of the 3D view in which the camera turns around the molecule.

| | |
| :--- | :--- |
| Repository | [`moleditpy_rotation_giffer`](https://github.com/HiroYokoyama/moleditpy_rotation_giffer) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `File ▸ Export ▸ Generate Rotation GIF...` |
| Extra dependencies | `Pillow` (required to write the GIF; normally installed with PyVista) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Making a GIF

Choose `File ▸ Export ▸ Generate Rotation GIF...` (also in the **Export 3D** button's menu), set the options and click **Generate GIF**. Only the camera moves; the molecule is not changed. The camera returns to where it was. The picture has the size of the 3D view. **Cancel** stops a run without writing a file.

-----

## 2. Options

| Option | Default | Notes |
| :--- | :--- | :--- |
| Rotation Axis | Z Axis (Global) | Global X, Y, Z, or view axes: Roll, Elevation (pitch), Azimuth (yaw) |
| Inverse Rotation | off | Reverses the direction |
| Total Rotation | 360° | 10 to 3600°. A multiple of 360° loops without a jump |
| Total Frames | 36 | 5 to 360. More frames are smoother and make a larger file |
| Speed | 5 FPS | 1 to 50 FPS, rounded to the nearest speed a GIF can store (steps of 1/100 s) |
| Transparent Background | on | |
| High Quality Colors & Anti-Aliasing | on | Smooths edges by rendering larger, and builds a better color palette |

-----

## 3. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: Auto Rotator](./Plugin-Auto-Rotator) — live continuous on-screen rotation
- [Plugin: Animated XYZ Giffer](./Plugin-Animated-XYZ-Giffer) — export multi-frame trajectory animations
- [Plugin: High Resolution Imager](./Plugin-High-Resolution-Imager) — export ultra-high-resolution static 3D figures

-----

*This page documents **Rotation Giffer v2.0.2**, and was last updated on 2026-12-24. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
