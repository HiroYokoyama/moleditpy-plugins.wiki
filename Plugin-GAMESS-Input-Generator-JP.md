# プラグイン: GAMESS Input Generator

> **引退しました。** このプラグインは Plugin Installer に表示されなくなりました。後継の [GAMESS Input Generator Pro](https://github.com/HiroYokoyama/moleditpy_gamess_input_generator_pro) を使用してください。インストール済みの場合、Plugin Installer に移行先として表示されます。以下は旧版の記録です。

**GAMESS Input Generator** は、MoleditPy の 3D 分子構造から量子化学計算パッケージ [GAMESS (US)](https://www.msg.chem.iastate.edu/gamess/) の入力ファイル（`.inp`）を生成するプラグインです。よく使う計算タイプ、SCF タイプ、DFT 汎関数、GAMESS 内蔵の基底関数を選べます。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) 内に同梱 (`plugins/_old/Gamess_Input_Generator`) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9, <3.15` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `Plugin ▸ GAMESS Input Generator...` |
| 追加依存関係 | なし（MoleditPy 環境の RDKit, PySide6 を使用） |

全カタログは [Official Plugins (JP)](./Official-Plugins-JP) を参照してください。

-----

## 1. 計算タイプと SCF 制御

- **計算タイプ（`RUNTYP`）**：`ENERGY`、`OPTIMIZE`（既定）、`HESSIAN`、`SADPOINT`、`GRADIENT`。
- **SCF タイプ（`SCFTYP`）**：`RHF`、`UHF`、`ROHF`。一重項には `RHF`、開殻には `UHF` か `ROHF` を使います。GVB と MCSCF は追加の入力ブロックが必要なため、選べません。
- **DFT 汎関数（`DFTTYP`）**：なし（Hartree-Fock）、B3LYP、PBE0、PBE、BLYP、SVWN、M06、M06-2X。
- **NOSYM=1**（既定でオン）、`MWORDS` のメモリ、電荷と多重度。

-----

## 2. 基底関数の設定 ($BASIS)

- **GBASIS**：`N31`（既定）、`N21`、`STO`、`TZV`、`MINI`、`MIDI`。`N31`、`N21`、`STO` では `NGAUSS` を指定します。
- **分極関数**：`NDFUNC`（重原子の d 関数）と `NPFUNC`（水素の p 関数）。それぞれ 0〜3。

-----

## 3. 座標、プレビュー、プリセット

- `$DATA` は C1 対称で、元素記号、核電荷、オングストローム単位の直交座標を書きます。
- プレビューは編集でき、**Save Input File...** はその内容を書き出します（`.inp`）。設定を変えるか **Reset/Refresh Preview** を押すと作り直されます。
- **User Presets** で設定の組み合わせに名前を付けて保存できます。

-----

## 4. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: MOPAC Input Generator](./Plugin-MOPAC-Input-Generator-JP) — 半経験的計算入力作成
- [プラグイン: NWChem Input Generator](./Plugin-NWChem-Input-Generator-JP) — NWChem 入力作成
- [プラグイン: Job Manager](./Plugin-Job-Manager-JP) — クラスタへの計算ジョブ投入

-----

*このページは **GAMESS Input Generator v2026.10.19** を対象に、2026-10-19 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
