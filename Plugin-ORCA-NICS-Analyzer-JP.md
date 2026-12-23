# プラグイン: ORCA NICS Analyzer

**ORCA NICS Analyzer** は、ORCA の NMR 計算出力ファイル（`.out`）から化学遮蔽テンソルを読み取り、プローブ一覧テーブル、1次元スキャン曲線、2次元等高線マップ、および 3次元 Iso-Chemical Shielding Surfaces（ICSS）曲面を解析・可視化するプラグインです。

> [!WARNING]
> **v0.8.3 以前をお使いの方は v0.8.4 へ更新してください。** 以前のバージョンでは、既定の軸のとき、環から環へ並ぶプローブ（ナフタレン、インドール、ビフェニルの各環に 1 個ずつなど）、環に平行なスキャン、環に垂直に立つ 2D マップで、面内成分が $\mathrm{NICS}_{zz}$ として表示されていました。芳香族・反芳香族の分類も誤ることがありました。該当する出力を開き直してください。ORCA の計算をやり直す必要はありません。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy_orca_nics_analyzer`](https://github.com/HiroYokoyama/moleditpy_orca_nics_analyzer) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `Extensions ▸ ORCA NICS Analyzer...`（ORCA Result Analyzer 内の `Analysis ▸ NICS Analysis...` からも直接起動可能） |
| 追加依存関係 | なし（MoleditPy 環境の PySide6, NumPy, Matplotlib, PyVista を使用） |

全カタログは [Official Plugins (JP)](./Official-Plugins-JP) を参照してください。

-----

## 1. 概要とワークフロー

典型的な NICS 計算研究のフロー：
1. **NICS Placer** プラグイン（または手動指定）でゴースト原子プローブ（`Bq`）を配置。
2. **ORCA Input Generator Pro** で `! NMR` キーワードを含む計算ファイルを出力。
3. ORCA を実行して磁気遮蔽テンソルを計算。
4. 得られた `.out` ファイルを本プラグインで開く（または **ORCA Result Analyzer** からワンクリックで引き渡し）。

プラグインは等方遮蔽定数 $\sigma_{\mathrm{iso}}$ と、ORCA が出力していれば遮蔽テンソル全体を取得し、磁気遮蔽の負値として定義される NICS 値（$\mathrm{NICS} = -\sigma$）を算出します。$\mathrm{NICS}_{zz}$ は、選んだ軸へテンソルを射影した値です。既定はプローブグリッドの法線（ICSS の慣例）で、最寄りの環の法線、実験室座標軸、手入力ベクトルも選べます。グリッドの法線が環の法線と合わない場合は、各プローブに最も近い環の法線を使い、概要にその旨を表示します（0.8.4）。

-----

## 2. プローブ配置に応じた解析ビュー

配置されたプローブの幾何配置に応じて、表示モードが自動的に切り替わります：

| プローブ配置 | 表示モード | 内容 |
| :--- | :--- | :--- |
| 少数・単一のプローブ | **プローブ一覧テーブル (Probes)** | 各プローブの $\mathrm{NICS}_{\mathrm{iso}}$, $\mathrm{NICS}_{zz}$、最寄りの環からの高さと面内のずれ、芳香族性／反芳香族性の簡易判定を並べ替え可能な表で表示。非芳香族とみなす範囲は $\mathrm{NICS}_{\mathrm{iso}}$ で ±2 ppm、$\mathrm{NICS}_{zz}$ で ±6 ppm（同じ環電流でも $\mathrm{NICS}_{zz}$ は約3倍大きく出るため）。 |
| 直線状プローブ群 | **1D スキャンプロファイル (1D Scan)** | スキャンに沿った NICS 値の変化を折れ線グラフ化し、遮蔽極値を明示。環の法線方向のスキャンは環平面からの高さに対して、環平面に平行なスキャン（XY スキャン）は線に沿った距離に対してプロット。 |
| 平面グリッド | **2D 等高線マップ (2D Map)** | 分子骨格を投影した平面上に塗りつぶし等高線マップを描画し、環周囲の遮蔽領域を可視化。 |
| 3D 空間グリッド | **3D ICSS 曲面 (3D ICSS)** | MoleditPy の 3D PyVista ビューア内に正・負の等化学遮蔽曲面を直接レンダリング。 |

**プローブの色分けと球表示。** プローブ一覧テーブルの下の **Colour** 行で、色のスケールを1つ決めます。成分（$\mathrm{NICS}_{zz}$ または $\mathrm{NICS}_{\mathrm{iso}}$）、カラーマップ、範囲（± ppm。**Auto** ではその成分の最大値）です。このスケールでテーブルの NICS のセルを色分けし、文字は暗い色でも読めるよう黒か白にします。タブを開いている間は、各プローブを同じスケールで色分けした半透明の球として 3D ビューにも表示し、カラーバーを添えます。**3D spheres** の枠には球だけに関わる設定（表示、不透明度、半径）が残ります。

**NICS(iso) と NICS_zz の切り替え。** プローブ一覧、2D 等高線マップ、3D ICSS の各タブに成分の選択があり、$\mathrm{NICS}_{zz}$（既定。ICSS で通常使う量）と $\mathrm{NICS}_{\mathrm{iso}}$ を選べます。選択は次回以降も保持され、3D ビュー用に保存する Cube も成分ごとに別ファイルになります。1D スキャンでは成分ごとのチェックボックスで両方の曲線を重ねて描け、極値もそれぞれに表示します。プローブ一覧テーブルは常に両方を表示します。出力に遮蔽テンソルがない場合は $\mathrm{NICS}_{\mathrm{iso}}$ しか求まらないため、推測はせず選択を無効にします。

-----

## 3. データのエクスポート

解析結果は個別または一括（**Export all...**）で書き出せます：
- **CSV ファイル**: プローブ一覧、1D スキャン曲線、2D グリッドデータの各数値データ
- **プロット画像**: 論文・プレゼン向けの PNG、高解像度 PDF、ベクター SVG
- **Gaussian Cube 形式**: 外部の分子グラフィックスソフトウェアで描画可能な `.cube` 形式での 3D 空間グリッド。3D ビューに描いた場は、出力ファイルと同じ場所の `<name>_nics_cubes` フォルダにも保存されます。Cube 形式は軸ごとに刻み幅を1つしか持てないため、間隔が不均一なグリッドはマップ表示や 3D 描画はできますが、Cube としては書き出せません。
- **テキストレポート**: 計算条件、遮蔽テンソル値、芳香族性診断をまとめた要約テキスト

-----

## 4. ORCA Result Analyzer との連携

**ORCA NICS Analyzer** がインストール・読み込み済みの場合、ORCA Result Analyzer の **Analysis ▸ NICS Analysis...** から現在の出力を渡せます。メニューは Analysis を開くたびに利用可否を確認します。これを選択すると、対象の出力ファイルが読み込まれた状態で本プラグインが直接起動します。

-----

## 利用上の注意

遮蔽テンソルと NICS データは対応する ORCA 計算を使用します。Cube 入力には有限の値、独立した軸、対応する原子座標、完全なデータ数が必要です。対応する単一フィールドの Cube を使用してください。

-----

## 5. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: NICS Placer](./Plugin-NICS-Placer-JP) — 環中心および空間グリッドへのゴーストプローブ配置
- [プラグイン: ORCA Result Analyzer](./Plugin-ORCA-Result-Analyzer-JP) — ORCA 計算結果の総合解析
- [プラグイン: ORCA Input Generator Pro](./Plugin-ORCA-Input-Generator-Pro-JP) — ORCA NMR 計算入力の作成

-----

*このページは **ORCA NICS Analyzer v0.8.4** を対象に、2026-12-23 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
