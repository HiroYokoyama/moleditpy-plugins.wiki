# Plugin: Animated XYZ Giffer (日本語)

**Animated XYZ Giffer** は、分子動力学（MD）シミュレーション、IRC（固有反応座標）経路、配座緩和計算などの複数フレームを含む連続XYZファイルを読み込み、3Dビューポートでのリアルタイム再生やアニメーションGIF書き出しを行うプラグインです。

> [!WARNING]
> **v2026.10.31 以前をお使いの方は v2026.12.23 へ更新してください。** 以前のバージョンでは、`CL`、`FE`、`C1`、`6` などのラベルの原子がメッセージなしで炭素として描かれ、イオンの結合や形式電荷も誤ることがありました。誤った分子はメインウィンドウにも入っていました。該当するファイルから作った GIF と構造は作り直してください。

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

## 1. 主な機能と再生コントロール

- **マルチフレームXYZの読み込み**: 連続する原子数・コメント行・座標ブロックからなる `.xyz` または `.extxyz` 形式をシームレスにパースします。
- **再生コントロールパネル**:
  - **フレーム移動**: スライダーおよび1コマ送りボタン（`<<` / `>>`）による任意のフレームジャンプ。
  - **リアルタイム再生**: 再生／一時停止切り替え、1〜60 FPSの自由なフレームレート指定。
  - **ループ再生**: プレゼンテーションや確認に便利なアニメーションループ。
  - **コメント行表示**: XYZヘッダーのコメント行に記録されたエネルギーやステップ情報をリアルタイム表示。
- **動的結合再計算（Dynamic Bonds）**:
  - **Dynamic Bonds 有効**: 各フレームで原子間距離に基づいて結合を再判定。化学反応、結合解離・生成、異性化などの追跡に最適です。**Charge** は二重結合や芳香族結合の判定に使う全電荷です。合う結合次数がなければ単結合で描き、その旨を表示します。元素と読めないラベルはダミー原子（`*`）として表示し、一覧に出します（2026.12.23）。
  - **Dynamic Bonds 無効**: 初期フレームの結合トポロジーを維持したまま原子座標のみを更新。
- **アニメーションGIF出力**:
  - Pillow を利用して現在の3D軌跡を直接 `.gif` アニメーションとして書き出し可能。

-----

## 2. 基本的な操作手順

1. `File ▸ Animated XYZ Giffer...` を開きます（既にメインウィンドウでXYZを開いている場合は自動検出されます）。
2. 別の軌跡ファイルを読み込む場合は **Load XYZ** をクリックします。
3. **FPS** スピンボックスで再生速度を調整し、化学反応などで結合が組み変わる場合は **Dynamic Bonds** にチェックを入れます。
4. **Play** を押して3Dビューポート上でアニメーションを確認します。
5. **Save GIF** を押して発表・スライド用のアニメーションGIFファイルを保存します。

-----

## 利用上の注意

XYZ 軌跡は3Dビューアーで1フレームずつ再生します。メインウィンドウの分子を置き換える前に確認します。GIF の速度は 1/100 秒単位で最大 50 FPS です。実際の速度を表示します（2026.12.24）。

-----

## 3. 関連項目

- [Official Plugins (日本語)](./Official-Plugins-JP) — 公式プラグインカタログ
- [Plugin: Rotation Giffer (日本語)](./Plugin-Rotation-Giffer-JP) — 分子の360度回転アニメーションGIF出力
- [Plugin: XYZ Editor (日本語)](./Plugin-XYZ-Editor-JP) — 生のXYZ座標の閲覧と手動編集
- [Plugin: High Resolution Imager (日本語)](./Plugin-High-Resolution-Imager-JP) — 静止画の高解像度キャプチャ

-----

*このページは **Animated XYZ Giffer v2026.12.24** を対象に、2026-12-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
