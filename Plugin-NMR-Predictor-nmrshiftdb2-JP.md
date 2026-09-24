# プラグイン: NMR Predictor (nmrshiftdb2)

**NMR Predictor (nmrshiftdb2)** は、オープンな NMR データベース [nmrshiftdb2](https://nmrshiftdb.nmr.uni-koeln.de/) の機械学習モデルを用いて、MoleditPy の分子構造から $^{1}\mathrm{H}$ および $^{13}\mathrm{C}$ NMR 化学シフトを予測する解析プラグインです。対話的なスティックスペクトル表示と 3D 原子ハイライト連動機能を備えています。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy_nmr_predicator_nmrshiftdb2`](https://github.com/HiroYokoyama/moleditpy_nmr_predicator_nmrshiftdb2) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応Python | `>=3.9, <3.15` |
| メニュー位置 | `Analysis ▸ NMR Prediction (nmrshiftdb2)` |
| 追加依存関係 | なし（MoleditPy 環境の RDKit, PyVista, NumPy, Matplotlib, PyQt6 を使用） — **ただしシステム PATH に Java 実行環境（JRE 8以上）が必要** |

全カタログは [Official Plugins (JP)](./Official-Plugins-JP) を参照してください。

-----

## 1. Java 実行環境（JRE）の要件

予測エンジン本体は nmrshiftdb2 の Java ライブラリ（`predictorh.jar` および CDK ライブラリ群）で構成されています：
- システムの `PATH` 上で `java` コマンドが認識できる Java 実行環境（JRE 8 以降）が事前に必要です（ターミナルで `java -version` を確認してください）。
- 必要な `.jar` アーカイブ群はプラグインのパッケージ内（`lib/` フォルダ）に同梱されているため、外部からのダウンロードやビルド作業は不要です。

-----

## 2. 対象核種と予測モデル

- **$^{1}\mathrm{H}$ NMR（プロトン NMR）**: 3D 座標や立体配置情報が利用可能な場合、立体選択的な化学環境を考慮したプロトンの化学シフトを算出。
- **$^{13}\mathrm{C}$ NMR（炭素 NMR）**: 結合次数、混成状態、置換基の誘起・共鳴効果を考慮した炭素骨格の化学シフトを算出。
- **高速予測**: HOSE（Hierarchically Ordered Spherical description of Environment）コード体系とニューラルネットワークを組み合わせ、わずか数秒で結果を出力します。

-----

## 3. インタラクティブスペクトルと 3D ハイライト連動

- **スティックスペクトルの描画**: Matplotlib による美しいスペクトル表示。拡大・縮小・パン操作に対応。
- **ホバー連動ハイライト**: スペクトル上のピーク、または結果一覧テーブルの行にマウスカーソルを合わせると、対応する原子が MoleditPy の 3D ビューア（PyVista）上でリアルタイムに強調表示されます。
- **テーブル表示**: 各原子番号、元素種、予測化学シフト値（$\delta$, ppm）、信頼度情報を詳細に一覧表示。

-----

## 4. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: MS Spectrum Simulation Neo](./Plugin-MS-Spectrum-Simulation-Neo-JP) — 質量分析（MS）分子イオン同位体パターンの予測・シミュレーション
- [プラグイン: ORCA NICS Analyzer](./Plugin-ORCA-NICS-Analyzer-JP) — 量子化学計算による NMR 磁気遮蔽テンソル解析

-----

*このページは **NMR Predictor (nmrshiftdb2) v2.4.1** を対象に、2026-09-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
