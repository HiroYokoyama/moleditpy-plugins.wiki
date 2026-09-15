# プラグイン: Molecule Comparator

**Molecule Comparator** は、複数の 3D 分子構造を同時に読み込んで重ね合わせ（アライメント）を行い、二乗平均平方根偏差（RMSD）を算出して構造差を評価・エクスポートするプラグインです。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) 内に同梱 (`plugins/Molecule_Comparator`) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応Python | `>=3.9, <3.15` |
| メニュー位置 | `Plugins ▸ Molecule Comparator...` |
| 追加依存関係 | なし（MoleditPy 環境の RDKit, PyQt6 を使用） |

全カタログは [Official Plugins (JP)](./Official-Plugins-JP) を参照してください。

-----

## 1. 複数分子の 3D 重ね合わせと比較

- **異種計算・実験構造の比較**: DFT 計算構造と力場構造の比較、X線結晶構造と溶液最適化モデルの比較、あるいは異なる配座異性体同士の比較などに対応。
- **Kabsch アルゴリズムによる剛体アライメント**: 原子の対応関係に基づき、重心移動と回転行列を最適化して RMSD を最小化する重ね合わせを実行。
- **重原子のみ／全原子 RMSD**: 水素原子の寄与を除外した重原子のみの骨格比較、または水素原子を含めた精密な全原子比較を選択可能。

-----

## 2. 視覚的オーバーレイと原子間距離の評価

- **色分けオーバーレイ表示**: 複数の分子構造を異なる色相（シアン、マゼンタ、イエロー等）で 3D 空間に重ね合わせて表示。
- **原子ごとの局所変位テーブル**: 各対応原子ペア間の幾何学的距離を一覧化し、分子内のどの置換基や官能基で構造の歪みが顕著かを特定。
- **透過度コントロール**: 各レイヤーの不透明度を個別にスライダー調整可能。

-----

## 3. 構造の読み込み

- **Add Current**: メインウィンドウの分子を取り込みます（3D 座標が必要です。無い場合は先に 3D 化してください）。
- **Load File…**: `.mol` / `.sdf` / `.pdb` / `.xyz` / `.mol2` を複数まとめて選択できます。SDF は先頭レコードだけでなく全レコードを読み込み、未知の拡張子でも XYZ として解釈を試みます。
- **ドラッグ＆ドロップ**: 構造ファイルをダイアログへ直接ドロップできます。
- **XYZ**: まずメインウィンドウ自身のインポータ経由で読むため、ヘッダ無し・コメント付き・原子数不一致・複数フレーム・非 UTF-8 のファイルもここで開けます。結合は座標から推定して表示します。読めなかったファイルは黙って失敗せず、まとめて理由が表示されます。

-----

## 4. アライメント済み座標のエクスポート

- **座標書き出し**: テーブル内の項目を右クリックすることで、重ね合わせ後の回転・並進が適用された直交座標を `.mol` または `.xyz` 形式で直接保存できます。

-----

## 5. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: Symmetry Analyzer](./Plugin-Symmetry-Analyzer-JP) — 分子の対称性判定と対称化
- [プラグイン: Conformational Search](./Plugin-Conformational-Search-JP) — 配座異性体アンサンブルの生成

-----

*このページは **Molecule Comparator v2026.09.15** を対象に、2026-09-16 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
