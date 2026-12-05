# Plugin: Tblite Calculator（日本語）

**Tblite Calculator** は、[tblite](https://github.com/tblite/tblite) ライブラリで GFN-xTB の一点計算を行います。原子は動かしません。同じエンジンによる構造最適化は別プラグインの [xTB Optimizer](./Plugin-xTB-Optimizer-JP) で、こちらは1つの構造について tblite が出せるそれ以外の量を扱います。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy_tblite_calculator`](https://github.com/HiroYokoyama/moleditpy_tblite_calculator) |
| 作者 | HiroYokoyama |
| 対応 OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9, <3.15` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `Extensions ▸ Tblite Calculator...` |
| 追加の依存関係 | `tblite` — Windows では conda-forge から入れてください（`mamba install -c conda-forge tblite-python`）。PyPI には Windows 用の wheel がありません |

インストール方法については [Official Plugins](./Official-Plugins-JP) を参照してください。

![Tblite Calculator](https://raw.githubusercontent.com/HiroYokoyama/moleditpy_tblite_calculator/main/docs/screenshot.png)

-----

## 1. 機能

- **手法**：GFN2-xTB、GFN1-xTB、IPEA1-xTB。
- **物性**：全エネルギー、力（最大値・RMS）、Mulliken 電荷、原子ごとのエネルギー、双極子・四極子モーメント、HOMO/LUMO とギャップ付きの軌道エネルギー、Wiberg 結合次数。
- **垂直 IP / EA**：xtb プログラムの `--vipea` と同じ手順による IPEA1-xTB（ΔSCC のエネルギー差から経験的 IPEA シフト 4.8455 eV を引いた値）。
- **溶媒和**：ALPB と GBSA。溶媒の一覧は編集でき、tblite が知っている溶媒名なら入力できます。CPCM/COSMO/PCM は ddX 対応の tblite ビルドが必要で、標準のパッケージには含まれないため選べません。
- **電荷とスピン**：分子（RDKit の形式電荷とラジカル電子）から読むか、手で設定します。Advanced では一様電場とスピン分極も使えます。
- 計算はバックグラウンドのスレッドで行い、ダイアログは操作できるままです。

-----

## 2. See also

- [Official Plugins](./Official-Plugins-JP) — プラグインの一覧
- [xTB Optimizer](./Plugin-xTB-Optimizer-JP) — 同じエンジンによる構造最適化

-----

*このページは **Tblite Calculator v0.1.2** を対象に、2026-12-05 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
