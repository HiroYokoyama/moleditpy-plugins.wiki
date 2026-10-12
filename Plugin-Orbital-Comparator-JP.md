# プラグイン: Orbital Comparator

**Orbital Comparator** は、最大4つの Gaussian Cube ファイル（`.cube`, `.cub`）を同時に読み込み、独立した等値面閾値（アイソバリュー）、カラー、不透明度、表示／非表示を設定して MoleditPy の 3D ビューア内で重ね合わせ比較できるプラグインです。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) 内に同梱 (`plugins/Orbital_Comparator`) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応Python | `>=3.9, <3.15` |
| メニュー位置 | `Plugins ▸ Orbital Comparator...` |
| 追加依存関係 | なし（MoleditPy 環境の PyQt6, NumPy, PyVista を使用） |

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

## 4. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: Cube File Viewer](./Plugin-Cube-File-Viewer-JP) — 標準の単一 Cube ビューア
- [プラグイン: Mapped Cube Viewer](./Plugin-Mapped-Cube-Viewer-JP) — 等値面へのスカラー値マッピング
- [プラグイン: Gaussian MO Analyzer](./Plugin-Gaussian-MO-Analyzer-JP) — `.fchk` からのオンザフライ分子軌道可視化

-----

## 現在の動作とデータの扱い

上部のスロット選択で、どの Cube の分子構造を使うか選びます。**Load Structure** は比較画面を開いたまま、その Cube の構造をインポートします。**Refresh** はローブを描き直し、カメラを合わせ直します。各スロットはヘッダーから読んだグリッド、原子数、単位を表示します。不正な Cube への置き換え時は以前のスロットデータを保持し、有限性の検証と256 MiB／2,000,000点の読み込み制限を使用します。

-----

*このページは **Orbital Comparator v2026.10.13** を対象に、2026-10-12 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
