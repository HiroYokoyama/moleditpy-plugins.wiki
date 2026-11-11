# プラグイン: GAMESS Input Generator

> **引退しました。** このプラグインは Plugin Installer に表示されなくなりました。後継の [GAMESS Input Generator Pro](https://github.com/HiroYokoyama/moleditpy_gamess_input_generator_pro) を使用してください。インストール済みの場合、Plugin Installer に移行先として表示されます。以下は旧版の記録です。

**GAMESS Input Generator** は、MoleditPy の 3D 分子構造から量子化学計算パッケージ [GAMESS (US)](https://www.msg.chem.iastate.edu/gamess/) の入力ファイル（`.inp`）を生成するプラグインです。標準的な計算タスク、SCF 波動関数、DFT 汎関数、基底関数の設定とリアルタイムプレビューを提供します。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) 内に同梱 (`plugins/Gamess_Input_Generator`) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9, <3.15` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `Plugins ▸ GAMESS Input Generator...` |
| 追加依存関係 | なし（MoleditPy 環境の RDKit, PySide6 を使用） |

全カタログは [Official Plugins (JP)](./Official-Plugins-JP) を参照してください。

-----

## 1. 計算タイプと SCF 制御

- **計算タイプ (`$CONTRL` 内の `RUNTYP`)**:
  - `ENERGY`: 一点 SCF / DFT エネルギー計算。
  - `OPTIMIZE`: 平衡構造最適化。
  - `HESSIAN`: 振動数解析および熱力学諸量の計算。
  - `GRADIENT`: 原子核に働くエネルギー勾配の計算。
  - `SADPOINT`: 遷移状態（鞍点構造）探索。
- **SCF タイプ (`$CONTRL` 内の `SCFTYP`)**:
  - `RHF`: 閉殻系向け制限ハートリー・フォック法。
  - `UHF`: 開殻系向け非制限ハートリー・フォック法。
  - `ROHF`: 制限開殻ハートリー・フォック法。
  - `GVB`: 一般化原子価結合法。
  - `MCSCF`: 多配置自己無撞着場法。
- **DFT 汎関数 (`$DFT` 内の `DFTTYP`)**: B3LYP, PBE, PBE0, BLYP, CAM-B3LYP, M06-2X などの標準的な GGA・ハイブリッド汎関数。

-----

## 2. 基底関数の設定 ($BASIS)

GAMESS 内蔵の各種基底関数をサポートしています：
- **Pople 系基底関数**: `N31`（例: 6-31G, 6-31G(d), 6-31+G(d,p)）および `N21`（例: 3-21G）。
- **最小・スレーター基底系**: `STO`（STO-3G）, `MINI`, `MIDI`。
- **Triple-Zeta 系**: `TZV`（Triple-Zeta Valence）。
- **分極関数・びまん関数**: 分極関数（`NPFUNC`）やびまん関数（`NDFUNC`）の付加をチェックボックスで設定可能。

-----

## 3. 座標グループ ($DATA) とプリセット機能

- **座標フォーマット**: C1 点群対称性を指定した標準的な `$DATA` ブロックを出力し、各原子の元素記号、原子番号、オングストローム単位の直交座標（`COORD=CART`）を整然と書き出します。
- **ユーザープリセット**: よく使う計算タイプや基底関数の組み合わせを名前付きプリセットとして保存可能。
- **リアルタイムプレビュー**: 入力デッキの完成形を編集しながら確認できます。

-----

## 利用上の注意

一重項には RHF、開殻には UHF または ROHF を使います。GVB/MCSCF には追加の波動関数ブロックが必要です。出力時に基底と NGAUSS の組み合わせ、分極関数の数を確認します。

-----

## 4. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: MOPAC Input Generator](./Plugin-MOPAC-Input-Generator-JP) — 半経験的計算入力作成
- [プラグイン: NWChem Input Generator](./Plugin-NWChem-Input-Generator-JP) — NWChem 入力作成
- [プラグイン: Job Manager](./Plugin-Job-Manager-JP) — クラスタへの計算ジョブ投入

-----

*このページは **GAMESS Input Generator v2026.10.19** を対象に、2026-10-19 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
