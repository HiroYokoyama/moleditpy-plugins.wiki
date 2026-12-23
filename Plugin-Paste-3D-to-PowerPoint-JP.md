# プラグイン: Paste 3D to PowerPoint

**Paste 3D to PowerPoint** は、MoleditPy の 3D 表示を **PowerPoint の 3D モデル**としてクリップボードにコピーするプラグインです。PowerPoint で Ctrl+V を押すと、スライド上で回転できる 3D モデルとして貼り付けられます。PowerPoint の「ターンテーブル」アニメーションを付ければ、スライドショー中に回転させることもできます。オフラインで動き、発表時にアドインは不要で、PowerPoint を外部から操作することもありません。

> [!WARNING]
> **v1.0.1 以前をお使いの方は v1.0.2 へ更新してください。** 以前のバージョンでは、カラーマップの付いた面（ESP マップ、NICS の平面やプローブ球など）が、メッセージなしで単色で貼り付け・書き出しされていました。該当するスライドとファイルは作り直してください。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy_paste_3d_to_powerpoint`](https://github.com/HiroYokoyama/moleditpy_paste_3d_to_powerpoint) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL（クリップボードへのコピーは Windows のみ。§5 参照） |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `Export ▸ Copy 3D to PowerPoint`、`Export ▸ Export 3D Scene as glTF (.glb)...`、`Settings ▸ Paste 3D to PowerPoint...` |
| 追加依存関係 | なし（MoleditPy 本体に含まれる NumPy、PyVista、PySide6 のみ） |

全カタログは [Official Plugins (JP)](./Official-Plugins-JP) を参照してください。

-----

## 1. 書き出せるもの

3D 表示に描かれているものをそのまま取り出すので、他のプラグインの表示も、プラグインごとの対応なしで書き出せます。

- **分子:** どの 3D スタイルでも書き出せます。元素ごとの色や、半分ずつ色の違う結合も保ちます。
- **[CIF Viewer](./Plugin-CIF-Viewer-JP) の結晶:** 単位格子の線や軸線は、管（チューブ）にして書き出します。
- **軌道などの等値面:** cube ビューアで表示した等値面を、半透明のまま書き出します。
- **その他:** 他のプラグインが 3D 表示に追加したメッシュも書き出します。カラーマップの付いた面は色を保ちます（1.0.2）。

貼り付けたモデルは、画面の向き・色・光沢・透明度を保ちます。PowerPoint には透視投影のカメラしかないため、平行投影の画面は狭い視野角（既定 10°）で再現します。

文字ラベル、2D のオーバーレイ、点表示、ボリューム表示はメッシュを持たないため書き出しません。書き出さなかった数はステータスバーに表示されます。[Large System Viewer](./Plugin-Large-System-Viewer-JP) が描く原子と結合にもメッシュがないため書き出せず、その旨を表示します（1.0.3）。

-----

## 2. 使い方

1. MoleditPy の 3D 表示を、見せたい向きに回します。
2. `Export ▸ Copy 3D to PowerPoint` を選びます。エクスポートボタンのメニューにもあります。
3. PowerPoint で Ctrl+V を押します。貼り付けたモデルは、ドラッグでスライド上で回転できます。
4. 回転させたい場合は、モデルを選んで **アニメーション ▸ ターンテーブル** を選び、**繰り返し** を「スライドの最後まで」にします。アニメーションはスライド側の設定なので、クリップボードでは運べません。

`Export ▸ Export 3D Scene as glTF (.glb)...` を使うと、同じモデルをファイルに保存できます。PowerPoint では **挿入 ▸ 3D モデル ▸ このデバイス** で挿入します。他の glTF ビューアでも開けます。

-----

## 3. 設定

`Settings ▸ Paste 3D to PowerPoint...` で設定画面が開きます。変更はすぐに保存され、以降のコピーすべてに使われます。

| 設定 | 既定値 | 説明 |
| :--- | :--- | :--- |
| 光源（Light rig） | 白色 3 灯（Neutral white: key, fill, rim） | 「PowerPoint default」は PowerPoint 標準の暖色・寒色の光源で、明るめに見えます。「Single white key light」は白色 1 灯で、図版向きの平らな陰影になります。 |
| 明るさ（Brightness） | 100 % | 光源すべての強さをまとめて変えます（10〜300 %）。 |
| 平行投影のときの視野角 | 10° | 小さいほど平らな見え方になります。透視投影の画面は、その画面の視野角のまま貼ります。 |
| 貼り付けサイズ（Pasted size） | 360 pt | 貼り付けたときの枠の幅と高さです。 |
| 線の色の置き換え | オフ（#404040） | 線から作った管の色を置き換えます。白い単位格子線を、白いスライドでも見えるようにするためのものです。色付きの軸線も同じ色になります。 |

光源・視野角・サイズはクリップボードへのコピーにだけ効きます。`.glb` ファイルにはカメラや光源の情報が入らないため、ファイルへの書き出しに効くのは線の色だけです。

-----

## 4. 貼り付けの仕組み

クリップボードには 3 つの形式を同時に載せます。貼り付け先は、その中から自分が扱える最も情報の多い形式を使います。

| 形式 | 使われる場面 |
| :--- | :--- |
| `Art::GVML ClipFormat` | PowerPoint などの Office アプリ。設定どおりのカメラ・視野角・光源付きの 3D モデルになります。 |
| `model/gltf-binary` | glTF モデルをそのまま受け付けるアプリ。カメラは既定のままです。 |
| ビットマップ画像 | 3D に対応していないアプリ。 |

色は、glTF の決まりに従って sRGB からリニアに変換して書き出します。この変換をしないと、PowerPoint で色が白っぽくなります。

-----

## 5. 対応環境についての注意

- **クリップボードへのコピーは Windows 専用です。** Office のクリップボード形式を Windows の形式名で書き込んでいるためです。Mac 版 Office は別の形式名を使っており、このバージョンでは対応していません。
- macOS や Linux では、`Export ▸ Export 3D Scene as glTF (.glb)...` でファイルに保存し、PowerPoint で挿入してください。
- Windows で作ったスライドは、Mac 版 PowerPoint でもそのまま再生できます。

-----

## 6. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: CIF Viewer](./Plugin-CIF-Viewer-JP) — 貼り付けられる結晶構造の表示
- [プラグイン: Cube File Viewer](./Plugin-Cube-File-Viewer-JP) — 貼り付けられる軌道・電子密度の表示
- [プラグイン: High Resolution Imager](./Plugin-High-Resolution-Imager-JP) — 3D 表示の静止画出力
- [プラグイン: glTF Exporter](./Plugin-glTF-Exporter-JP) — glTF 書き出しのみ（`.gltf` 形式とカメラ付き）
- [プラグイン: Rotation Giffer](./Plugin-Rotation-Giffer-JP) — 3D モデルを扱えないソフト向けの回転 GIF

-----

*このページは **Paste 3D to PowerPoint v1.0.3** を対象に、2026-12-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
