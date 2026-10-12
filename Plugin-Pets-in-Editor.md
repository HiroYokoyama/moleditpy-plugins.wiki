# Pets in Editor

[日本語](./Plugin-Pets-in-Editor-JP) · [Official Plugins](./Official-Plugins)

An animated pet overlay for MoleditPy 4.x. It covers the application window, is transparent to mouse input, and does not modify molecular data.

## Installation and controls

Install the release ZIP through MoleditPy's Plugin Manager, or copy the `pets_in_editor` folder into `~/.moleditpy/plugins/`, then restart or reload plugins. No additional Python dependencies or Codex installation are required.

All commands are under **Plugins ▸ Pets in Editor**:

| Command | Action |
| :--- | :--- |
| Toggle Pet Visibility | Show or hide the overlay. |
| Import Pet | Import a pet manifest and sprite sheet. |
| Settings | Select the pet and change visibility, size, movement speed and activity, with an animated preview and Reset. Save applies changes; Cancel keeps current settings. |

There is no toolbar button. Activity choices are Lazy, Normal and Energetic; movement speed zero keeps the pet stationary with its idle animation. Changing size, speed or activity preserves its position. Plugin reloads close the registered overlay so they do not create duplicate pets.

## Importing a pet

Select either `pet.json` with its referenced sprite sheet beside it, or a ZIP containing one `pet.json` and its sheet. Imported assets are copied to `~/.moleditpy/pets/<id>/`. The plugin does not search another application's pet directory.

PNG and WebP sheets are supported:

| Layout | Dimensions | Cells |
| :--- | :--- | :--- |
| Standard | 1536 × 1872 | 8 × 9; each cell 192 × 208 |
| `spriteVersionNumber: 2` | 1536 × 2288 | 8 × 11; each cell 192 × 208 |

Optional manifest `frame` and `animations` data are supported. Version 2 look-direction rows 9–10 are accepted, but the plugin does not currently drive those poses.

## Animation and settings

The pet stays inside the editor bounds and pauses when the window is hidden or minimized. During built-in 2D-to-3D conversion or optimization it waits; dragging 3D atoms or groups uses the review animation. Hovering over it triggers a jump without intercepting clicks. Explicit calculation errors trigger failed, completion messages trigger waving, and cancellation briefly returns to idle. These animations are visual feedback; use the calculation's own result dialog to assess its outcome.

Personal settings live in `pets_in_editor/settings.json` inside the plugin directory and are excluded from release ZIPs. The overlay is a transparent Qt tool window associated with MoleditPy; behavior above native OpenGL/VTK surfaces can vary with the desktop window manager, particularly Linux/Wayland.

## References

- [Source and README](https://github.com/HiroYokoyama/moleditpy_pets_in_editor)
- [Release downloads](https://github.com/HiroYokoyama/moleditpy_pets_in_editor/releases)
- [Installing and managing plugins](https://github.com/HiroYokoyama/python_molecular_editor/wiki/Using-Plugins)

-----

*This page documents **Pets in Editor v0.3.1**, and was last updated on 2026-10-12. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
