# Plugin: Blender Export Pro

**Blender Export Pro** generates stylized, artistically deformed 3D scenes for [Blender](https://www.blender.org/) by writing standalone Blender Python (`bpy`) scripts, supported by 36 bundled presets and a real-time live preview style within MoleditPy.

> [!WARNING]
> **Upgrade to v2.0.3 if you used v2.0.2 or earlier.** Export these again: `.glb` and `.usda` models with a metallic, glass or glowing material (the material was missing) and scripts, whose colors were too pale; scripts of selected atoms with index labels (the numbers were wrong); and exports made after atoms were deleted while sizes, colors or hiding were set for single atoms, bonds or rings. Distances and angles measured in the styled preview after an optimization used the old coordinates. Pictures look different from before: colors are stronger, and the light grows with the size of the molecule.
>
> **Upgrade to v2.0.2 if you used v2.0.1 or earlier.** Earlier versions wrote double, triple and aromatic bonds as single ones in `.glb` and `.usda` files, dropped or spread per-atom colors in the Blender script, and could overwrite a project's stored style with the values of the previous one when the panel had been open. Export such models and scripts again; an overwritten style has to be set and saved again.

| | |
| :--- | :--- |
| Repository | [`moleditpy_blender-export-pro`](https://github.com/HiroYokoyama/moleditpy_blender-export-pro) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `Extensions ▸ Blender Export Pro...` (and 3D style `Blender Export Pro (Preview)`) |
| Extra dependencies | None (Blender does not even need to be installed on the machine running MoleditPy) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Script generation without Blender runtime dependency

The plugin creates a self-contained Python script using Blender's Python API (`bpy`):
- **No `bpy` import needed in MoleditPy**: The exporter operates purely through template generation, so you do not need Blender installed on the workstation running MoleditPy.
- **Run anywhere**: Take the generated `.py` file to any machine with Blender and run `blender --background --python render.py` or paste it into Blender's Scripting workspace.

-----

## 2. 36 bundled aesthetic presets

Choose from 36 production presets spanning scientific, artistic, and whimsical aesthetics:
- **Scientific**: Classic Ball-and-Stick (with dual-split bond colors), Space-Filling CPK, Wire Model, Gradient Bonds.
- **Artistic & Graphic**: Toon Comic, Cute Cartoon, Chalkboard Sketch, Paper Origami, Low-Poly Toy.
- **Materials**: Glass Sculpture, Ice Crystal, Claymation, Velvet Plush, Wax Crayon, Ceramic Figurine, Gummy Candy, Soap Bubble.
- **Specialty & Lighting**: Neon Glow, Chrome Showroom, Gold Jewelry, Copper Steampunk, Holographic Display, Disco Party, Lava Lamp.
- **Ring representations**: Aromatic Plates, Stained Glass Rings, Hexagon Outlines, Glass Plate Rings.

-----

## 3. Configuration panels

The dialog organizes fine-grained scene controls across dedicated tabs:
- **Presets**: Browse, preview, and load presets, or save custom configurations as JSON. Loading a preset resets all look settings, so nothing of the one before stays (2.1.0).
- **Atoms**: Radii scaling, subdivisions, vertex beveling, and organic shape deformations. Settings for single atoms, bonds and rings belong to the molecule they were made for, and are not used while its atoms have changed (2.0.3).
- **Bonds**: Cylinder thickness, dual-tone coloring, tapering, and curved spline options. Multiple bonds are drawn with two or three lines in `.glb` and `.usda` files too (2.0.2); untick **Render double/triple bonds** for single cylinders.
- **Deformation**: Random jiggle, lattice squash/stretch, hand-drawn wiggles, and mesh noise.
- **Material**: Principled BSDF shaders, roughness, metallic, subsurface scattering (SSS), transmission/glass, emission, and toon outlines. `.glb` files carry the material too; the status bar names what a file format cannot hold (2.0.3).
- **Scene & Export**: Camera focal length, multi-light studio setups, HDRI environment lighting, render engine selection (Eevee / Cycles), and output resolution.

-----

## 4. Live in-app preview

The plugin registers a custom 3D rendering style named **Blender Export Pro (Preview)** in MoleditPy's 3D viewer. You can inspect atom scaling, bond splitting, and ring plate geometry directly in PyVista before generating the Blender script. From 2.1.0 it also shows roughness, bend, twist, subdivision and the background; the ground plane, HDRI images and melted metaballs are not shown.

-----

## 5. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: Blender Export](./Plugin-Blender-Export) — standard ball-and-stick Blender exporter
- [Plugin: POV-Ray Export](./Plugin-POV-Ray-Export) — raytracing export for POV-Ray
- [Plugin: High Resolution Imager](./Plugin-High-Resolution-Imager) — direct viewport rendering

-----

*This page documents **Blender Export Pro v2.1.0**, and was last updated on 2026-12-24. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
