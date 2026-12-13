# プラグイン: MCP Server

**MCP Server** は、MoleditPy を [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) サーバーとして稼働させ、AI アシスタントや LLM エージェント（Claude Desktop, Claude Code, Google Antigravity, Cursor, Windsurf, VS Code Copilot など）から分子構造の参照・編集・解析をリアルタイムに行えるようにするプラグインです。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-mcp_server`](https://github.com/HiroYokoyama/moleditpy-mcp_server) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9, <3.15` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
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

接続した AI アシスタントは、以下の 53 個の構造化ツールを実行できます。3.0.0 で関連するツールをまとめて数を減らし（以下に記載）、復旧用のツールを追加しました。以前の 15 個の名前（`enter_3d_mode`、`exit_3d_mode`、`refresh_ui`、`refresh_3d_view`、`fit_2d_view`、`reset_3d_camera`、`set_cpk_color_override`、`reset_cpk_color_override`、`set_bond_color_override`、`add_hydrogens`、`remove_hydrogens`、`clear_overlay`、`get_plugin_dir`、`get_file_io_config`、`list_app_source_tree`）は一覧には出ませんが、呼び出せばこれまでどおり動くので、以前のプロンプトやスクリプトもそのまま使えます。

### 分子の照会
- `get_current_molecule`: 現在の分子の SMILES、組成式、分子量、原子数・結合数、3D 座標の有無を取得。距離に基づく結合だけで読み込んだ構造でも、組成式と分子量を返します（SMILES なし）。
- `get_molecule_xyz`, `get_atom_properties`, `get_bond_info`: XYZ ブロック、原子ごとのプロパティ、結合テーブルを取得。
- `get_selected_atoms`: ユーザーが 2D エディタで選択中の原子番号と元素種を取得。
- `get_mapped_smiles`, `substructure_search`, `get_molecule_descriptors`, `compute_partial_charges`: 原子番号付き SMILES、SMARTS 一致、RDKit 標準の記述子一式、Gasteiger 電荷。
- `get_molecule_image`: 2D キャンバスまたは 3D ビューアを画像（PNG）として返し、AI が実際に「見る」ことができます。`atom_labels=true` でその 1 枚だけ原子番号を重ねて表示し、`background` でその 1 枚の背景色または透過（`transparent`）を指定できます。
- `measure_geometry`: 原子番号を指定して距離・角度・二面角を測定（1 回の呼び出しで複数可）。
- `compare_structures`: 同じ原子順の別構造（貼り付けた XYZ またはファイル、軌跡の任意のフレーム）との RMSD を Kabsch 法で重ね合わせて計算。重原子のみでの比較も可能。`overlay=true` で表示を Stick モデルに切り替えて両方の構造を描画し、炭素の色で見分けます（他の元素は CPK 色のまま）。`clear_overlay=true` で表示スタイルと色を元に戻します。

