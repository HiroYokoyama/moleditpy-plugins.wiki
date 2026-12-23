# Plugin: Rotation Giffer

**Rotation Giffer** exports smooth, high-quality rotating animated GIFs of 3D molecular structures, using camera orbiting, antialiased super-sampling, adaptive color palettes, and optional transparent backgrounds.

| | |
| :--- | :--- |
| Repository | [`moleditpy_rotation_giffer`](https://github.com/HiroYokoyama/moleditpy_rotation_giffer) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `File ▸ Export ▸ Generate Rotation GIF...` |
| Extra dependencies | `Pillow` (strongly recommended for transparent masking and color quantization) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Camera orbital rendering and looping

Like Auto Rotator, Rotation Giffer mathematically orbits the **camera** around the molecule rather than modifying molecular coordinates:
- **Flawless looping**: 360-degree rotations loop continuously without jumping or stuttering.
- **Consistent lighting**: Molecular surfaces remain uniformly lit throughout the full orbital path.

-----

## 2. Granular animation parameters

- **Rotation axes**: Orbit around absolute Global axes ($X, Y, Z$) or relative View axes (Roll, Pitch/Elevation, Yaw/Azimuth).
- **Direction**: Toggle forward or reverse orbital direction.
- **Total rotation angle**: Adjustable from $10^\circ$ to $3600^\circ$ (multiple full rotations).
- **Frame count and framerate**: Customize total frame count (e.g. 36, 72, 120 frames) and playback FPS (frames per second) to balance file size against fluid motion. The FPS setting applies to every GIF (2.0.1).
- **Resolution**: Independent width and height controls.

-----

## 3. Image quality and transparency

- **Super Sample Anti-Aliasing (SSAA)**: Renders frames internally at higher resolution before downsampling, eliminating jagged edges on bonds and atom spheres.
- **Adaptive color quantization**: Employs optimized 256-color palette quantization to eliminate banding artifacts common in standard GIF encoders.
- **Transparent backgrounds**: Generates masked GIFs with true transparency, allowing seamless embedding into slides, websites, or publications.

-----

## 4. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: Auto Rotator](./Plugin-Auto-Rotator) — live continuous on-screen rotation
- [Plugin: Animated XYZ Giffer](./Plugin-Animated-XYZ-Giffer) — export multi-frame trajectory animations
- [Plugin: High Resolution Imager](./Plugin-High-Resolution-Imager) — export ultra-high-resolution static 3D figures

-----

*This page documents **Rotation Giffer v2.0.1**, and was last updated on 2026-12-23. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
