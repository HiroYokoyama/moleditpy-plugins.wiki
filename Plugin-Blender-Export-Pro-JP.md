# プラグイン: Blender Export Pro

**Blender Export Pro** は、[Blender](https://www.blender.org/) 向けのスタイリッシュで芸術的に変形された 3D シーン生成スクリプト（`bpy`）を出力するプラグインです。36 種類の豊富なプリセットと、MoleditPy 画面上で質感を事前確認できるライブプレビュー描画スタイルを備えています。

> [!WARNING]
> **v2.0.2 以前をお使いの方は v2.0.3 へ更新してください。** 次のものは書き出し直してください。金属・ガラス・発光の質感を付けた `.glb` と `.usda`（質感が抜けていました）、色が薄すぎたスクリプト、選択した原子だけを番号ラベル付きで書き出したスクリプト（番号が誤っていました）、原子・結合・環ごとの大きさや色、非表示を設定したあとに原子を削除して書き出したもの。スタイル付きプレビューの表示中に、最適化のあとで測った距離と角度は、古い座標の値でした。書き出した絵の見え方は以前と変わります。色が濃くなり、照明は分子の大きさに合わせて強くなります。
>
> **v2.0.1 以前をお使いの方は v2.0.2 へ更新してください。** 以前のバージョンでは、`.glb` と `.usda` で二重・三重・芳香族結合が単結合として書かれ、Blender スクリプトでは原子ごとの色が消えるか同じ元素の全原子に広がっていました。また、パネルを開いたことがあると、プロジェクトに保存されたスタイルが前のプロジェクトの値で上書きされることがありました。該当するモデルとスクリプトは書き出し直し、上書きされたスタイルは設定して保存し直してください。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy_blender-export-pro`](https://github.com/HiroYokoyama/moleditpy_blender-export-pro) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `Extensions ▸ Blender Export Pro...`（および 3D 描画スタイル `Blender Export Pro (Preview)`） |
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

## 3. 詳細な設定パネル

タブ別に細やかなシーン調整が可能です：
- **Presets**: プリセットの選択・プレビュー、独自設定の JSON 保存・読み込み。プリセットを読み込むと外観の設定はすべて置き換わり、前のプリセットの設定は残りません（2.1.0）。
- **Atoms**: 原子の半径スケーリング、ポリゴン分割数、頂点ベベル、有機的な変形原子・結合・環ごとの設定は、設定したときの分子に属し、原子が変わっている間は使いません（2.0.3）。
- **Bonds**: 結合シリンダーの太さ、2色分割、テーパー、曲線スプライン結合多重結合は `.glb` と `.usda` でも 2〜3 本で描きます（2.0.2）。1 本にするには **Render double/triple bonds** のチェックを外します。
- **Deformation**: ランダムな歪み、格子変形（スカッシュ＆ストレッチ）、手描き風の揺らぎノイズ
- **Material**: Principled BSDF シェーダー設定、ラフネス、メタリック、サブサーフェス・スキャッタリング（SSS）、透過・屈折ガラス、放射光、輪郭線（Toon アウトライン）`.glb` にも質感を書き出し、形式で表せないものはステータスバーに表示します（2.0.3）。
- **Scene & Export**: カメラ焦点距離、スタジオ照明（3点照明）、HDRI 環境光、レンダラー選択（Eevee / Cycles）、出力解像度

-----

## 4. MoleditPy 内でのリアルタイムプレビュー

本プラグインを導入すると、MoleditPy の 3D スタイル一覧に **Blender Export Pro (Preview)** が追加されます。Blender を起動することなく、原子サイズ比率、結合の分割色、芳香環プレートの幾何形状を PyVista 画面上でインタラクティブに確認しながらデザインを追い込めます。2.1.0 からは、粗さ、曲げ、ねじれ、細分割、背景も表示します。床面、HDRI 画像、融合したメタボールは表示しません。

-----

## 5. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: Blender Export](./Plugin-Blender-Export-JP) — 標準的な Ball-and-Stick Blender エクスポーター
- [プラグイン: POV-Ray Export](./Plugin-POV-Ray-Export-JP) — POV-Ray レイトレーシング出力
- [プラグイン: High Resolution Imager](./Plugin-High-Resolution-Imager-JP) — 3D ビューアからの超高解像度静止画出力

-----

*このページは **Blender Export Pro v2.1.0** を対象に、2026-12-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