### 分子構造の編集
- `load_molecule_by_name`: PubChem をオンライン検索（例: 「イブプロフェンを読み込んで」）し、即座にキャンバスへ展開。
- `load_molecule_from_smiles`, `load_from_mol_block`, `show_xyz_in_viewer`: SMILES・MOL/SDF ブロック・XYZ ブロックからの読み込み。
- `load_molecule_by_name`・`load_molecule_from_smiles`・`load_from_mol_block` は、キャンバスの内容を置き換えます（2.2.2）。`clear_canvas` と同じく、先にキャンバスと現在の分子を消去します（元に戻すポイント付き）。消去は入力の解析や PubChem の検索が成功してから行うので、読み込みに失敗しても何も変わりません。`clear=false` を渡すと、これまでどおり描画に追加します。
- `load_xyz_file`: ベースフォルダ内の `.xyz` ファイルを、座標を貼り付けずに読み込み。複数フレームのファイル（構造最適化の軌跡）にも対応し、`frame` で 1 つを選べます（既定は最後のフレーム）。
- XYZ の読み込みが MoleditPy の電荷ダイアログで止まることはありません。イオンには `charge` を、距離に基づく結合だけでよい場合は `skip_chemistry=true` を渡します。どちらも無く電荷 0 で結合を決められない構造は、距離に基づく結合で読み込まれ、その旨が結果に示されます。読み込むたびにカメラを新しい構造に合わせ直します（フレームを順に送るときは `keep_camera=true` で維持）。
- RDKit が結合次数を決められない遷移金属・ランタノイド・アクチノイドを含む XYZ は、距離に基づく結合で読み込まれます。MoleditPy 5.3.1 のこの確認ダイアログには自動で答えます（2.2.2）。結果には該当する元素名と、指定した `charge` が適用されなかったことが示されます。
- XYZ の読み込みは現在の文書を置き換えます。未保存の変更（`edit_bonds` などの MCP からの編集も含む）があると、`show_xyz_in_viewer` と `load_xyz_file` は MoleditPy の「Unsaved Changes」ダイアログで止まらずにエラーを返し、何も読み込みません。先に保存するか、変更を破棄してよければ `discard_unsaved=true` を渡します。MCP の呼び出し中にほかのダイアログが開いた場合も、時間切れではなく、そのダイアログ名を含むエラーで返ります。
- `apply_reaction_smarts`, `hydrogens`（`action`: `add` または `remove`）, `set_atom_charge`, `delete_atoms`: 現在の分子を直接編集。いずれも再サニタイズを行い、不正な構造になる場合は変更を拒否します。
- `edit_bonds`: 原子番号の組で結合を追加・削除。Bond Editor プラグインと同じ方法で、3D 座標は保たれ、Undo 1 回分として記録されます。距離に基づく結合で拾われない長い接触や部分結合に便利です。通常の原子価を超える編集も拒否せずに保持し、その旨を返します。
- `trigger_3d_conversion`: 3D 座標を生成（ETKDG による埋め込み＋力場最適化）。変換が終わるまで待って結果（失敗時はその理由）を返します。`wait: false` ですぐに戻ります。
- `optimize_geometry`: 既存の 3D 配座を MMFF94 / UFF で再最適化。
- `run_python`: MoleditPy のメインスレッド上で、プラグインコンテキスト（`ctx`）に完全にアクセスできる Python / RDKit コードを実行。サンドボックスではなく、コードはこのコンピューターに対するユーザーの全権限で動きます。2.2.0 から **Status & Settings ▸ run_python tool** で利用可否を選べます：**Allowed**（既定）は確認なしで実行、**Ask each time** はコードを MoleditPy のダイアログに表示し Yes のときだけ実行、**Off** は拒否し、ツール一覧にも出しません。下記のファイルアクセス制限がクライアント全体の境界になるのは、Ask each time または Off のときだけです。
- `clear_canvas`, `check_chemistry`: エディタの消去と原子価チェック。

### 3D 可視化とカメラ制御
- `set_color_override`: 3D ビューア上の原子（`atom_colors`）と結合（`atom_pair_colors`）を 1 回の呼び出しで着色。再描画後も保持されます。`reset`（`atoms`・`bonds`・`all`）で先に上書きを解除でき、単独でも使えます。
- `set_view_mode`: 2D エディタと 3D ビューアの切り替え（`mode`: `2d` または `3d`）。
- `refresh_view`: 直接編集（`run_python` など）の後に 3D 表示を再描画し UI を再同期。`fit_2d=true`・`reset_3d_camera=true` で表示範囲も合わせます。
- `set_3d_camera` / `get_3d_camera`: カメラを数値で指定（位置、または見る方向と画面の上方向・ズーム）し、読み出すこともできるので、同じ視点を再現できます。原子からも指定でき、2 原子を結ぶ軸に沿って（`direction_atoms`）、環の最良平面を正面から（`plane_atoms`）、原子群の中心に向けて（`focal_atoms`）見られます。`parallel_projection` で平行投影に切り替えます。
- `set_3d_style`: 3D の表示スタイル（ボール＆スティック、CPK、ワイヤーフレーム、スティック）を切り替え。色の上書きは保持されます。
- `save_molecule_image`: 2D / 3D の表示を PNG としてベースフォルダに保存（レポートやノート用）。背景はビューアのまま・白・透過から選べます。

### ファイルと入力ファイル生成
- `write_file_with_xyz_block`: 量子化学計算の入力ファイル（ORCA, Gaussian, GAMESS, xTB など）を書き出す推奨ツール。座標ブロックは現在の分子からヘッダーとフッターの間に直接挿入されるため、座標を手で書き写すことはありません。
- `write_text_file`, `read_text_file`, `list_directory`, `delete_file`: 通常のファイル操作。
- `set_file_io_config`: すべてのファイルツールが制限されるベースフォルダと拡張子の許可リスト。現在の設定は `get_app_info` で確認できます。ベースフォルダが未設定の間、ファイルツールは無効です。AI からの変更は、MoleditPy のダイアログで **Yes** を押したときだけ適用されます。
- `request_read_folder`: 別のフォルダへの**読み取り専用**アクセスを要求。MoleditPy が Yes/No ダイアログ（既定は No）を表示します。読み取り専用フォルダは `Status & Settings...` でも追加・クリアできます。その中では読み取り系ツールが絶対パスを受け付け、書き込みと削除はベースフォルダ内に限られます。
- `find_files`, `grep_files`: ベースフォルダ、インストール済みの MoleditPy ソース、またはユーザーのプラグインフォルダを、ファイル名または内容で検索。

