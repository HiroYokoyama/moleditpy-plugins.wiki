# プラグイン: NMR Predictor (nmrshiftdb2)

**NMR Predictor (nmrshiftdb2)** は、オープンな NMR データベース [nmrshiftdb2](https://nmrshiftdb.nmr.uni-koeln.de/) の機械学習モデルを用いて、MoleditPy の分子構造から $^{1}\mathrm{H}$ および $^{13}\mathrm{C}$ NMR 化学シフトを予測し、各シグナルの**カップリングパターン**（s, d, t, q, dd, dq …… と J 値 [Hz]）を推定する解析プラグインです。対話的なスペクトル表示と 3D 原子ハイライト連動機能を備えています。処理はすべてローカルで行い、外部には何も送信しません。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy_nmr_predicator_nmrshiftdb2`](https://github.com/HiroYokoyama/moleditpy_nmr_predicator_nmrshiftdb2) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9, <3.15` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | GPLv3 (retained) |
| メニュー位置 | `Analysis ▸ NMR Prediction (nmrshiftdb2)` |
| 追加依存関係 | なし（MoleditPy 環境の RDKit, PyVista, NumPy, Matplotlib, PySide6 を使用） — **ただしシステム PATH に Java 実行環境（JRE 8以上）が必要** |

全カタログは [Official Plugins (JP)](./Official-Plugins-JP) を参照してください。

GPLv3 を維持し、同梱の予測 JAR は上流 r2333 とバイト単位で一致します。簡略版 Predictor の完全な対応ソースとビルド手順は未確認です。[来歴と条件](https://github.com/HiroYokoyama/moleditpy_nmr_predicator_nmrshiftdb2/blob/main/nmr_predicator_nmrshiftdb2/THIRD_PARTY_SOURCES.md)を参照してください。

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

- **スペクトルの描画**: Matplotlib によるスペクトル表示。拡大・縮小・パン操作に対応。**Auto Fit** は全ピークが収まる範囲を選びます（余白は $^{1}\mathrm{H}$ で ±1 ppm、$^{13}\mathrm{C}$ で ±10 ppm）。
- **ブロードニング**（2.5.0 以降、既定で有効）: Lorentz 線形で、線幅は $^{1}\mathrm{H}$ 1 Hz、$^{13}\mathrm{C}$ 2 Hz。変更でき、オフにすればスティック表示になります。
- **多重線表示**（2.5.0 以降）: **Show multiplets** で、選んだ分光計周波数での推定カップリングによる分裂を描きます（$^{1}\mathrm{H}$ では既定で有効）。
- **ホバー連動ハイライト**: スペクトル上のピーク、または結果一覧テーブルの行にマウスカーソルを合わせると、対応する原子が MoleditPy の 3D ビューア（PyVista）上でリアルタイムに強調表示されます。
- **テーブル表示**: 各原子番号、元素種、予測化学シフト値（$\delta$, ppm）、その最小・最大値、推定した多重度と J 値を一覧表示。CSV に書き出せます。

-----

## 4. カップリングの推定

nmrshiftdb2 が予測するのはシフトだけです。多重度と J 値は `coupling.py` が推定します。これは [NMR Predictor (CASCADE)](./Plugin-NMR-Predictor-CASCADE-JP) と共有している小さなルールベースのモジュールで、バージョンは About に表示されます。ジェミナル 12 Hz（=CH2 は 2 Hz）、自由回転する結合越しのビシナル 7 Hz、環内の結合では 3D 二面角からの Karplus 式、アルケン cis 10 / trans 17 Hz、芳香族 ortho 7.5 / meta 1.5 Hz、アルデヒド 2.5 Hz、$^{13}\mathrm{C}$ では $^{1}\mathrm{H}$ 非デカップル時の多重度と $^{1}J_{\mathrm{CH}}$（混成により 125 / 157 / 159 / 249 Hz、ヘテロ原子による増分あり）です。OH・NH・SH のプロトンは交換するものとして扱います。値は目安となる典型値で、一次近似で描いています（実測スペクトルへのフィットではありません）。全ルールの表は [CASCADE のページ](./Plugin-NMR-Predictor-CASCADE-JP) を参照してください。

-----

スペクトルは一次近似モデルです。同位体標識水素を通常の 1H として数えず、共鳴周波数を変えても J は Hz 単位で保持します。

数値検証の範囲と残る制約は [Scientific validation](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/docs/SCIENTIFIC_VALIDATION.md) を参照してください。

-----

## 5. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: NMR Predictor (CASCADE)](./Plugin-NMR-Predictor-CASCADE-JP) — Web サーバー上のグラフニューラルネットワークによる $^{1}\mathrm{H}$/$^{13}\mathrm{C}$ 予測（Java 不要、SMILES を外部送信）
- [プラグイン: MS Spectrum Simulation Neo](./Plugin-MS-Spectrum-Simulation-Neo-JP) — 質量分析（MS）分子イオン同位体パターンの予測・シミュレーション
- [プラグイン: ORCA NICS Analyzer](./Plugin-ORCA-NICS-Analyzer-JP) — 量子化学計算による NMR 磁気遮蔽テンソル解析

-----

*このページは **NMR Predictor (nmrshiftdb2) v3.0.2** を対象に、2026-10-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
