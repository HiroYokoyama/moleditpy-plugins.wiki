# Plugin: Animated XYZ Giffer (日本語)

**Animated XYZ Giffer** は、分子動力学（MD）シミュレーション、IRC（固有反応座標）経路、配座緩和計算などの複数フレームを含む連続XYZファイルを読み込み、3Dビューポートでのリアルタイム再生やアニメーションGIF書き出しを行うプラグインです。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) に同梱 (`plugins/Animated_XYZ_Giffer`) |
| 作者 | HiroYokoyama |
| 対応 OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー配置 | `File ▸ Animated XYZ Giffer...` |
| 追加依存パッケージ | `pillow` (アニメーションGIF保存時に必要。ビューポート再生のみなら追加不要) |

プラグイン全体のカタログは [Official Plugins (日本語)](./Official-Plugins-JP) を参照してください。

-----

## 1. 軌跡の読み込み

`File ▸ Animated XYZ Giffer...` を開きます。メインウィンドウで開いているファイルが `.xyz` か `.extxyz` なら、すぐに読み込みます。それ以外は **Load XYZ** をクリックします。

ファイルは、原子数、コメント行、原子の行からなるフレームが順に並んだ形式です。大きさは 256 MiB までです。フレームはメインの 3D ビューに 1 つずつ表示します。メインウィンドウの分子を置き換える前に確認します。プレイヤーを閉じると、表示中のフレームが残ります。

-----

## 2. 再生

- スライダーと `<<` / `>>` ボタンでフレームを移動します。**Play** / **Pause** で再生・一時停止します。
- **FPS**: 1～60（初期値 10）。**Loop Animation** は初期状態でオンです。
- 各フレームのコメント行（エネルギーなど）は、フレーム番号の下に表示します。

-----

## 3. 結合

- **Dynamic Bonds**（初期状態でオン）は、フレームごとに結合を判定し直します。反応や異性化に使います。
- オフにすると、最初のフレームの結合を保ちます。
- **Charge** は、二重結合や芳香族結合の判定に使う全電荷です。合う結合次数がなければ単結合で描き、その旨を表示します。
- 元素と読めないラベルはダミー原子（`*`）として表示し、一覧に出します。

-----

## 4. GIF の保存

**Save GIF** をクリックし、**FPS**、**Transparent Background**（背景透過）、**Loop Animation** を設定して、ファイルを選びます。画像の大きさは 3D ビューと同じです。GIF の速度は 1/100 秒単位で、最大 50 FPS です。実際の速度はダイアログに表示されます。保存には Pillow が必要で、ない場合はボタンが無効になります。

-----

## 5. 関連ページ

- [Official Plugins (日本語)](./Official-Plugins-JP) — 公式プラグインカタログ
- [Plugin: Rotation Giffer (日本語)](./Plugin-Rotation-Giffer-JP) — 分子の360度回転アニメーションGIF出力
- [Plugin: XYZ Editor (日本語)](./Plugin-XYZ-Editor-JP) — 生のXYZ座標の閲覧と手動編集
- [Plugin: High Resolution Imager (日本語)](./Plugin-High-Resolution-Imager-JP) — 静止画の高解像度キャプチャ

-----

*このページは **Animated XYZ Giffer v2026.12.24** を対象に、2026-12-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
