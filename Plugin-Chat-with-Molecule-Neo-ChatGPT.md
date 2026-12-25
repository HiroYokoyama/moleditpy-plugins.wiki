# Plugin: Chat with Molecule Neo (ChatGPT)

**Chat with Molecule Neo (ChatGPT)** is a chat assistant for OpenAI ChatGPT inside MoleditPy. It knows the current molecule and selection, and can edit the structure, calculate descriptors and write calculation inputs through tools that you approve.

| | |
| :--- | :--- |
| Repository | Bundled in [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) (`plugins/Chat_with_Molecule_Neo_ChatGPT`) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `Plugin ▸ Chat with Molecule Neo (ChatGPT)` |
| Extra dependencies | `openai`, `markdown`; `matplotlib` (optional, for LaTeX equations) |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Setup

1. Open `Plugin ▸ Chat with Molecule Neo (ChatGPT)`.
2. Enter an OpenAI API key in **API Key** at the top of the window (**Get API Key** opens the page).
3. Choose a model (default `gpt-4o`; **Fetch Models** lists the `gpt` models your key can use, and you can also type a name).
4. Click **Save & Reload**.

The key is stored as plain text in `chat_with_molecule_neo_chatGPT.json` next to the plugin file. Messages and molecule data go to OpenAI, so do not include confidential information. The InChIKey of the current molecule is also sent to PubChem to find its name. Answers can be wrong; check them.

-----

## 2. Chatting

The current molecule is sent with your message as SMILES with atom numbers. Selected atoms are included, so requests such as *"brominate here"* apply to the right site.

Press **Enter** to send and **Shift+Enter** for a new line. When ChatGPT proposes a tool, choose **Accept** or **Reject** (**Step-by-Step** is offered for a chain of tools). Nothing is changed before you accept.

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
- [Plugin: Chat with Molecule Neo (Gemini)](./Plugin-Chat-with-Molecule-Neo-Gemini) — Google Gemini variant
- [Plugin: Chat with Molecule Neo (Local)](./Plugin-Chat-with-Molecule-Neo-Local) — local LLM variant
- [Plugin: MCP Server](./Plugin-MCP-Server) — external Model Context Protocol server

-----

*This page documents **Chat with Molecule Neo (ChatGPT) v2026.10.22**, and was last updated on 2026-10-24. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
