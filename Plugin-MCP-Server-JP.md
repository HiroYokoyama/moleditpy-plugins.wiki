# プラグイン: MCP Server

**MCP Server** は、MoleditPy を [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) サーバーとして稼働させ、AI アシスタントや LLM エージェント（Claude Desktop, Claude Code, Google Antigravity, Cursor, Windsurf, VS Code Copilot など）から分子構造の参照・編集・解析をリアルタイムに行えるようにするプラグインです。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-mcp_server`](https://github.com/HiroYokoyama/moleditpy-mcp_server) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応Python | `>=3.9, <3.15` |
| メニュー位置 | `Plugins ▸ MCP Server ▸ Start Server` / `▸ Stop Server` / `▸ Status & Settings...` |
| 追加依存関係 | なし（Python 標準ライブラリによる軽量 HTTP JSON-RPC サーバー） |

全カタログは [Official Plugins (JP)](./Official-Plugins-JP) を参照してください。

-----

## 1. 概要とアーキテクチャ

Model Context Protocol (MCP) は、AI モデルをローカルの開発環境やツールと安全に接続するためのオープン標準プロトコルです：
- `http://127.0.0.1:7891/mcp` で軽量な HTTP サーバー（MCP Streamable HTTP、POST による JSON-RPC）として常駐。`initialize` ハンドシェイク方式と、ステートレスな MCP 2026-07-28 方式の両方に対応。
- MCP に対応した各種 AI クライアントから、追加の専用プラグインなしで MoleditPy を直接制御可能。
- ローカルホスト（127.0.0.1）にのみバインドし、さらに Web ページからのリクエスト（ローカル以外の `Origin`、DNS リバインディングによる `Host`）を拒否するため、ブラウザで開いたサイトから MoleditPy を操作されることはありません。

-----

## 2. AI に提供される主なツール（Capabilities）

接続した AI アシスタントは、以下の構造化ツール群を実行できます：

### 分子の照会と探索
- `get_current_molecule`: 現在の分子の SMILES、組成式、分子量、原子・結合テーブル、3D 直交座標を取得。
- `get_molecule_xyz`, `get_atom_properties`, `get_bond_info`: XYZ ブロック、原子ごとのプロパティ、結合テーブルを取得。
- `get_selected_atoms`: ユーザーが選択中の原子番号と元素種を取得。
- `get_mapped_smiles`, `substructure_search`, `get_molecule_descriptors`, `compute_partial_charges`: 原子番号付き SMILES、SMARTS 一致、RDKit 標準の記述子一式、Gasteiger 電荷。
- `get_molecule_image`: 2D キャンバスまたは 3D ビューアを画像（PNG）として返し、AI が実際に「見る」ことができます。
- `find_files`, `grep_files`, `read_text_file`, `list_directory`: ワークスペース内の化学ファイル（`.mol`, `.xyz`, `.cif`, `.inp`, `.out` など）の検索と読み取り。

### 分子構造の編集
- `load_molecule_by_name`: PubChem をオンライン検索（例: 「イブプロフェンを読み込んで」）し、即座にキャンバスへ展開。
- `load_molecule_from_smiles`, `load_from_mol_block`, `show_xyz_in_viewer`: SMILES・MOL/SDF ブロック・XYZ ブロックからの読み込み。
- `apply_reaction_smarts`, `add_hydrogens`, `remove_hydrogens`, `set_atom_charge`, `delete_atoms`: 現在の分子を直接編集。いずれも再サニタイズを行い、不正な構造になる場合は変更を拒否します。
- `run_python`: RDKit の `rdkit.Chem.Mol` オブジェクトに対して任意の Python / RDKit スクリプトを実行。
- `trigger_3d_conversion`: 力場による立体構造生成と 3D 最適化を実行。
- `optimize_geometry`: 既存の 3D 配座を MMFF94 / UFF で再最適化。

### 3D 可視化とカメラ制御
- `set_cpk_color_override` / `set_bond_color_override`: 3D ビューア上で特定の原子・結合を着色。再描画後も保持され、`reset_cpk_color_override` で解除できます。
- `reset_3d_camera`, `fit_2d_view`, `refresh_3d_view`, `enter_3d_mode` / `exit_3d_mode`: 表示範囲の調整と 2D/3D モードの切り替え。

### 安全性と Undo 統合
- AI によるすべての分子変更操作は、MoleditPy 本体の Undo スタックに自動登録されます。AI の提案や修正が意図と異なった場合でも、**Ctrl+Z** でいつでも安全に元に戻せます。

-----

## 3. 各種 AI クライアントの設定

Claude Desktop などの設定ファイル（例: `claude_desktop_config.json`）に以下の設定を追加します：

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

MoleditPy のメニューから `Plugins ▸ MCP Server ▸ Start Server` を選ぶか、`Plugins ▸ MCP Server ▸ Status & Settings...` で起動時の自動開始を設定できます。この画面には Claude Code・Cursor・Windsurf・Zed・VS Code・Codex CLI・Antigravity 向けの設定例も表示され、そのままコピーできます。

-----

## 4. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: Job Manager](./Plugin-Job-Manager-JP) — ローカル REST API を備えたクラスタ計算投入管理
- [プラグイン: Python Console](./Plugin-Python-Console-JP) — アプリ内対話型 Python コンソール

-----

*このページは **MCP Server v1.6.3** を対象に、2026-09-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
