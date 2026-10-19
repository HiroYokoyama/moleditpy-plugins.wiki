# Plugin: Chat with Molecule Neo (Gemini) (日本語)

**Chat with Molecule Neo (Gemini)** は、Google Gemini を MoleditPy 内部に統合した対話型ケミカルAIアシスタントです。現在編集中の分子グラフ（原子マッピング付きSMILES）を自動的にコンテキストへ注入し、LLMの関数呼び出し（Function Calling）を通じて化学反応の適用、部分構造のハイライト、物性記述子の計算、量子化学計算インプットの生成を自律的に行います。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) に同梱 (`plugins/Chat_with_Molecule_Neo`) |
| 作者 | HiroYokoyama |
| 対応 OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9, <3.15` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー配置 | `Plugin ▸ Chat with Molecule Neo (Gemini)` |
| 追加依存パッケージ | `matplotlib` (数式・LaTeX表示用、任意) |

プラグイン全体のカタログは [Official Plugins (日本語)](./Official-Plugins-JP) を参照してください。

-----

## 1. 主な機能

- **分子コンテキストの自動注入**:
  - ワークスペース内の構造を、原子番号マッピング付きSMILES（例: `[C:1]...`）およびPubChem同定名としてプロンプトへ自動添付。
  - 画面上で選択している原子（例: `[User Selection: [5, 6]]`）も自動認識するため、「選択した位置をメチル化して」といった指示を正確な部位に適用できます。
- **ツール実行（Function Calling）機能**:
  - **`apply_transformation`**: Reaction SMARTS を用いた化学変換・官能基導入・置換反応の直接実行。
  - **`highlight_substructure`**: 指定したSMARTSパターンや原子インデックスの3D/2Dハイライト表示。
  - **`calculate_descriptors`**: 分子量、LogP、TPSA、水素結合ドナー／アクセプター数、環数等の計算。
  - **`orca_input_generator`** / **`gaussian_input_generator`**: 構造座標に応じた計算入力ファイルの自動生成。
  - **`load_molecule_by_name`**: PubChemから指定化合物を検索しワークスペースへ直接ロード。
- **LaTeX数式・化学式の美麗表示**:
  - Matplotlib の数式レンダラーを活用し、熱力学・速度論の数式をチャット欄に美しくタイポグラフィ描画。
- **最新モデルへの対応**:
  - Google AI Studio の API キーを用いて、Gemini 1.5 Pro, Gemini 1.5 Flash, Gemini 2.0 などの最新モデルを選択可能。

-----

## 2. 基本的な操作手順

1. `Plugin ▸ Chat with Molecule Neo (Gemini)` を開きます。
2. 初回起動時に設定画面で Google Gemini API キーを入力・保存します。
3. MoleditPy 上で反応させたい原子を選択します（例: ベンゼン環のパラ位）。
4. チャット欄で「選択した位置を臭素化して、得られた化合物のLogPを計算して」と指示します。
5. Gemini が自律的にツールを呼び出して分子構造を更新し、計算結果を回答します。

-----

## 利用上の注意

チャット応答中の HTTP・HTTPS リンクを開けます。

-----

## 3. 関連項目

- [Official Plugins (日本語)](./Official-Plugins-JP) — 公式プラグインカタログ
- [Plugin: Chat with Molecule Neo (ChatGPT) (日本語)](./Plugin-Chat-with-Molecule-Neo-ChatGPT-JP) — OpenAI ChatGPT 版
- [Plugin: Chat with Molecule Neo (Local) (日本語)](./Plugin-Chat-with-Molecule-Neo-Local-JP) — ローカルLLM（Ollama / LM Studio）版
- [Plugin: MCP Server (日本語)](./Plugin-MCP-Server-JP) — 外部 Model Context Protocol 連携

-----

*このページは **Chat with Molecule Neo (Gemini) v2026.10.19** を対象に、2026-10-19 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
