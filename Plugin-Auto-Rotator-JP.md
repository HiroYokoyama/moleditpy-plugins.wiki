# プラグイン: Auto Rotator

**Auto Rotator** は、MoleditPy の 3D ビューアを自動的かつ滑らかに回転させ続けるプラグインです。絶対座標軸や現在の視線軸を中心にカメラを連続公転させ、学会発表やデモ、分子構造の全方位確認を支援します。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy_auto_rotator`](https://github.com/HiroYokoyama/moleditpy_auto_rotator) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `View ▸ Auto Rotator...` |
| 追加依存関係 | なし（MoleditPy 環境の PyVista, PySide6 を使用） |

全カタログは [Official Plugins (JP)](./Official-Plugins-JP) を参照してください。

-----

## 1. カメラ公転メカニズム

原子の座標データを書き換える方式とは異なり、**カメラを注視点の周りに回します**。
- **幾何構造の完全保存**: 原子の座標値や結合情報などの分子実体は一切変更されません。
- **照明の安定性**: 光源と分子の幾何関係が保たれ、回転中に不自然な影の反転やハイライトのちらつきが発生しません。
- **ハンズフリー確認**: 巨大錯体やタンパク質リガンド結合部位などを、マウス操作なしで全方位から観察できます。

-----

## 2. 6種類の回転軸

用途に応じて6つの回転軸を選択できます：
- **絶対全体軸 (Global Axes)**: ワールド座標系の直交3軸（$X, Y, Z$）を中心とした回転
- **相対視線軸 (View Axes)**: 現在のカメラアングルを基準とした回転：
  - **方位角 (Azimuth / Yaw)**: カメラの上向きベクトルを中心とした水平スピン
  - **仰角 (Elevation / Pitch)**: カメラの横軸を中心とした縦回転
  - **ロール (Roll)**: 視線そのものを軸とした回転

-----

## 3. 操作と制御

- **Speed**: 毎秒 -360～360 度（初期値 45）。負の値で逆回転します。
- **Start / Stop**: いつでも回転を開始・停止できます。**Close** ボタンか **Esc** キーで、回転を止めてウィンドウを閉じます。

-----

## 4. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: Rotation Giffer](./Plugin-Rotation-Giffer-JP) — 3D 回転アニメーションをループ GIF として書き出し
- [プラグイン: Camera Position Setter](./Plugin-Camera-Position-Setter-JP) — 3D カメラアングルのブックマーク・再現

-----

*このページは **Auto Rotator v2.0.3** を対象に、2026-12-26 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
