# プラグイン: Compound Info Report

**Compound Info Report** は、化合物の情報を1枚にまとめるプラグインです。2D 構造式、基本物性、アダクトイオンの *m/z*、必要に応じて PubChem のデータを表示し、印刷または PDF 保存ができます。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) 内に同梱 (`plugins/Compound_Info_Report`) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `Analysis ▸ Compound Info Report...` |
| 追加依存関係 | なし（MoleditPy 環境の RDKit, PySide6 を使用） |

全カタログは [Official Plugins (JP)](./Official-Plugins-JP) を参照してください。

-----

## 1. レポートの内容

- **構造式**: 2D の描画を表示し、数値も同じ描画から計算します。3D 構造が別の化合物の場合や、2D の描画を読み取れない場合は、どちらを対象にしたかをウィンドウに表示します。2D の描画がないとき（XYZ ファイルなど）は 3D 構造を使います。
- **Molecule Information**: 分子式、分子量、精密質量（モノアイソトピック質量）、LogP（Crippen 法）。
- **Adduct Ions**: $[M+H]^+$、$[M+\mathrm{Na}]^+$、$[M+\mathrm{K}]^+$、$[M-H]^-$、$[M+\mathrm{Cl}]^-$。水素を含まない化合物では $[M-H]^-$ を省きます。電荷を持つ分子では、そのイオン自体の $m/z$ だけを表示します。
- **Online Data (PubChem)**: **Fetch Online Data (CAS via PubChem)** をオンにすると、一般名、状態や色、密度、CAS 番号（最大5件、主な番号が先頭）を追加します。このとき化合物の InChIKey を PubChem に送信します。取得は **Cancel** で中止できます。

-----

## 2. 出力

- **Print...** でレポートを印刷します。
- **Save PDF...** で PDF ファイルに保存します（既定のファイル名は `synthesis_report.pdf`）。

-----

## 3. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: MS Spectrum Simulation Neo](./Plugin-MS-Spectrum-Simulation-Neo-JP) — 質量分析分子イオン同位体パターンのシミュレーション
- [プラグイン: PubChem Structure Identifier](./Plugin-PubChem-Structure-Identifier-JP) — PubChem オンライン構造同定

-----

*このページは **Compound Info Report v2026.12.24** を対象に、2026-12-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
