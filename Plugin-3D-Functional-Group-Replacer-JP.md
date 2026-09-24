# Plugin: 3D Functional Group Replacer (日本語)

**3D Functional Group Replacer** は、3Dビュー上で選択した任意の原子（水素原子や末端基など）を、結合配向の自動整列および親分子を固定した力場構造緩和（MMFF94 / UFF）を行いながら官能基へと置換できる対話型の高精度3D分子編集プラグインです。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy_3d_functional_group_replacer`](https://github.com/HiroYokoyama/moleditpy_3d_functional_group_replacer) |
| 作者 | HiroYokoyama |
| 対応 OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9, <3.15` |
| メニュー配置 | `3D Edit ▸ 3D Functional Group Replacer...` |
| 追加依存パッケージ | `rdkit`, `PyQt6` |

全プラグインの一覧は [Official Plugins (日本語)](./Official-Plugins-JP) を参照してください。

-----

## 1. 主な機能

- **デフォルトでの3D対話ピッキング**:
  - 3Dビューポート上の原子をクリックするだけで置換対象として選択可能。インデックス番号の暗記やモード切り替えの手間が不要です。
- **ネイティブ準拠の3D選択ラベル**:
  - 選択した原子に MoleditPy ネイティブ編集機能と同仕様の黄色い `"1"` ラベルが自動追従表示されます。選択解除や置換、ダイアログを閉じた際には自動で消去されます。
- **60種類以上の厳選官能基ライブラリ**:
  - アルキル・脂肪族、アルケニル・アルキニル、アリール・ヘテロアリール、酸素・カルボニル、窒素・アミン、ハロゲン、硫黄・リン・ホウ素の7カテゴリを網羅。
  - アタッチメント原子 `[*:1]` を用いて隣接原子の結合角を保持したまま置換を適用します。
- **名称・略号・SMILES によるリアルタイム検索**:
  - カテゴリ絞り込みに加え、検索欄への入力（`phenyl`, `amino`, `nitrile`、`CF3`, `COOH`, `OMe`, `tBu` 等の略号、`c1ccccc1`, `C(=O)O`, `C#N` 等の SMILES）で即座に絞り込みが可能。
- **物理的に妥当な3D配座の自動生成**:
  - 元の結合ベクトルに沿って官能基固有の結合長でアライメントし、周囲との距離が最大となる向きに回転させたうえで、親分子の座標を完全固定した状態で **MMFF94 / UFF 力場最適化** を実行します。
- **Undo/Redo および状態保持への完全対応**:
  - MoleditPy のアンドゥスタック（`Ctrl+Z`）に自動登録され、前回使用したカテゴリや選択設定はセッション間で保持されます。

-----

## 2. 基本的な操作手順

1. MoleditPy で分子を開き、**3D View** を表示します。
2. `3D Edit ▸ 3D Functional Group Replacer...` を開きます。
3. 3Dビューポート上の置換したい原子（水素など）をクリックします。メチル基の炭素のような重原子を選択した場合は、その原子に結合した水素ごと置換されます。
4. カテゴリを選択するか、検索入力欄を使って置換先の官能基を選択します。
5. **Relax group 3D geometry (MMFF/UFF)** が有効になっていることを確認します。
6. **Replace Selected Atom** をクリックします。

-----

## 3. 関連項目

- [Official Plugins (日本語)](./Official-Plugins-JP) — 公式プラグインカタログ
- [Plugin: Group Template (日本語)](./Plugin-Group-Template-JP) — 2D構造用置換基パレット
- [Plugin: Bond Editor (日本語)](./Plugin-Bond-Editor-JP) — テーブル操作による結合次数・結合長編集
- [Plugin: XYZ Editor (日本語)](./Plugin-XYZ-Editor-JP) — 原子座標テーブルエディタ

-----

*このページは **3D Functional Group Replacer v0.9.0** を対象に、2026-09-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
