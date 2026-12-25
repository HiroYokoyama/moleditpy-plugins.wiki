# Plugin: Chat with Molecule Neo (Local) (日本語)

**Chat with Molecule Neo (Local)** は、MoleditPy を Ollama や LM Studio などの OpenAI 互換サーバーに接続します。分子構造をクラウド API に送らずに使えます。現在の分子と選択状態を認識し、承認したツールを使って構造の編集、記述子の計算、計算入力の作成を行います。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) に同梱 (`plugins/Chat_with_Molecule_Neo_Local`) |
| 作者 | HiroYokoyama |
| 対応 OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー配置 | `Plugin ▸ Chat with Molecule Neo (Local)` |
| 追加依存パッケージ | `openai`、`markdown`。`matplotlib`（任意。LaTeX 数式の表示用）。このマシンかネットワーク上の LLM サーバーが必要です。 |

プラグイン全体のカタログは [Official Plugins (日本語)](./Official-Plugins-JP) を参照してください。

-----

## 1. 準備

1. LLM サーバーを起動します（Ollama や、モデルを読み込んだ LM Studio など）。
2. `Plugin ▸ Chat with Molecule Neo (Local)` を開きます。
3. **API Base URL** を入力します（例: Ollama は `http://localhost:11434/v1`、LM Studio は `http://localhost:1234/v1`）。ローカルサーバーでは **API Key** は省略できます。
4. **Fetch model** をクリックしてモデルを選びます。
5. **Save & Reload** をクリックします。

設定は、API キー（平文）も含めて、プラグインファイルと同じ場所の `chat_with_molecule_neo_local.json` に保存されます。

### プライバシー

チャット欄の上の表示で、メッセージの送り先（このマシン（localhost・ループバックアドレス）、ローカルネットワーク、外部サーバー）を確認できます。

**Enable PubChem InChIKey resolve** を使うと、分子名を調べるために現在の分子の InChIKey が PubChem に送られます。使わない場合は、チェックを外したまま **Save & Reload** を一度クリックしてください。設定を保存するまでは、InChIKey が送られます。`load_molecule_by_name` ツールは、どちらの設定でも名前を PubChem に送ります。

回答は誤ることがあるので確認してください。

-----

## 2. チャット

現在の分子は、原子番号付きの SMILES としてメッセージに添えて送られます。選択中の原子も含まれるため、「ここを臭素化して」のような指示が正しい部位に適用されます。

**Enter** で送信し、**Shift+Enter** で改行します。モデルがツールの実行を提案したら、**Accept** か **Reject** を選びます（複数のツールが続く場合は **Step-by-Step** も選べます）。承認するまで何も変更されません。

リンクになっている分子名をクリックすると、その構造がエディタに読み込まれます。HTTP・HTTPS のリンクはブラウザで開きます。LaTeX の数式は `matplotlib` で表示します。

**Export Chat History** で会話を Markdown、テキスト、JSON のいずれかに保存できます。

-----

## 3. ツール

| ツール | 内容 |
| :--- | :--- |
| `apply_transformation` | Reaction SMARTS で構造を変換します |
| `highlight_substructure` | SMARTS に一致する原子をハイライトします |
| `set_electronic_state` | 電荷と多重度を設定します |
| `calculate_descriptors` | 分子量、LogP、TPSA、水素結合ドナー・アクセプター数、回転可能結合数、環数などを計算します |
| `load_molecule` / `load_molecule_by_name` | SMILES から、または名前を PubChem で検索して構造を読み込みます |
| `convert_to_3d` | 構造を 3D に変換します |
| `clear_canvas` | エディタを消去します |
| `orca_input_generator` / `gaussian_input_generator` | 現在の座標で ORCA または Gaussian の入力ファイルを保存します |
| `save_file` | その他のテキストファイルを保存します |

-----

## 4. 関連項目

- [Official Plugins (日本語)](./Official-Plugins-JP) — 公式プラグインカタログ
- [Plugin: Chat with Molecule Neo (Gemini) (日本語)](./Plugin-Chat-with-Molecule-Neo-Gemini-JP) — Google Gemini クラウド版
- [Plugin: Chat with Molecule Neo (ChatGPT) (日本語)](./Plugin-Chat-with-Molecule-Neo-ChatGPT-JP) — OpenAI ChatGPT クラウド版
- [Plugin: MCP Server (日本語)](./Plugin-MCP-Server-JP) — 外部 AI エージェント連携

-----

*このページは **Chat with Molecule Neo (Local) v2026.10.22** を対象に、2026-10-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
