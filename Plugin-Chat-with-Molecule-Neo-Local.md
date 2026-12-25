# Plugin: Chat with Molecule Neo (Local)

**Chat with Molecule Neo (Local)** connects MoleditPy to an OpenAI-compatible server such as Ollama or LM Studio, so molecular structures need not go to a cloud API. It knows the current molecule and selection, and can edit the structure, calculate descriptors and write calculation inputs through tools that you approve.

| | |
| :--- | :--- |
| Repository | Bundled in [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) (`plugins/Chat_with_Molecule_Neo_Local`) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `Plugin ▸ Chat with Molecule Neo (Local)` |
| Extra dependencies | `openai`, `markdown`; `matplotlib` (optional, for LaTeX equations). Needs an LLM server on this machine or the network. |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Setup

1. Start your LLM server (for example Ollama, or LM Studio with a model loaded).
2. Open `Plugin ▸ Chat with Molecule Neo (Local)`.
3. Enter the **API Base URL** (for example `http://localhost:11434/v1` for Ollama, `http://localhost:1234/v1` for LM Studio). **API Key** is optional for a local server.
4. Click **Fetch model** and choose a model.
5. Click **Save & Reload**.

Settings, including the API key as plain text, are stored in `chat_with_molecule_neo_local.json` next to the plugin file.

### Privacy

A notice above the chat shows where messages go: this machine (localhost or a loopback address), the local network, or an external server.

**Enable PubChem InChIKey resolve** sends the InChIKey of the current molecule to PubChem to find its name. To keep it off, leave the box unchecked and click **Save & Reload** once; until settings have been saved, the InChIKey is still sent. The `load_molecule_by_name` tool sends the name to PubChem in either case.

Answers can be wrong; check them.

-----

## 2. Chatting

The current molecule is sent with your message as SMILES with atom numbers. Selected atoms are included, so requests such as *"brominate here"* apply to the right site.

Press **Enter** to send and **Shift+Enter** for a new line. When the model proposes a tool, choose **Accept** or **Reject** (**Step-by-Step** is offered for a chain of tools). Nothing is changed before you accept.

Molecule names written as links load that structure into the editor. HTTP and HTTPS links open in the browser. LaTeX equations are drawn with `matplotlib`.

**Export Chat History** saves the conversation as Markdown, text or JSON.

-----

## 3. Tools

| Tool | What it does |
| :--- | :--- |
| `apply_transformation` | Changes the structure with a Reaction SMARTS |
| `highlight_substructure` | Highlights atoms that match a SMARTS pattern |
| `set_electronic_state` | Sets charges and multiplicity |
| `calculate_descriptors` | Calculates properties such as MW, LogP, TPSA, H-bond donors and acceptors, rotatable bonds and ring counts |
| `load_molecule` / `load_molecule_by_name` | Loads a structure from SMILES, or looks up a name in PubChem |
| `convert_to_3d` | Converts the structure to 3D |
| `clear_canvas` | Clears the editor |
| `orca_input_generator` / `gaussian_input_generator` | Saves an ORCA or Gaussian input with the current coordinates |
| `save_file` | Saves other text files |

-----

## 4. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: Chat with Molecule Neo (Gemini)](./Plugin-Chat-with-Molecule-Neo-Gemini) — Google Gemini cloud assistant
- [Plugin: Chat with Molecule Neo (ChatGPT)](./Plugin-Chat-with-Molecule-Neo-ChatGPT) — OpenAI ChatGPT cloud assistant
- [Plugin: MCP Server](./Plugin-MCP-Server) — Model Context Protocol endpoint for external agents

-----

*This page documents **Chat with Molecule Neo (Local) v2026.10.22**, and was last updated on 2026-10-24. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
