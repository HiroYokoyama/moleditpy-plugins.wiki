# プラグイン: NMR Predictor (CASCADE)

**NMR Predictor (CASCADE)** は、Paton グループ（コロラド州立大学）の 3D グラフニューラルネットワーク [CASCADE](https://nova.chem.colostate.edu/v2/cascade/) で $^{1}\mathrm{H}$ および $^{13}\mathrm{C}$ NMR 化学シフトを予測し、各シグナルの**カップリングパターン**（s, d, t, q, dd, dq …… と J 値 [Hz]）を推定する解析プラグインです。結果は対話的なスペクトルとして表示され、3D 原子ハイライトと連動します。

> **このプラグインは構造を外部サーバーに送信します。** 分子は SMILES 文字列として CASCADE の Web サーバー（`nova.chem.colostate.edu`）に送られます。予測のたびに送信する SMILES とサーバーを表示し、**Send & Predict** を押すまでは何も送りません。機密にすべき構造には使わないでください。インターネット接続が必要です。

> [!WARNING]
> **v2.0.5 以前をお使いの方は v2.0.6 へ更新してください。** 分子の両半分が E/Z または R/S だけで異なる分子（(2E,5Z)-2,5-ヘプタジエンなど）で、両半分のシフトが入れ替わることがありました。オルト位とメタ位の両方に相手がある環のプロトン（o-キシレン、フタル酸エステル、ナフタレン、フランなど）は、dd ではなく平均化した t と表示されていました。イソブテンのような対称なアルケンの =CH2 も、s ではなく d と表示されていました。これらの化合物は予測し直してください。
>
> **v2.0.4 以前をお使いの方は v2.0.5 へ更新してください。** 平均化が有効（既定）のとき、以前のバージョンでは、等価でない (CH3)2C=CHR の 2 つのメチル基に共通のシフトを表示していました（2-メチル-2-ブテンの 17.3 と 25.7 ppm が約 21.5 ppm になる）。ジメチルアミドも同様です。該当する予測はやり直してください。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy_nmr_predictor_cascade`](https://github.com/HiroYokoyama/moleditpy_nmr_predictor_cascade)（README にスクリーンショットあり） |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `Analysis ▸ NMR Prediction (CASCADE)...` |
| 追加依存関係 | `matplotlib`（RDKit, PyVista, NumPy, PySide6 は MoleditPy 同梱） — **さらに `nova.chem.colostate.edu` へのインターネット接続** |

全カタログは [Official Plugins (JP)](./Official-Plugins-JP) を参照してください。

-----

## 1. 予測の流れ

1. 分子を描くか読み込みます。3D 構造を推奨します。E/Z・R/S は 3D 構造から読み取られ、SMILES に反映されます。
2. `Analysis ▸ NMR Prediction (CASCADE)...` を開くと、核種（$^{1}\mathrm{H}$ / $^{13}\mathrm{C}$）、分光計の周波数、対称等価原子の平均化オプション、そして**送信される SMILES** を表示するダイアログが出ます。
3. **Send & Predict** でジョブを送信します。サーバー側で 3D 化と MMFF 配座探索を行い、Boltzmann 重み付きの配座集団でシフトを予測します。完了までの時間はサーバーの状況によります。処理はバックグラウンドスレッドで行うので MoleditPy は操作でき、**Cancel** で待機を中止できます。
4. 結果は部分構造マッチングで手元の原子に対応付けます。

送信前に、複数のフラグメントを含む構造（塩・溶媒）、サニタイズできない構造、対象核種を持たない分子への予測要求は送信せずに断ります。

-----

## 2. 結果ウィンドウ

- **スペクトル**（matplotlib）。拡大・パンに対応しています。**Auto Fit** は全ピークが収まる範囲を選びます（余白は $^{1}\mathrm{H}$ で ±1 ppm、$^{13}\mathrm{C}$ で ±10 ppm）。
- **ブロードニング**は既定で有効です。Lorentz 線形で、線幅は $^{1}\mathrm{H}$ 1 Hz、$^{13}\mathrm{C}$ 2 Hz。線幅は変更でき、オフにすればスティック表示になります。
- **Show multiplets** で、選んだ分光計周波数での推定カップリングによる分裂を描きます（$^{1}\mathrm{H}$ では既定で有効）。
- **テーブル**: 原子番号、種類、シフト、多重度、J 値、CASCADE の**信頼度**（High / Moderate / Low）。$^{13}\mathrm{C}$ では種類が C / CH / CH2 / CH3 になり、カップリング列は $^{1}\mathrm{H}$ 非デカップル時の多重度と $^{1}J_{\mathrm{CH}}$ を示します。
- **3D 連動**: ピークや行にホバー・クリックすると、MoleditPy の 3D ビューで該当原子を強調表示します（カメラは動かしません）。3D で原子を選ぶと対応する行が選択されます。
- 対称等価な原子は 1 本のシグナルに平均化でき（オプション）、テーブルは **CSV** に書き出せます。二重結合の片側に付く 2 つの同じ基は、本当に等価な場合を除いて別々のシフトのままです（2.0.5）。

設定（核種・周波数・表示オプション）はプラグイン横の `settings.json` に保存されます。

-----

## 3. カップリングの推定

CASCADE が予測するのはシフトだけです。多重度は `coupling.py` が推定します。これは [NMR Predictor (nmrshiftdb2)](./Plugin-NMR-Predictor-nmrshiftdb2-JP) と共有している小さなルールベースのモジュールで、バージョンは両プラグインの About に表示されます。

| カップリング | J (Hz) |
| :--- | :--- |
| $^{2}J$ ジェミナル（sp3 / =CH2） | 12 / 2 |
| $^{3}J$ 自由回転する単結合越し | 7 |
| $^{3}J$ 環内の結合越し | 3D 二面角からの Karplus 式 |
| $^{3}J$ アルケン cis / trans | 10 / 17 |
| $^{3}J$ 芳香族 ortho、$^{4}J$ meta | 7.5 / 1.5 |
| $^{3}J$ アルデヒド H–C(=O)–C–H | 2.5 |
| $^{1}J_{\mathrm{CH}}$ sp3 / sp2 / 芳香族 / sp / ホルミル | 125 / 157 / 159 / 249 / 172（ヘテロ原子による増分あり） |

OH・NH・SH のプロトンは交換するものとして扱い、分裂させません。等価なプロトン同士は分裂せず、カップリングは等価クラスごとに平均されます（速い回転や環反転と同じ効果）。スペクトルは一次近似で描きます。値は目安となる典型値で、実測スペクトルへのフィットではありません。

-----

## 4. 引用

CASCADE の予測を利用する場合は次を引用してください：Y. Guan, S. V. Shree Sowndarya, L. C. Gallegos, P. C. St. John, R. S. Paton, *Chem. Sci.* **2021**, 12, 12012–12026。Web サービスは開発者により無償で提供されているもので、本プラグインは開発者とは無関係です。

-----

スペクトルは一次近似モデルです。同位体標識水素を通常の 1H として数えず、共鳴周波数を変えても J は Hz 単位で保持します。

数値検証の範囲と残る制約は [Scientific validation](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/docs/SCIENTIFIC_VALIDATION.md) を参照してください。

-----

## 5. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: NMR Predictor (nmrshiftdb2)](./Plugin-NMR-Predictor-nmrshiftdb2-JP) — 同じカップリング推定を備えたオフラインの $^{1}\mathrm{H}$/$^{13}\mathrm{C}$ 予測（Java が必要、外部送信なし）
- [プラグイン: ORCA NICS Analyzer](./Plugin-ORCA-NICS-Analyzer-JP) — 量子化学計算による NMR 磁気遮蔽テンソル解析

-----

*このページは **NMR Predictor (CASCADE) v2.0.6** を対象に、2026-12-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
