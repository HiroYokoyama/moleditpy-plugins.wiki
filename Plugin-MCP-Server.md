# Plugin: MCP Server

**MCP Server** exposes MoleditPy as a live [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) server, enabling AI coding assistants and LLM agents (such as Claude Desktop, Claude Code, Google Antigravity, Cursor, Windsurf, VS Code Copilot) to inspect, query, and manipulate molecular structures in real time.

| | |
| :--- | :--- |
| Repository | [`moleditpy-mcp_server`](https://github.com/HiroYokoyama/moleditpy-mcp_server) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9, <3.15` |
| Menu location | `Plugins ▸ MCP Server ▸ Start Server` / `▸ Stop Server` / `▸ Status...` |
| Extra dependencies | None (standard library JSON-RPC / SSE server) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Overview and architecture

The Model Context Protocol (MCP) provides an open standard for connecting AI models to local software environments. With MCP Server active:
- Runs as a lightweight local HTTP / SSE (Server-Sent Events) daemon on `http://127.0.0.1:7891`.
- Any MCP-compatible AI assistant can connect to MoleditPy without requiring custom client plugins.
- Operates safely on localhost only, rejecting remote connections.

-----

## 2. Capabilities and AI tools exposed

AI assistants connecting to the server gain access to structured tools:

### Molecular inspection and discovery
- `get_current_molecule`: Retrieve SMILES, molecular formula, molecular weight, atom count, bond table, and 3D Cartesian coordinates.
- `get_selected_atoms`: Retrieve indices and elements of atoms currently selected by the user.
- `find_files`: Locate chemistry files (`.mol`, `.xyz`, `.cif`, `.inp`, `.out`) across the workspace.

### Molecular manipulation
- `load_molecule_by_name`: Query PubChem online (e.g. "Load ibuprofen") and render the structure directly onto the canvas.
- `load_file`: Open local geometry files into the editor.
- `run_python`: Execute Python / RDKit code snippets with full access to the active `rdkit.Chem.Mol` object.
- `convert_2d_to_3d`: Trigger force-field embedding and geometry optimization.

### 3D visualization and camera
- `highlight_atoms`: Visually color-code specific atoms or substructures in the 3D viewer.
- `fit_camera`: Center and adjust the camera to frame the molecule or active selection.

### Safety and Undo integration
- Every state-modifying action pushes an entry to MoleditPy's native Undo stack, allowing the user to revert any AI modification with **Ctrl+Z**.

-----

## 3. Connecting AI clients

Add the following to your AI tool's MCP configuration file (e.g. `claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "moleditpy": {
      "url": "http://127.0.0.1:7891/sse"
    }
  }
}
```

Start the server from `Plugins ▸ MCP Server ▸ Start Server`, or enable auto-start on launch via `Plugins ▸ MCP Server ▸ Status...`.

-----

## 4. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: Job Manager](./Plugin-Job-Manager) — cluster calculation submission with its own local REST API
- [Plugin: Python Console](./Plugin-Python-Console) — interactive in-app Python interpreter

-----

*This page documents **MCP Server v1.5.3**, and was last updated on 2026-09-05. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
