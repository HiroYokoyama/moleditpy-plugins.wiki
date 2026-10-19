# プラグイン: Molecule Styler

**Molecule Styler** は、MoleditPy ウィンドウの右側にドックパネルを追加し、3D シーン内の結合していない分子を一覧表示します。分子ごと、または原子ごとに、CPK・Custom CPK・Ball & Stick・Stick・Wireframe・Hidden の表示スタイルを切り替えられます。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy_molecule_styler`](https://github.com/HiroYokoyama/moleditpy_molecule_styler) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.10, <3.15` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `View ▸ Molecule Styler Panel`、および 3D Style セレクタの **Molecule Styler** 項目 |
| 追加依存関係 | なし（MoleditPy 環境の PyVista, PySide6, NumPy を使用） |

全カタログは [Official Plugins (JP)](./Official-Plugins-JP) を参照してください。

-----

## 1. パネル

`View ▸ Molecule Styler Panel` から開くか、3D Style セレクタで **Molecule Styler** を選ぶだけで開きます。スタイルを選ぶとパネルが自動で開き、2つ目が開くことはありません。

- 結合していない分子が1行ずつ表示され（`Molecule 1  C2H4O2`）、それぞれにスタイルのコンボボックスがあります。
- 分子を展開すると原子ごとにスタイルを設定できます。原子はホストの unique な 0 始まりの原子 ID で表示されます（`C  (id 0)`）。
- 分子内の原子のスタイルがそろっていない場合、分子行には `(mixed)` と表示されます。
- **All + Apply** で全原子を一括設定、**Reset styles** で全体を Ball & Stick に戻し、**Refresh** で一覧を再構築します。

-----

## 2. スタイルと結合

| スタイル | 原子 | 結合 |
| :--- | :--- | :--- |
| CPK | ファンデルワールス球 | 球の内側に隠れるため描画しない |
| Custom CPK | VDW半径の10～300%の球（Size %） | 球の間に隙間がある場合は細いスティック |
| Ball & Stick | 小さな球 | 円柱（Ball & Stick 同士は均一なグレー） |
| Stick | 結合と同じ太さの球 | 原子の色で塗り分けた太い円柱 |
| Wireframe | なし | 原子の色で塗り分けた細い線 |
| Hidden | なし | なし |

端の原子のどちらかが Hidden なら、その結合は描画しません。異なるスタイルの原子間では、細い方の結合半径を使います。二重結合・三重結合は2本・3本の平行な円柱で描きます。半径・解像度・結合色・ライティングは通常の MoleditPy 設定に従い、他のプラグイン（Atom Colorizer など）で設定した色も反映されます。

新しい分子は Ball & Stick から始まります。現在の分子とは別の分子に置き換わると、スタイルはクリアされます。

-----

## 3. 行を選ぶと原子をハイライト

分子行または原子行を選択すると、3D ビュー上でその原子に黄色の半透明の殻が表示されます（3D Edit の選択表示と同じ見た目）。ハイライトは再描画のたびに描き直されます。パネルの行以外の空白をクリックするか、**Unselect** で選択とハイライトを解除します。

-----

## 4. 保存

スタイルは各原子の unique ID に紐づけてプロジェクトファイルに保存されるため、分子を再 embed したりプロジェクトを開き直したりしても、同じ原子にスタイルが残ります。スタイルのあるプロジェクト（またはこのスタイルを選択中に保存したプロジェクト）を開くと、自動的に **Molecule Styler** に切り替わり、3D Style セレクタでも選択状態になります。File ▸ New でスタイルはクリアされます。

-----

## 利用上の注意

**Custom CPK** は分子・原子ごとに **Size %** を指定できます。ファンデルワールス半径の10〜300%で、100%が CPK に対応します。小さい球の隙間は細いスティックで結びます。パネルの空白をクリックすると選択を解除します。

-----

## 5. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: Atom Colorizer](./Plugin-Atom-Colorizer-JP) — 原子ごとの色指定
- [プラグイン: Bond Colorizer](./Plugin-Bond-Colorizer-JP) — 結合ごとの色指定
- [プラグイン: Advanced Rendering](./Plugin-Advanced-Rendering-JP) — PBR・影などの 3D スタイル

-----

*このページは **Molecule Styler v0.6.0** を対象に、2026-10-19 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
