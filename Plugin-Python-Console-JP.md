# Plugin: Python Console (日本語)

**Python Console** は、MoleditPyの内部に対話型の Python REPL（コンソール）を組み込み、実行時オブジェクトの探索、RDKit を用いた分子の動的変更、`PluginContext` API の呼び出しを直接行えるスクリプト環境プラグインです。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) に同梱 (`plugins/Python_Console`) |
| 作者 | HiroYokoyama |
| 対応 OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9, <3.15` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー配置 | `Plugin ▸ Python Console` (またはプラグインマネージャーから起動) |
| 追加依存パッケージ | なし (MoleditPy環境の RDKit, PySide6 を利用) |

プラグイン全体のカタログは [Official Plugins (日本語)](./Official-Plugins-JP) を参照してください。

-----

## 1. 対話環境と事前バインド変数

コンソールを開くと、以下の変数が自動的にローカル名前空間にバインドされ、すぐに利用できます:

| 変数名 | 型 | 説明 |
| :--- | :--- | :--- |
| `mol` | `rdkit.Chem.Mol` | MoleditPyで現在開いている分子（コマンド実行ごとに最新状態に更新） |
| `context` | `PluginContext` | 公式プラグインコンテキスト（最も安定したAPIアクセス手段） |
| `mw` | `MainWindow` | MoleditPy本体のメインウィンドウ |
| `Chem` | モジュール | `rdkit.Chem` への直接参照 |
| `help` | `GUIHelp` | GUIがフリーズしない安全なヘルプユーティリティ |

-----

## 2. スクリプティングの例

### 構造の調査・情報取得
```python
# 原子数と属性の確認
print("原子数:", mol.GetNumAtoms())
for atom in mol.GetAtoms():
    print(f"原子 {atom.GetIdx()}: {atom.GetSymbol()}, 電荷={atom.GetFormalCharge()}")

# 下部ステータスバーにメッセージを表示
context.show_status_message("Python Console からのテスト表示", 4000)
```

### 分子の加工と3Dビューポートの再描画
```python
from rdkit.Chem import AllChem

# メモリ上で力場最適化を行い、3Dビューを再描画
AllChem.MMFFOptimizeMolecule(mol)
context.draw_molecule_3d(mol)

# 新規分子をSMILESから生成して差し替え
new_mol = Chem.MolFromSmiles("c1ccccc1CC(=O)O")
AllChem.EmbedMolecule(new_mol)
context.current_molecule = new_mol  # 2Dおよび3Dのビューが自動更新されます
```

-----

## 3. 操作方法

- **Enter**: 入力したコマンドを実行します。
- **Shift+Enter**: 改行を挿入（インデントを伴う複数行のブロックやループ、関数定義に使用）。
- **上 / 下矢印キー**: コマンド履歴をさかのぼって再利用。
- **シンタックスハイライト**: Pythonキーワード、文字列、コメント、数値をリアルタイムでカラー表示。

-----

## 4. 関連項目

- [Official Plugins (日本語)](./Official-Plugins-JP) — 公式プラグインカタログ
- [Plugin: MCP Server (日本語)](./Plugin-MCP-Server-JP) — Model Context Protocol を用いた外部AI/スクリプト連携
- [Plugin: Plugin Installer (日本語)](./Plugin-Plugin-Installer-JP) — プラグインの更新・インストール管理

-----

*このページは **Python Console v2026.10.19** を対象に、2026-10-19 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
