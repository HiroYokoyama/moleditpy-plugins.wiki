# プラグイン: Elemental Analysis

**Elemental Analysis** は、MoleditPy の分子の理論元素組成（質量 %）を計算する解析プラグインです。溶媒和物にも対応し、論文で元素分析（CHN 分析）値を報告する際の「Anal. Calcd for」の一文を作成します。

> [!NOTE]
> 本プラグインが出力するのは**計算値（理論値）のみ**です。実測値（found）の入力や、計算値との比較は行いません。

> [!WARNING]
> **v2026.12.17 以前をお使いの方は v2026.12.24 へ更新してください。** 3D 構造にダミー原子（`*`）が 2 個以上あると、分子式の一部が倍になっていました。今はダミー原子を除いて計算します。**Sync** がオフのとき、手入力の分子式の横に現在の構造式が PDF に載ることがありました。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) 内に同梱 (`plugins/Elemental_Analysis`) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `Analysis ▸ Elemental Analysis` |
| 追加依存関係 | なし（MoleditPy 環境の RDKit, PySide6 を使用） |

全カタログは [Official Plugins (JP)](./Official-Plugins-JP) を参照してください。

-----

## 1. 組成計算

- **分子からの分子式取得**: メインウィンドウの構造から、水素を含めた分子式を取得します。**Sync with Main Window** をオンにすると編集にリアルタイムで追従し、**Use 2D molecule** を使うと 2D の描画から読み取るため 3D 変換は不要です。分子式を手入力すると同期はオフになります。2D の描画がない場合（XYZ の読み込みなど）は 3D 構造を使います（2026.12.24）。
- **分子式の入力**: 括弧と倍数（例 `(CH3)2SO`）に対応し、電荷記号は無視されます。
- **溶媒和物**: 代表的な溶媒（水、CH2Cl2、CHCl3、MeOH、EtOH、MeCN、Et2O、EtOAc、アセトン、THF、ヘキサン、ペンタン、ベンゼン、トルエン、DMSO、DMF、HCl）を 0〜20（0.25 刻み）の量で加えられます。`C8H10N4O2·0.5H2O` のように分子式に直接書くこともできます。
- **計算結果**: 分子式（Hill 方式、溶媒を含む）、分子量、および溶媒を含まない化合物自体の精密質量（モノアイソトピック質量）を表示します。表には各元素の原子数と質量 % が並びます。
- **原子量**: RDKit の周期表の標準原子量を使用します。重水素（D）・三重水素（T）にも対応しています。

-----

## 2. 出力

- **「Anal. Calcd for」の一文**: 例 `Anal. Calcd for C8H10N4O2·0.5H2O: C, 47.29; H, 5.46; N, 27.57.` C、H、N に加え、硫黄を含む場合は S も記載します。
- **コピー＆ペースト**: **Copy** で「Anal. Calcd for」の一文を、**Copy Table** で組成表全体をタブ区切りテキストとしてコピーします（Excel や Word にセルとして貼り付けできます）。表の中で Ctrl+C を押すと選択したセルのみをコピーでき、質量の値はマウスで選択できます。
- **エクスポート**: 組成の CSV、またはパラメータ・構造・組成表・「Anal. Calcd for」の一文をまとめた PDF レポートを出力します。
- **単体での実行**: プラグインファイルは MoleditPy なしでも単体で起動できます: `python elemental_analysis.py C8H10N4O2`

-----

## 利用上の注意

分子式と溶媒和物の計算には明示された同位体を含めます。溶媒和係数は有限の正数を指定します。入力エラーでは不正な分子式、同位体、組成数を通知します。

-----

## 3. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — 全プラグインのカタログ
- [プラグイン: MS Spectrum Simulation Neo](./Plugin-MS-Spectrum-Simulation-Neo-JP) — 分子イオンの同位体パターンのシミュレーション
- [プラグイン: Compound Info Report](./Plugin-Compound-Info-Report-JP) — 分子物性の総合レポート

-----

*このページは **Elemental Analysis v2026.12.24** を対象に、2026-12-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
