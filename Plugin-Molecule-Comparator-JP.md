# プラグイン: Molecule Comparator

**Molecule Comparator** は、複数の 3D 分子構造を重ね合わせて基準構造にアライメントし、それぞれの RMSD（二乗平均平方根偏差）を表示するプラグインです。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) 内に同梱 (`plugins/Molecule_Comparator`) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `Plugin ▸ Molecule Comparator` |
| 追加依存関係 | なし（MoleditPy 環境の RDKit, PySide6 を使用） |

全カタログは [Official Plugins (JP)](./Official-Plugins-JP) を参照してください。

-----

## 1. 構造の読み込み

- **Add Current**: メインウィンドウの分子を取り込みます（3D 座標が必要です。ない場合は先に 3D 化してください）。
- **Load File...**: `.mol` / `.sdf` / `.pdb` / `.xyz` / `.mol2` を複数まとめて選択できます。SDF は全レコードを読み込み、未知の拡張子のファイルは XYZ として解釈を試みます。
- **ドラッグ＆ドロップ**: 構造ファイルをウィンドウにドロップできます。
- **XYZ**: まずメインウィンドウ自身のインポータで読むため、ヘッダーのないもの、コメント付き、原子数の不一致、複数フレーム、UTF-8 以外のファイルも開けます。結合は座標から推定します。読めなかったファイルは、まとめて一覧表示します。

一覧の先頭の分子が基準構造です。**Set as Ref** で選択中の分子を基準にします。**Remove** で一覧から外します。

-----

## 2. アライメントと RMSD

**Method** を選んで **Align & Calculate RMSD** を押します。実行中の処理は中止できます。

- **Substructure (MCS)**（既定）: 最大共通部分構造で原子を対応させ、剛体として重ね合わせます。
- **Atom IDs**: 原子番号の順に対応させます。
- **Ignore Hydrogens**: 水素を RMSD の計算から除きます。
- **一致した原子数**: 部分構造（MCS）法では、結果表・Copy Results・CSV 出力に、共通部分構造が覆う原子数を `72/74` のように表示します。検索はまず価数と結合次数の一致を要求します。水素のない構造（水素を置く前の X 線モデルや XYZ からの読み込み）は結合推定でラジカルや異なる結合次数になり、この厳密な検索が数原子まで縮むことがあります。小さい方の分子の半分に満たないときは、元素とつながりだけを比べて再検索し、大きい方の一致を採用して `(loose)` と表示します。一致が 50% 未満のときは、その小さな断片の RMSD が分子全体を表さないため、警告マークとダイアログで知らせます。

-----

## 3. 表示

- 分子ごとに色分けして表示します。**Pick Color...** で色を変え、**Scope** で **Carbon Only**（既定）か **All Atoms** を選びます。
- **Global Style** は CPK、Ball and Stick、Sticks（既定）、Wireframe です。**Enable Lighting in Wireframe** は Wireframe 表示の照明を切り替えます。**Redraw** は重ね合わせを描き直します。

-----

## 4. 結果と出力

- **Copy Results** で結果表をコピーします。**Save Results...** で CSV またはテキストに保存します。
- **Export as PNG...** で 3D ビューを画像にします。背景の透過も選べます。
- 結果表の行を右クリックすると、その分子のアライメント後の座標を MOL または XYZ で書き出せます。

-----

## 5. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: Symmetry Analyzer](./Plugin-Symmetry-Analyzer-JP) — 分子の対称性判定と対称化
- [プラグイン: Conformational Search](./Plugin-Conformational-Search-JP) — 配座異性体アンサンブルの生成

-----

*このページは **Molecule Comparator v2026.12.24** を対象に、2026-12-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
