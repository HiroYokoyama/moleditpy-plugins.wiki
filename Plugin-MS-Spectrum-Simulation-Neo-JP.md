# プラグイン: MS Spectrum Simulation Neo

**MS Spectrum Simulation Neo** は、MoleditPy の分子構造から分子イオンピークおよびその同位体ピーク分布を予測・シミュレーションし、ガウス関数による線幅ブロードニングを適用したインタラクティブな質量スペクトルを描画する解析プラグインです。

> [!NOTE]
> 本プラグインは**分子イオンピーク**（$[M]^{+\bullet}$）および各種アダクトイオン（$[M+\mathrm{H}]^+$, $[M+\mathrm{Na}]^+$ 等）の同位体ピークパターンの予測に特化しています。開裂反応（フラグメンテーション）や中性分子脱離などのシミュレーションには対応していません。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) 内に同梱 (`plugins/MS_Spectrum_Simulation_Neo`) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `Analysis ▸ MS Spectrum Neo` |
| 追加依存関係 | なし（MoleditPy 環境の RDKit, NumPy, PySide6 を使用） |

全カタログは [Official Plugins (JP)](./Official-Plugins-JP) を参照してください。

-----

## 1. イオンと同位体パターン

現在の分子の分子式を使います。**Sync with Main Window** は編集に追従し、**Use 2D molecule** は 2D の描画を読みます。描画がない場合（XYZ の読み込みなど）は 3D 構造を使います。`[13C]` や `D` のような同位体指定を含む分子式を直接入力することもできます。入力すると同期はオフになります。

- **Charge (z)** は -10 から 10 までです。分子の形式電荷、なければ +1 から始まります。
- **Adduct** には電荷の符号に応じた選択肢が出ます。正イオンは M、H、Na、K、NH4、CH3CN+H、負イオンは M、脱プロトン、Cl、ギ酸、酢酸です。
- **Mass Information** に、中性分子の平均質量と精密質量、イオンのモノアイソトピック m/z を表示します。
- 同位体パターンは天然存在比で計算します。指定した同位体はその組成のまま扱います。分子式・イオンは 10,000 原子までです。

-----

## 2. スペクトルと書き出し

- **Gaussian Broadening**（既定でオン）は滑らかな曲線を描きます。**Width** はシグマ（Da、既定 0.04）です。
- ホイールで拡大・縮小し、ドラッグで移動し、ダブルクリックで表示を戻します。ピークには m/z を表示します。
- **Export to Image**、**Export CSV**、**PDF Report** で結果を保存します。

-----

## 3. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: NMR Predictor (nmrshiftdb2)](./Plugin-NMR-Predictor-nmrshiftdb2-JP) — NMR 化学シフト予測
- [プラグイン: Compound Info Report](./Plugin-Compound-Info-Report-JP) — 分子物性・記述子の一括レポート

-----

*このページは **MS Spectrum Simulation Neo v2026.12.24** を対象に、2026-12-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
