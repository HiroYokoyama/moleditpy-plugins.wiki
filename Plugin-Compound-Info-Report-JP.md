# プラグイン: Compound Info Report

**Compound Info Report** は、MoleditPy で描画・設計した化合物に対して、2D 構造式画像、各種化学識別子、物理化学的記述子、および質量分析（MS）用アダクトイオン質量一覧を網羅した詳細な化合物情報シートを作成・書き出すプラグインです。

> [!WARNING]
> **v2026.10.24 以前をお使いの方は v2026.12.23 へ更新してください。** 2D で編集した後に 3D 変換をやり直していないと、以前のバージョンでは、新しい構造式に、編集前の化合物の分子式・質量・アダクト・LogP・CAS 番号が並んでいました。該当するレポートは分子式と図を見比べてください。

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

## 1. 収録される化合物物性・記述子

合成化合物や実験対象分子のドキュメント作成に必要な情報を一括集約します：
- **化学識別子**: カノニカル SMILES, 標準 InChI, 標準 InChIKey, 分子式
- **基礎分子指標**: 単同位体精密質量（Exact Mass）、平均分子量（MW）、重原子数、不斉炭素（キラル中心）数
- **物理化学記述子（リピンスキー則・ベバー則関連）**:
  - 推定オクタノール/水分配係数（Crippen $\log P$）
  - トポロジカル極性表面積（TPSA, $\mathrm{\AA}^2$）
  - 水素結合ドナー数（HBD）およびアクセプター数（HBA）
  - 回転可能結合数（Rotatable Bonds）および $sp^3$ 炭素比率（Fraction Csp3）
- **質量分析（MS）アダクト計算テーブル**: 各種イオン化モードにおける主要な付加イオン（アダクト）の理論 $m/z$ 値を自動計算：
  - ポジティブモード: $[M+H]^+$, $[M+\mathrm{Na}]^+$, $[M+\mathrm{K}]^+$, $[M+\mathrm{NH_4}]^+$, $[2M+H]^+$
  - ネガティブモード: $[M-H]^-$, $[M+\mathrm{HCOO}]^-$, $[M+\mathrm{CH_3COO}]^-$, $[2M-H]^-$

-----

## 2. レポートの出力と活用

- **構造式画像の埋め込み**: 高解像度な 2D 構造式グラフィックを自動配置。数値も同じ 2D 構造式から求めます（2026.12.23）。3D 構造が別の化合物のときは、ウィンドウにその旨を表示します。
- **多彩なエクスポート形式**: 実験ノートや報告書、論文サポーティングインフォメーション（SI）への貼付に適した装飾付き HTML、PDF、プレーンテキスト形式での書き出しに対応。

-----

## 利用上の注意

レポートには検証済みの識別子と、電荷・同位体を反映した質量を含めます。PubChem 応答は8 MiBまで対応します。作成待ちのレポートは Cancel で停止できます。CAS 番号は PubChem と同じ順で、主な番号が先頭です。2026.12.23 以前では、主な番号が抜けることがありました。

-----

## 3. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: MS Spectrum Simulation Neo](./Plugin-MS-Spectrum-Simulation-Neo-JP) — 質量分析分子イオン同位体パターンのシミュレーション
- [プラグイン: PubChem Structure Identifier](./Plugin-PubChem-Structure-Identifier-JP) — PubChem オンライン構造同定

-----

*このページは **Compound Info Report v2026.12.24** を対象に、2026-12-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
