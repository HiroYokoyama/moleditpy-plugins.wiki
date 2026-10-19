# Plugin: Advanced Rendering

**Advanced Rendering** unlocks high-end graphics capabilities in MoleditPy's 3D PyVista viewer, incorporating Physically Based Rendering (PBR), Screen Space Ambient Occlusion (SSAO), Eye-Dome Lighting (EDL), depth peeling, and custom scene lighting.

| | |
| :--- | :--- |
| Repository | Bundled in [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) (`plugins/Advanced_Rendering`) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9, <3.15` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `Settings ▸ Advanced Graphics Settings` (and selectable 3D rendering styles) |
| Extra dependencies | None (uses PyVista, PySide6, NumPy from the MoleditPy environment) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Graphical effects and post-processing

The plugin integrates modern VTK post-processing passes:
- **Physically Based Rendering (PBR)**: Realistic metallic sheens, surface roughness, and environment reflections on atom spheres and bond cylinders.
- **Screen Space Ambient Occlusion (SSAO)**: Generates soft contact shadows between touching atoms, crevices, and deep pockets, creating immediate volumetric depth.
- **Eye-Dome Lighting (EDL)**: Non-photorealistic edge shading that emphasizes fine contours and geometric silhouettes.
- **Depth Peeling**: Resolves transparency artifacts for overlapping transparent surfaces.
- **Anti-Aliasing**: Multi-Sample Anti-Aliasing (MSAA) and Fast Approximate Anti-Aliasing (FXAA).

-----

## 2. Lighting and environment settings

- **Multi-light setups**: Configure key lights, fill lights, and rim lights with customizable color temperatures and intensity.
- **Shadow mapping**: Toggle realistic directional shadow projections on the floor or between molecular fragments.
- **Floor grid and reflections**: Optional ground reflection planes for presentation rendering.

-----

## 3. Presets and performance tuning

- Selectable graphics quality presets (Low, Medium, High, Ultra) allow balancing visual fidelity against interactive frame rates on integrated GPUs.
- Quick access via the 3D style dropdown on the main toolbar.

-----

## 4. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: High Resolution Imager](./Plugin-High-Resolution-Imager) — export high-resolution screenshots
- [Plugin: Blender Export Pro](./Plugin-Blender-Export-Pro) — stylized raytraced rendering in Blender

-----

*This page documents **Advanced Rendering v2026.10.19**, and was last updated on 2026-10-19. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
