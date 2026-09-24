# Plugin: MCP Server

**MCP Server** exposes MoleditPy as a live [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) server, enabling AI coding assistants and LLM agents (such as Claude Desktop, Claude Code, Google Antigravity, Cursor, Windsurf, VS Code Copilot) to inspect, query, and manipulate molecular structures in real time.

| | |
| :--- | :--- |
| Repository | [`moleditpy-mcp_server`](https://github.com/HiroYokoyama/moleditpy-mcp_server) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9, <3.15` |
| Menu location | `Plugins ▸ MCP Server ▸ Start Server` / `▸ Stop Server` / `▸ Status & Settings...` |
| Extra dependencies | None (standard-library HTTP JSON-RPC server) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Overview and architecture

The Model Context Protocol (MCP) provides an open standard for connecting AI models to local software environments. With MCP Server active:
- Runs as a lightweight local HTTP server (MCP Streamable HTTP, JSON-RPC over POST) at `http://127.0.0.1:7891/mcp`, speaking both the `initialize`-handshake protocol and the stateless MCP 2026-07-28 protocol.
- Any MCP-compatible AI assistant can connect to MoleditPy without requiring custom client plugins.
- Listens on localhost only, and refuses requests made from a web page (a non-local `Origin`, or a DNS-rebinding `Host`), so a site open in your browser cannot drive MoleditPy.

-----

## 2. Capabilities and AI tools exposed

AI assistants connecting to the server gain access to 51 structured tools:

### Molecular inspection
- `get_current_molecule`: SMILES, molecular formula, molecular weight, atom and bond counts, and whether 3D coordinates exist.
- `get_molecule_xyz`, `get_atom_properties`, `get_bond_info`: Geometry as an XYZ block, per-atom properties, and the full bond table.
- `get_selected_atoms`: Indices and elements of the atoms the user has selected in the 2D editor.
- `get_mapped_smiles`, `substructure_search`, `get_molecule_descriptors`, `compute_partial_charges`: Atom-mapped SMILES for targeting, SMARTS matches, RDKit's standard descriptor set, and Gasteiger charges.
- `get_molecule_image`: Render the 2D canvas or the 3D viewer and return it as a real image the assistant can look at, not text.

### Molecular manipulation
- `load_molecule_by_name`: Query PubChem online (e.g. "Load ibuprofen") and render the structure directly onto the canvas.
- `load_molecule_from_smiles`, `load_from_mol_block`, `show_xyz_in_viewer`: Load structures from SMILES, a MOL/SDF block, or an XYZ block.
- `apply_reaction_smarts`, `add_hydrogens`, `remove_hydrogens`, `set_atom_charge`, `delete_atoms`: Edit the current molecule directly; each re-sanitizes and rejects a result that is not a valid structure.
- `trigger_3d_conversion`: Generate 3D coordinates (ETKDG embedding + force-field optimization).
- `optimize_geometry`: Refine the **existing** 3D conformer with MMFF94 or UFF.
- `run_python`: Execute Python / RDKit code on MoleditPy's main thread with full access to the plugin context (`ctx`).
- `clear_canvas`, `check_chemistry`, `refresh_ui`: Clear the editor, run the valence check, and resync the UI after direct edits.

### 3D visualization and camera
- `set_cpk_color_override` / `set_bond_color_override`: Color-code specific atoms or bonds in the 3D viewer; the override survives redraws, and `reset_cpk_color_override` clears it.
- `reset_3d_camera`, `fit_2d_view`, `refresh_3d_view`, `enter_3d_mode` / `exit_3d_mode`: Frame the molecule and switch between the 2D editor and the 3D viewer.

### Files and input generation
- `write_file_with_xyz_block`: The preferred way to write a quantum-chemistry input file (ORCA, Gaussian, GAMESS, xTB, ...): the coordinate block comes straight from the live molecule between your header and footer, so coordinates are never retyped.
- `write_text_file`, `read_text_file`, `list_directory`, `delete_file`: Plain file access.
- `get_file_io_config` / `set_file_io_config`: The base folder and extension allowlist every file tool is confined to. With no base folder set, the file tools are disabled.
- `find_files`, `grep_files`: Search by file name or by content in that base folder, the installed MoleditPy source, or the user's plugin folder.

### Plugin authoring and discovery
- `get_plugin_dev_manual`, `list_app_source_tree`, `get_app_source`: Read the plugin development manual and the installed MoleditPy source.
- `get_plugin_dir`, `reload_plugins`: Write a plugin into the plugin folder and load it without restarting.
- `list_available_plugins`, `open_plugin_installer`: Search the official plugin registry and open the Plugin Installer for the user.
- `get_app_info`: MoleditPy and MCP Server versions.

### Safety and Undo integration
- The molecule-editing tools push an entry to MoleditPy's native Undo stack, so the user can revert an AI edit with **Ctrl+Z**; `push_undo_checkpoint` records one on demand (for example after `run_python`).
- File tools never leave the configured base folder, refuse to overwrite without `overwrite=true`, and `delete_file` requires `confirm=true`.

-----

## 3. Connecting AI clients

Add the following to your AI tool's MCP configuration file (e.g. `claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "moleditpy": {
      "type": "streamable-http",
      "url": "http://127.0.0.1:7891/mcp"
    }
  }
}
```

Start the server from `Plugins ▸ MCP Server ▸ Start Server`, or enable auto-start on launch via `Plugins ▸ MCP Server ▸ Status & Settings...`, which also shows ready-to-copy snippets for Claude Code, Cursor, Windsurf, Zed, VS Code, Codex CLI and Antigravity.

-----

## 4. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: Job Manager](./Plugin-Job-Manager) — cluster calculation submission with its own local REST API
- [Plugin: Python Console](./Plugin-Python-Console) — interactive in-app Python interpreter

-----

*This page documents **MCP Server v1.6.3**, and was last updated on 2026-09-24. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