### プラグイン開発と検索
- `get_plugin_dev_manual`, `get_app_source`: プラグイン開発マニュアルとインストール済みの MoleditPy ソースを参照（`get_app_source` に `.` などのディレクトリを渡すと一覧を返します）。
- `reload_plugins`: プラグインフォルダ（パスは `get_app_info` に表示）に書き込んだプラグインを、再起動せずに読み込み（プラグインメニューも再構築され、再読み込み後のコードが呼ばれます）。
- `list_available_plugins`, `open_plugin_installer`: 公式プラグインレジストリを検索し、ユーザーのために Plugin Installer を開く。
- `get_app_info`: 最初に呼ぶツール（3.0.0）。MoleditPy と MCP Server のバージョン、開いている文書（ファイル、未保存の変更、2D/3D 表示）、プラグインフォルダ、ファイルアクセスの設定、開いているダイアログ、記録された Qt オブジェクトの「already deleted」エラーの件数を返します。

### 復旧（3.0.0）
AI の編集でエディターがおかしな状態になったとき（内部の Qt オブジェクトが「already deleted」というエラーが出るなど）、ユーザーが手を出さずに復旧できるツールです。いずれもユーザーに確認してから使う想定です。
- `close_dialogs`: 開いたままのモーダルダイアログ（止まったエラーボックスや確認など）を閉じます。`title` で絞り込み、`include_modeless=true` でツールウィンドウも閉じます。
- `reset_document`: 文書を復旧用スナップショットに保存してエディターを作り直し、分子・ファイルパス・未保存フラグ・表示が元どおりか検証します。MoleditPy のエラーダイアログを閉じ、エラー件数をリセットします。Undo 履歴は消えます。
- `restart_app`: 文書のスナップショットを取って MoleditPy を再起動し、文書を復元して MCP サーバーを再開します。クライアントは数秒で再接続できます。パッケージ版（frozen）も同じように再起動します。復元に失敗したときは、File ▸ Open Project でスナップショットを開けます。

スナップショットはプラグインフォルダと同じ階層の `mcp_recovery/`（`last_snapshot.pmeprj`）に書かれます。ダイアログが開いている間はどちらも実行しないので、先に答えるか閉じてください。

### 安全性と Undo 統合
- 分子を編集するツールは MoleditPy 本体の Undo スタックに登録されるため、AI による変更は **Ctrl+Z** で元に戻せます。`push_undo_checkpoint` で任意の時点（例: `run_python` の後）を記録することもできます。
- ファイルツールは設定したベースフォルダ（読み取りは承認した読み取り専用フォルダも）の外には出ず、AI がアプリ上のあなたの Yes なしにファイルアクセスを広げることはできず、`overwrite=true` がない限り既存ファイルを上書きせず、`delete_file` には `confirm=true` が必要です。

-----

## 3. 各種 AI クライアントの設定

まず **Status & Settings ▸ Client configuration** で設定をコピーしてください。以下の `YOUR_TOKEN` は、自分のサーバーのトークンに置き換えます。クライアント設定にはこの認証ヘッダーを含めます。

**Claude Code** では、次のコマンド 1 つで全プロジェクトに登録できます：

```bash
claude mcp add --transport http -s user moleditpy http://127.0.0.1:7891/mcp --header "Authorization: Bearer YOUR_TOKEN"
```

現在のプロジェクトだけで使う場合は `-s project` とすると `.mcp.json` が書き出されます（次回起動時に Claude Code が承認を求めます）。接続状態は `claude mcp get moleditpy` で確認できます。

その他のクライアントでは、設定ファイル（例: `claude_desktop_config.json`）に以下の設定を追加します：

```json
{
  "mcpServers": {
    "moleditpy": {
      "type": "streamable-http",
      "url": "http://127.0.0.1:7891/mcp",
      "headers": {"Authorization": "Bearer YOUR_TOKEN"}
    }
  }
}
```

MoleditPy のメニューから `Plugins ▸ MCP Server ▸ Start Server` を選ぶか、`Plugins ▸ MCP Server ▸ Status & Settings...` で起動時の自動開始を設定できます。この画面には Claude Code・Cursor・Windsurf・Zed・VS Code・Codex CLI・Antigravity 向けの設定例も表示され、そのままコピーできます。

設定したポートを別の MoleditPy インスタンスがすでに提供している場合、手動でも起動時でもサーバーの開始はスキップされ、Status 画面には別インスタンスで稼働中であることが表示されます。

