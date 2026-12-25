# Plugin: 3D Functional Group Replacer (日本語)

**3D Functional Group Replacer** は、3Dビュー上で選択した任意の原子（水素原子や末端基など）を、結合配向の自動整列および親分子を固定した力場構造緩和（MMFF94 / UFF）を行いながら官能基へと置換できる対話型の3D分子編集プラグインです。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy_3d_functional_group_replacer`](https://github.com/HiroYokoyama/moleditpy_3d_functional_group_replacer) |
| 作者 | HiroYokoyama |
| 対応 OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー配置 | `3D Edit ▸ 3D Functional Group Replacer...` |
| 追加依存パッケージ | `rdkit`, `PySide6` |

全プラグインの一覧は [Official Plugins (日本語)](./Official-Plugins-JP) を参照してください。

-----

## 1. 主な機能

- **デフォルトでの3D対話ピッキング**:
  - 3Dビューポート上の原子をクリックするだけで置換対象として選択可能。インデックス番号の暗記やモード切り替えの手間が不要です。
- **ネイティブ準拠の3D選択ラベル**:
  - 選択した原子に MoleditPy ネイティブ編集機能と同仕様の黄色い `"1"` ラベルが自動追従表示されます。選択解除や置換、ダイアログを閉じた際には自動で消去されます。
- **70種類以上の厳選官能基ライブラリ**:
  - アルキル・脂肪族、アルケニル・アルキニル、アリール・ヘテロアリール、酸素・カルボニル、窒素・アミン、ハロゲン、硫黄・リン・ホウ素の7カテゴリを網羅。
  - アタッチメント原子 `[*:1]` を用いて隣接原子の結合角を保持したまま置換を適用します。
- **名称・略号・SMILES によるリアルタイム検索**:
  - カテゴリ絞り込みに加え、検索欄への入力（`phenyl`, `amino`, `nitrile`、`CF3`, `COOH`, `OMe`, `tBu` 等の略号、`c1ccccc1`, `C(=O)O`, `C#N` 等の SMILES）で即座に絞り込みが可能。
- **親分子を固定した力場緩和**:
  - 元の結合ベクトルに沿って官能基固有の結合長でアライメントし、周囲との距離が最大となる向きに回転させたうえで、親分子の座標を完全固定した状態で **MMFF94 / UFF 力場最適化** を実行します。構造内の他の分子との重なりも避けます。
- **Undo/Redo および状態保持への完全対応**:
  - MoleditPy のアンドゥスタック（`Ctrl+Z`）に自動登録され、前回使用したカテゴリや選択設定はセッション間で保持されます。

-----

## 2. 基本的な操作手順

1. 分子を開き、`3D Edit ▸ 3D Functional Group Replacer...` を選びます。
2. **Category**、**Search**、**Group** で官能基を選びます。
3. 対象を選びます。**Replace terminal hydrogen** は既定でオンです。水素をクリックすると結合方向を指定できます。重原子をクリックすると、その末端水素のうち原子インデックスが最小のものが対象になります。末端水素がなく空いた原子価がある重原子（Bond Editor や XYZ Editor で C-H 結合を削除して生じたラジカルなど）には、隣接原子と反対の方向に官能基を結合します。どちらもない場合は、ステータスバーに表示します。
4. クリックした原子そのものを置換するときは **Replace terminal hydrogen** をオフにします。重原子を置換すると、付いている末端水素も削除されます。
5. **Click mode** が **Click to select** の場合は、対象をクリックして **Replace Selected Atom** を押します。**Click to replace** の場合は、クリックするたびに官能基が適用されます。クリックモードや水素の設定を変えると選択は解除されます。
6. **Relax group 3D geometry (MMFF/UFF force field)** をオンにしておくと、追加した官能基を構造緩和します。置換は1回ごとに **Ctrl+Z** で戻せます。

官能基、クリックモード、水素、緩和の設定は `settings.json` に保存されます。

-----

## 3. 関連項目

- [Official Plugins (日本語)](./Official-Plugins-JP) — 公式プラグインカタログ
- [Plugin: Group Template (日本語)](./Plugin-Group-Template-JP) — 2D構造用置換基パレット
- [Plugin: Bond Editor (日本語)](./Plugin-Bond-Editor-JP) — テーブル操作による結合次数・結合長編集
- [Plugin: XYZ Editor (日本語)](./Plugin-XYZ-Editor-JP) — 原子座標テーブルエディタ

-----

*このページは **3D Functional Group Replacer v2.1.3** を対象に、2026-12-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
