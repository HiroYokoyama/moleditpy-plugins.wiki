# Plugin: Dark Mode Theme

**Dark Mode Theme** applies a dark stylesheet to the MoleditPy interface and makes the built-in bond, ring-template and chain toolbar icons white while the plugin is loaded. It applies itself at start-up; there is no menu entry.

| | |
| :--- | :--- |
| Source | [`plugins/Dark_Mode_Theme`](https://github.com/HiroYokoyama/moleditpy-plugins/tree/main/plugins/Dark_Mode_Theme) in moleditpy-plugins |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | none — applies automatically |
| Extra dependencies | `PySide6-Essentials` (already part of MoleditPy) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Behaviour

- The plugin does not change MoleditPy's settings or write any settings to JSON. The saved 2D and 3D background colours and `icon_foreground` are left as they are.
- Third-party toolbar icons are not recoloured.
- To return to the normal appearance, disable the plugin and restart MoleditPy. Disabling it in a running session does not undo the stylesheet or icon colours, because the host has no plugin-unload callback.

-----

## 2. If the dark background stays after disabling

Some older copies of the plugin saved `background_color: "#2b2b2b"` and `icon_foreground: "#FFFFFF"` in `~/.moleditpy/settings.json`. Updating or disabling the plugin does not clear these, since they cannot be told apart from your own choices. To clear them, do one of the following:

- Use **Settings ▸ Reset All Settings** and restart. This resets every preference, so set your colors again.
- Close MoleditPy, back up `settings.json`, restore the `background_color` you want and remove `icon_foreground`.

-----

## 3. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Settings Saver](./Plugin-Settings-Saver)

-----

*This page documents **Dark Mode Theme v2026.10.30**, and was last updated on 2026-11-26. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
