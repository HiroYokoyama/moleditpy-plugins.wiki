# プラグイン: Step Optimizer

**Step Optimizer** は、力場による構造最適化の各反復ステップを MoleditPy の 3D ビューア上にリアルタイムでコマ送りアニメーション表示し、分子の構造緩和過程を視覚的に観察しながら途中で停止・調整できるようにするインタラクティブ最適化プラグインです。

> [!WARNING]
> **v2026.10.19 以前をお使いの方は v2026.12.24 へ更新してください。** 別々の分子の間の力を計算していなかったため、分子どうしがすり抜けることがありました。錯体や二量体は最適化し直してください。既定の力場は本体の設定に合わせるようになりました。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) 内に同梱 (`plugins/Step_Optimizer`) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `3D Edit ▸ Step Optimizer...` |
| 追加依存関係 | なし（MoleditPy 環境の RDKit, PySide6 を使用） |

全カタログは [Official Plugins (JP)](./Official-Plugins-JP) を参照してください。

-----

## 1. 1ステップごとの構造緩和アニメーション

通常の「3D 最適化」機能はバックグラウンドで数百ステップの反復計算を完了させてから結果を一括反映しますが、Step Optimizer はその内部ループを直接可視化します：
- **フレームごとの描画更新**: 勾配法による最適化計算の各ステップ（または指定ステップごと）に 3D 座標を更新。
- **緩和経路の観察**: 立体障害の反発による結合角の広がり、環構造の反転、分子内水素結合の形成プロセスを手に取るように確認できます。
- **早期介入**: 構造が意図しない不適切な局所極小（ローカルミニマム）や裏返った配座へ向かい始めた場合、即座に停止して初期構造を修正できます。

-----

## 2. 操作パネルと再生制御

- **ステップ間隔の設定**: 1フレームの描画更新あたりに計算する勾配ステップ数（例: 1ステップ, 5ステップ, 10ステップ）を調整可能。
- **再生 / 一時停止 / 1コマ送り**:
  - **Play（連続再生）**: 指定した速度で自動的に最適化をコマ送り進行。
  - **Pause（一時停止）**: 途中でいつでも停止して中間構造を 360 度回転・観察。
  - **Step（1コマ送り）**: ボタンを押すごとに正確に 1 ステップだけ最適化を進める。
- **力場の選択**: MMFF94s、MMFF94、UFF。最初は MoleditPy 本体の設定に合わせます。
- **エネルギーのリアルタイム表示**: 各ステップにおける力場ポテンシャルエネルギー（$\mathrm{kcal/mol}$）を随時表示。

-----

## 利用上の注意

対象分子の置き換え・クリア、またはダイアログの終了で最適化を停止します。**Stop** の後の **Esc** では結果を残します（2026.12.24）。

-----

## 3. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: Conformational Search](./Plugin-Conformational-Search-JP) — 自動配座異性体探索
- [プラグイン: Complex Molecule Untangler](./Plugin-Complex-Molecule-Untangler-JP) — モンテカルロ法による衝突解消
- [プラグイン: xTB Optimizer](./Plugin-xTB-Optimizer-JP) — 半経験的量子力学による高精度最適化

-----

*このページは **Step Optimizer v2026.12.24** を対象に、2026-12-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
