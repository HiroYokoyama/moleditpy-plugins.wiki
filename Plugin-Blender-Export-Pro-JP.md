# プラグイン: Blender Export Pro

**Blender Export Pro** は、[Blender](https://www.blender.org/) 向けのスタイリッシュで芸術的に変形された 3D シーン生成スクリプト（`bpy`）を出力するプラグインです。36 種類の豊富なプリセットと、MoleditPy 画面上で質感を事前確認できるライブプレビュー描画スタイルを備えています。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy_blender-export-pro`](https://github.com/HiroYokoyama/moleditpy_blender-export-pro) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `Extensions ▸ Blender Export Pro…`、`File ▸ Export ▸ Export to Blender Script (.py)…` / `Export to 3D Model (.glb / .usda)…`、3D スタイル `Blender Export Pro (Preview)` |
| 追加依存関係 | なし（MoleditPy 実行マシンに Blender がインストールされていなくても動作します） |

全カタログは [Official Plugins (JP)](./Official-Plugins-JP) を参照してください。

-----

## 1. Blender 本体のインストール不要なスクリプト生成

本プラグインは Blender の Python API（`bpy`）を用いたスタンドアロンな Python スクリプトを出力します：
- **MoleditPy 側で `bpy` のインポート不要**: テンプレート生成により動作するため、MoleditPy を実行している PC に Blender がインストールされていなくてもスクリプトを生成できます。
- **どこでもレンダリング**: 生成された `.py` スクリプトを Blender が導入されたマシンに持ち込み、`blender --background --python script.py` で即座にレンダリング、または Blender の Scripting 画面に貼り付けてシーンを編集できます。

-----

## 2. 36 種類の豊富なデザインプリセット

学術用途からポスター、グラフィックデザイン向けまで多彩なプリセットを標準搭載：
- **科学・標準系**: Classic Ball-and-Stick（結合色の2分割表示）、Space-Filling CPK（空間充填モデル）、Wire Model、Gradient Bonds（グラデーション結合）
- **アート・グラフィック系**: Toon Comic（アメコミ風）、Cute Cartoon、Chalkboard Sketch（黒板チョーク画風）、Paper Origami（折り紙風）、Low-Poly Toy（ローポリ玩具風）
- **マテリアル・質感系**: Glass Sculpture（ガラス彫刻）、Ice Crystal（氷結晶）、Claymation（粘土アニメ風）、Velvet Plush（ぬいぐるみ風）、Wax Crayon（クレヨン風）、Ceramic Figurine（陶器フィギュア）、Gummy Candy（グミ）
- **特殊ライティング系**: Neon Glow（ネオン発光）、Chrome Showroom（金属クロム）、Gold Jewelry（ゴールド宝飾品）、Copper Steampunk、Holographic Display、Disco Party
- **芳香環プレート表現**: Aromatic Plates、Stained Glass Rings、Hexagon Outlines、Glass Plate Rings（六角形プレートやリング外周チューブなど）

-----

## 3. ダイアログ

上部の **Quick Start**:
- **Style** でプリセットを選んで **Apply** を押します。プリセットは外観の設定を置き換えます。ラベル、水素の非表示、原子・結合・環ごとの設定、レンダリングと書き出しの設定は残ります。
- **Show in 3D View** でプレビューを表示し、**Standard View** で戻します。
- **Export Blender Script…** は `.py` スクリプトを書き出します。**Export 3D Model (.glb / .usda)…** は、Blender なしで使える glTF または USD モデルを書き出します。

**Advanced Settings** を開くと、次のタブがあります。
- **Atoms**: 原子の大きさ、色、形、非表示。選択した原子だけの設定もできます。
- **Bonds**: 結合の太さ、色、形、非表示。多重結合は `.glb` と `.usda` でも 2～3 本で描きます。1 本にするには **Render double/triple bonds** のチェックを外します。
- **Rings**: 環のプレートと、環ごとの設定。
- **Deformation**: ノイズ、曲げ、ねじれ、細分割、スムーズシェーディング。
- **Material**: 質感のプリセット、色、粗さ、元素ごとの色。`.glb` にも質感を書き出し、形式で表せないものはステータスバーに表示します。
- **Labels**: 原子ラベル。
- **Scene**: 照明、カメラ、ターンテーブルのフレーム数、背景または HDRI、レンダラー、サンプル数、解像度、画像の出力先。
- **Export Options**: 対象の Blender バージョン、シーンの消去、コレクション名、選択した原子だけの書き出し。
- **Preset Files**: 自分の設定を JSON で保存・読み込み、すべてを初期値に戻す。

原子・結合・環ごとの設定は、設定したときの分子に属します。原子が変わっている間は使いません。

-----

## 4. MoleditPy 内でのプレビュー

3D スタイル **Blender Export Pro (Preview)** で、書き出す前に仕上がりを確認できます。設定の変更はすぐに反映されます。床面、HDRI 画像、融合したメタボール、3 段以上の細分割は表示しません。

-----

## 5. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: Blender Export](./Plugin-Blender-Export-JP) — 標準的な Ball-and-Stick Blender エクスポーター
- [プラグイン: POV-Ray Export](./Plugin-POV-Ray-Export-JP) — POV-Ray レイトレーシング出力
- [プラグイン: High Resolution Imager](./Plugin-High-Resolution-Imager-JP) — 3D ビューアからの超高解像度静止画出力

-----

*このページは **Blender Export Pro v2.1.0** を対象に、2026-12-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
