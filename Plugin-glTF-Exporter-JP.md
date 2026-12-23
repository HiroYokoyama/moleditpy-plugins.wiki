# プラグイン: glTF Exporter

**glTF Exporter** は、MoleditPy の 3D 表示を **glTF 2.0** モデルとして保存します。glTF は Blender、PowerPoint、Windows の 3D ビューアー、Web ビューアーなど多くの 3D ソフトが読めるオープンな形式です。画面の色・光沢・透明度を保ち、現在のカメラも書き込みます。

> [!WARNING]
> **v1.0.1 以前をお使いの方は v1.0.2 へ更新してください。** 以前のバージョンでは、カラーマップの付いた面（ESP マップ、NICS の平面やプローブ球など）が、メッセージなしで単色で書き出されていました。該当するシーンは書き出し直してください。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy_gltf_exporter`](https://github.com/HiroYokoyama/moleditpy_gltf_exporter) |
| 作者 | HiroYokoyama |
| 対応 OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応 MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニューの場所 | `Export ▸ Export 3D Scene as glTF...` |
| 追加の依存関係 | MoleditPy に含まれるもの以外なし（NumPy、PyVista、PySide6） |

プラグインの一覧は [公式プラグイン](./Official-Plugins-JP) を参照してください。

-----

## 1. 書き出せるもの

3D 表示に描かれているものをそのまま取り込むため、プラグインごとの対応なしに他のプラグインとも組み合わせられます。

- **分子**: どの 3D スタイルでも、元素色と色分けされた結合を含めて書き出します。
- **[CIF Viewer](./Plugin-CIF-Viewer-JP) の結晶**: 単位格子の線や軸は管（チューブ）になります。
- **軌道などの等値面**: cube ビューアーの表示を透明度ごと書き出します。
- **その他のメッシュ**: プラグインが 3D 表示に追加したもの。カラーマップの付いた面は色を保ちます（1.0.2）。

線とワイヤーフレームは、画面上の太さの管になります。色は sRGB から glTF が求める線形値に変換するため、白っぽく褪せて見えることはありません。

文字ラベル、2D オーバーレイ、点スプライト、ボリュームレンダリングにはメッシュがないため書き出されません。省いた数はステータスバーに表示されます。[Large System Viewer](./Plugin-Large-System-Viewer-JP) が描く原子と結合にもメッシュがないため書き出せず、その旨を表示します（1.0.3）。

-----

## 2. 使い方

1. MoleditPy の 3D 表示を回転・拡大して、見せたい向きにします。
2. `Export ▸ Export 3D Scene as glTF...` を選びます。Export ボタンのドロップダウンにもあります。
3. ファイルダイアログの種類で形式を選んで保存します。

| 形式 | ファイル |
| :--- | :--- |
| glTF Binary（`.glb`） | コンパクトなバイナリ 1 ファイル。既定。 |
| glTF, single file（`.gltf`） | 形状を埋め込んだ JSON テキスト。テキストを扱うツール向け。 |

ファイル名の末尾に `.glb` または `.gltf` と入力しても形式を選べます。

-----

## 3. カメラと単位

モデルは MoleditPy の画面と同じく、+X が右、+Y が上、+Z が手前になるよう回転して書き出します。ファイルには *MoleditPy view* というカメラも含まれます。

- 透視投影の画面では、同じ画角の **透視カメラ**
- 平行投影の画面では、同じ高さの **正投影カメラ**

Blender など glTF のカメラを使うソフトでは（アクティブカメラに設定すると）MoleditPy と同じ見え方になります。カメラを使わないビューアーでも、正面すなわち同じ向きから表示されます。

glTF の 1 単位は 1 Å です。別の大きさが必要なら、読み込み先のソフトで拡大・縮小してください。

-----

## 4. Paste 3D to PowerPoint との関係

[Paste 3D to PowerPoint](./Plugin-Paste-3D-to-PowerPoint-JP) は同じ取り込みコードを使い、`.glb` の保存もできます。PowerPoint へ貼り付けるならそちらを、ファイルだけが必要ならこのプラグインを使ってください。こちらは `.gltf` 形式とカメラを追加し、設定項目はありません。

-----

## 5. 関連ページ

- [公式プラグイン](./Official-Plugins-JP) — プラグインの一覧
- [プラグイン: Paste 3D to PowerPoint](./Plugin-Paste-3D-to-PowerPoint-JP) — PowerPoint のスライドに 3D モデルを貼り付け
- [プラグイン: Blender Export](./Plugin-Blender-Export-JP) — 分子を再構築する Blender スクリプト
- [プラグイン: High Resolution Imager](./Plugin-High-Resolution-Imager-JP) — 3D 表示の静止画出力

-----

*このページは **glTF Exporter v1.0.3** を対象に、2026-12-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
