# プラグイン: Orbital Comparator

**Orbital Comparator** は、最大4つの Gaussian Cube ファイル（`.cube`, `.cub`）を同時に読み込み、独立した等値面閾値（アイソバリュー）、カラー、不透明度、表示／非表示を設定して MoleditPy の 3D ビューア内で重ね合わせ比較できるプラグインです。

> [!WARNING]
> **v2026.11.05 以前をお使いの方は v2026.12.24 へ更新してください。** 軌道が複数入ったファイルでは、常に最初の軌道を表示していました。未保存の確認で **Cancel** を押した後や **File > New** の後に、別の分子の上に軌道が描かれることもありました。該当する図を確認してください。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) 内に同梱 (`plugins/Orbital_Comparator`) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `Plugins ▸ Orbital Comparator...` |
| 追加依存関係 | なし（MoleditPy 環境の PySide6, NumPy, PyVista を使用） |

全カタログは [Official Plugins (JP)](./Official-Plugins-JP) を参照してください。

-----

## 1. 最大4軌道の並列・重ね合わせ比較

- **4スロット同時読み込み**: 最大4つの独立した `.cube` ファイル（スロット 1〜4）を同一の 3D 空間へ同時にロード可能。
- **スロットごとの独立パラメータ制御**:
  - 正・負のローブに対する独立カラー設定（青／赤、シアン／マゼンタ、橙／紫など自由に変更可能）
  - 各軌道ごとのアイソバリュー（等値面閾値）スライダー
  - 各軌道ごとの不透明度（オパシティ）スライダー
  - チェックボックスによる瞬時の表示／非表示切り替え

-----

## 2. 主な活用場面

- **HOMO と LUMO の空間的重なり比較**: 光化学反応や電荷移動（CT）錯体において、最高被占軌道と最低空軌道の広がりや節面位置の重なり具合を直接検証。
- **フロンティア軌道相互作用**: 遷移状態やかご状錯体におけるドナー・アクセプター間の軌道相互作用を可視化。
- **スピン密度と SOMO の比較**: ラジカル分子における不対電子の単一占有分子軌道（SOMO）と、全スピン密度の空間分布を重ね合わせて比較。
- **励起状態の解析**: 自然遷移軌道（NTO）や電子・ホール密度の空間分布比較。

-----

## 3. カメラ同期と表示制御

- **完全同期カメラ**: 同一ビューア内に展開されるため、視点の回転、パン、拡大・縮小がすべての等値面に同期して適用され、位置合わせのズレが生じません。
- **メッシュスタイルの個別設定**: 各スロットごとにソリッド曲面やワイヤーフレーム表示を選択できます。

-----

## 利用上の注意

スロットを選択して使用する Cube の分子構造を指定します。**Load Structure** で構造を取り込み、**Refresh** でローブとカメラを更新します。各スロットにグリッド、原子数、単位を表示します。Cube は256 MiB、10,000,000点まで読み込めます。軌道やデータが複数あるファイルでは、表示するものを選べます。未保存の構造を置き換える前には確認します（2026.12.24）。

-----

## 4. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: Cube File Viewer](./Plugin-Cube-File-Viewer-JP) — 標準の単一 Cube ビューア
- [プラグイン: Mapped Cube Viewer](./Plugin-Mapped-Cube-Viewer-JP) — 等値面へのスカラー値マッピング
- [Gaussian Result Analyzer](https://github.com/HiroYokoyama/moleditpy_gaussian_result_analyzer) — Gaussian の出力と `.fchk` からの分子軌道可視化

-----

*このページは **Orbital Comparator v2026.12.24** を対象に、2026-12-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