プラグインを再読み込みすると、稼働中のサーバーを停止して再読み込み後のコードで起動し直すため、古いコピーがポートを保持したままになることはありません。

### エージェントスキル（2.3.0）

プラグインにはエージェントスキル `mcp_server/skills/moleditpy-mcp/SKILL.md` が同梱されています。座標は常に表示中の分子から取る、`run_python` で編集した後に Undo チェックポイントを記録する、書き込み前にファイルのサンドボックスを設定する、量子化学計算の入力ファイルやプラグイン作成の手順など、ツールの上手な使い方をアシスタントに教えるものです。3.0.0 から、復旧ツールのトラブルシューティング表も載っています。

2.3.0 から、サーバーはこのスキルを MCP の Skills 拡張（`skills/list`・`skills/get`・`resources/read`、`server/discover` で宣言）で配信します。対応クライアント（Claude Code 2.1.331 以降など）は稼働中のプラグインからスキルを読み込むため、常にインストール済みのバージョンと一致します。Claude Code では `moleditpy:moleditpy-mcp` として表示されます。この拡張はプロトコル 2026-07-28 の機能なので、**Protocol** は `auto` か `modern` のままにしてください。

拡張に対応していないクライアント（Cursor、Codex、古い Claude Code など）では、引き続きコピーが必要です。インストール先プラグインフォルダー内の `skills/moleditpy-mcp` フォルダーを各クライアントのスキル用ディレクトリ（Claude Code なら `~/.claude/skills/`）にコピーし、プラグインを更新したらコピーし直してください。

-----

## 利用上の注意

MCP リクエストには `Authorization: Bearer <token>` を使用します。**Status & Settings** からクライアント設定をコピーし、トークンは非公開にしてください。

接続したアシスタントは、構造ファイル、化合物レコード、プラグインレジストリなど、読み込んだテキストに従って動作します。無人でのコード実行が必要で、アシスタントが読むものをすべて信頼できる場合を除き、`run_python` は **Ask each time** または **Off** にしてください。2.2.0 から、UNC パスとデバイスパス（例：`\\server\share`）は `request_read_folder`、`set_file_io_config`、絶対パスでの読み込みで拒否され、書き込み・削除ツールはプラグイン自身の `settings.json` を拒否します。

2.1.0 から、MCP の設定はすべてインストール先プラグインフォルダーの `mcp_server/settings.json` に保存します。対象はポート、自動開始、プロトコルモード、認証トークン、ベースフォルダ、許可する拡張子、読み取り専用フォルダーです。Plugin Installer は更新時にこのファイルを保持し、リリースパッケージには含まれません。アップグレード後の初回起動時に MoleditPy の共有設定から既存の値を取り込むので、設定済みのクライアントはそのまま使えます。古いキーは削除しませんが、以後は読みません。このファイルを削除すると取り込みをやり直します。不正な形式のファイルはエラーを表示し、変更しません。トークンを含むため、非公開にし、ソース管理や共有プラグインフォルダーに入れないでください。

画面は **Server**、**File access**、**Client configuration** に分かれます。フォルダーの行を選んでパスを表示・コピーできます。**Add…**、**Remove selected**、**Clear all…** で読み取り専用権限を管理します。両方の一覧に属するパスは読み書き可能フォルダーの権限を優先します。

-----

## 4. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: Job Manager](./Plugin-Job-Manager-JP) — ローカル REST API を備えたクラスタ計算投入管理
- [プラグイン: Python Console](./Plugin-Python-Console-JP) — アプリ内対話型 Python コンソール

原子インデックスと形式電荷は整数で指定してください。小数・真偽値・非有限値は、分子を変更する前に拒否されます。反応のアンカーは実在する原子を指定し、XYZ構造比較の座標には有限値を使用してください。

反応アンカーは反応パターンに一致する部位に含まれる必要があり、一致しなければ別の部位を勝手に変更しません。`confirm` や `overwrite` には JSON の `true` / `false` のみ指定できます。XYZ 書き出しでは原子順・精度・コメント・有限座標を検証し、画像は一時ファイルから安全に保存します。ファイル検索とソースツリー表示はシンボリックリンクと Windows の再解析ポイントをたどりません。サーバー停止時は待機中の編集を取り消してから GUI ブリッジを破棄し、Status 画面を隠すと定期更新を停止します。3.0.1 ではさらに Origin/Host および CORS プリフライト検証、プロトコル・ヘッダー検査、シンボリックリンク／サンドボックス書き込み（ハードリンク不可環境向けフォールバックを含む）、サーバー・GUI ライフサイクルの安全性を強化しました。

-----

*このページは **MCP Server v3.0.1** を対象に、2026-12-13 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
