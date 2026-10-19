# プラグイン: VDW Radii Overlay

**VDW Radii Overlay** は、MoleditPy の 3D ビューア（PyVista）において、個別の球を描画するのではなく、分子全体を包み込む滑らかな結合型ファンデルワールス（vdW）表面エンベロープを生成する 3D レンダリングスタイルプラグインです。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) 内に同梱 (`plugins/VDW_Radii_Overlay`) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9, <3.15` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | ツールバーの **3D 表示スタイル (Rendering Style)** ドロップダウンから選択 |
| 追加依存関係 | なし（MoleditPy 環境の PyVista, NumPy, PySide6 を使用） |

全カタログは [Official Plugins (JP)](./Official-Plugins-JP) を参照してください。

-----

## 1. 結合されたファンデルワールス表面エンベロープ

原子ごとに個別の球が交差する従来の CPK 空間充填モデルとは異なり：
- **結合ユニオンメッシュ**: 各原子の vdW 半径球を滑らかに融合した一体型の包絡表面（エンベロープ）を生成。
- **半透明オーバーレイ**: ボール＆スティックモデルの外側に半透明の皮膚のように重ねて描画されるため、内部の結合骨格トポロジーと分子外縁の立体的な嵩高さを同時に視認できます。

-----

## 2. 操作方法と活用

- **スタイルセレクターから直接起動**: ツールバーの 3D スタイル選択ボックスに「VDW Radii Overlay」が自動登録され、別ウィンドウを開くことなく即座に適用可能。
- **立体衝突や結合ポケットの確認**: リガンドの空隙への適合性や、置換基同士の立体反発領域を一目で把握できます。

-----

## 3. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: Advanced Rendering](./Plugin-Advanced-Rendering-JP) — 物理ベースレンダリングと深度制御
- [プラグイン: Atom Colorizer](./Plugin-Atom-Colorizer-JP) — 原子のカスタム着色

-----

*このページは **VDW Radii Overlay v2026.10.19** を対象に、2026-10-19 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
