# プラグイン: NMR Predictor (nmrshiftdb2)

**NMR Predictor (nmrshiftdb2)** は、同梱の nmrshiftdb2 実験データを独自の Python + RDKit 検索で照合し、2D・3D 分子構造から 1H・13C 化学シフトを推定します。溶媒の選択、参照値の範囲・分子数の表示、推定カップリング、対話的スペクトルと 3D 原子ハイライトに対応します。すべてローカルで動作し、Java や初回のデータ生成は不要です。

> [!WARNING]
> **v4.0.5 以前をお使いの方は v4.1.0 へ更新してください。** 第三級アミドの窒素に付く 2 つの同じ基と、C=N の炭素に付く 2 つの同じ基の 13C シフトを平均していました（DMF のメチル基は、どちらも 33.6 ppm ではなく 31.0 と 36.1 ppm になりました）。これらの化合物は予測し直してください。
>
> **v4.0.4 以前をお使いの方は v4.0.5 へ更新してください。** (CH3)2C=CHR の 2 つのメチル基のように、二重結合の片側に同じ基が 2 つ付く場合、実際には約 8 ppm 違う 13C シフトを平均していました（2-メチル-2-ブテンは 17.9 と 25.7 ppm になりました）。テルペン、プレニル化合物、イソプロピリデン化合物は予測し直してください。オルトとメタのカップリングを持つ芳香環の多重線も平均化されていました。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy_nmr_predicator_nmrshiftdb2`](https://github.com/HiroYokoyama/moleditpy_nmr_predicator_nmrshiftdb2) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | GPL-3.0-only |
| メニュー位置 | `Analysis ▸ NMR Prediction (nmrshiftdb2)` |
| 追加依存関係 | MoleditPy 環境の RDKit、PyVista、NumPy、Matplotlib、PySide6 を使用。参照データは ZIP に同梱 |

全カタログは [Official Plugins (JP)](./Official-Plugins-JP) を参照してください。

プラグインのコードは GPL-3.0-only、同梱の参照データは nmrshiftdb2 Database License に従います。ZIP 内のライセンス・帰属表示はコードやデータと一緒に保持してください。

-----

## 1. インストールと溶媒の選択

公開 ZIP 全体を Plugin Manager でインストールします。`data/` とライセンス通知をコードと一緒に保持してください。圧縮された参照インデックスは初回の検索時にメモリへ読み込み、同じセッション内で再利用します。

`Analysis ▸ NMR Prediction (nmrshiftdb2)` で核種と参照溶媒を選びます。CDCl3、DMSO-d6、CD3OD、D2O、Acetone-d6、C6D6、Pyridine-d5、THF-d8、CD3CN、CCl4 に対応します。選んだ溶媒の参照を常に優先します。参照数と対応範囲は溶媒によって異なります。報告温度は 273–323 K に制限し、温度未記載の測定も含めます。温度・濃度補正は行いません。

**Fill missing shifts from all solvents**（4.2.0 以降、既定で有効）は、選んだ溶媒に参照がない部位（炭素とそれに結合した水素）の値を補います。溶媒名の記載がない測定も含む全溶媒のデータを使い、この場合も 3 種以上の独立した分子を必要とします。溶媒効果は考慮しないので、C6D6 や D2O では特に目安として扱ってください。チェックを外すと、選んだ溶媒だけを使います。

検証用に除外した分子では、CDCl3 だけで値が出るのは 1H の 49.6 %、13C の 45.5 % です（平均誤差 0.130 ppm と 1.68 ppm）。全溶媒のデータだけでは 72.4 % と 68.7 % です（0.163 ppm と 1.81 ppm）。両者は検証に使った分子が異なります。補った部位だけの誤差は測定していません。

-----

## 2. 検索と結果の読み方

既知の立体構造には実験参照グループの中央値を使います。それ以外は対象原子から結合半径 4 → 3 → 2 の順に局所環境を検索し、3 種以上の独立した分子結合構造を必要とします。重複測定や対称な原子で参照分子数を水増ししません。同じ分子との一致がなくても局所環境から推定できますが、参照が足りない部位は未対応として示します。

検索キーは E/Z と四面体立体配置を含みます。指定済みの立体配置を保持し、未指定の配置は別扱いにします。3D 配座から未指定の立体情報を補うこともあります。対応するアキラル溶媒では鏡像異性体の参照を共有し、ジアステレオマーを区別します。局所一致で考慮する立体情報は、その環境の範囲内です。

同じ炭素に結合する水素には同じグループ推定値を割り当てます。ジアステレオトピック水素の個別シフト、OH/NH/SH、拡張・非四面体立体化学は扱いません。荷電分子、ラジカル、複数フラグメント、未対応元素、1H/13C 以外の同位体置換を拒否し、重原子は 256 個までです。

**参照 min/max は寄与した実験値の範囲で、信頼区間ではありません。** `Ref. molecules` は独立した分子結合構造の数です。1 参照で範囲がゼロでも高精度の根拠にはなりません。`Exact` は同じ立体構造、`Local (n)` は結合単位の検索半径を示します。`All solvents (n)` は全溶媒から補った値で、「no stereo」は立体配置を考慮していないことを示します。参照が部分的なら未対応部位を示し、全くなければ参照不足を通知します。

-----

## 3. インタラクティブスペクトルと 3D ハイライト連動

- **スペクトルの描画**: Matplotlib によるスペクトル表示。拡大・縮小・パン操作に対応。**Auto Fit** は全ピークが収まる範囲を選びます（余白は $^{1}\mathrm{H}$ で ±1 ppm、$^{13}\mathrm{C}$ で ±10 ppm）。
- **ブロードニング**（2.5.0 以降、既定で有効）: Lorentz 線形で、線幅は $^{1}\mathrm{H}$ 1 Hz、$^{13}\mathrm{C}$ 2 Hz。変更でき、オフにすればスティック表示になります。
- **多重線表示**（2.5.0 以降）: **Show multiplets** で、選んだ分光計周波数での推定カップリングによる分裂を描きます（$^{1}\mathrm{H}$ では既定で有効）。
- **オレンジの三角**（4.2.0 以降）: 全溶媒から補ったシフトの位置を、スペクトルの上端に示します。
- **ホバー連動ハイライト**: スペクトル上のピーク、または結果一覧テーブルの行にマウスカーソルを合わせると、対応する原子が MoleditPy の 3D ビューア（PyVista）上でリアルタイムに強調表示されます。
- **テーブル表示**: 各原子番号、元素種、予測化学シフト値（$\delta$, ppm）、参照の最小・最大値、独立参照分子数、一致種別、推定した多重度と J 値を一覧表示。CSV に書き出せます。

-----

## 4. カップリングの推定

nmrshiftdb2 が予測するのはシフトだけです。多重度と J 値は `coupling.py` が推定します。これは [NMR Predictor (CASCADE)](./Plugin-NMR-Predictor-CASCADE-JP) と共有している小さなルールベースのモジュールで、バージョンは About に表示されます。ジェミナル 12 Hz（=CH2 は 2 Hz）、自由回転する結合越しのビシナル 7 Hz、環内の結合では 3D 二面角からの Karplus 式、アルケン cis 10 / trans 17 Hz、芳香族 ortho 7.5 / meta 1.5 Hz、アルデヒド 2.5 Hz、$^{13}\mathrm{C}$ では $^{1}\mathrm{H}$ 非デカップル時の多重度と $^{1}J_{\mathrm{CH}}$（混成により 125 / 157 / 159 / 249 Hz、ヘテロ原子による増分あり）です。OH・NH・SH のプロトンは交換するものとして扱います。値は目安となる典型値で、一次近似で描いています（実測スペクトルへのフィットではありません）。全ルールの表は [CASCADE のページ](./Plugin-NMR-Predictor-CASCADE-JP) を参照してください。アミドの窒素や C=N に付く基は、3D 構造での位置で区別します。参照データは少なく、1H ではほとんどありません（4.1.0）。

-----

スペクトルは一次近似モデルです。同位体標識水素を通常の 1H として数えず、共鳴周波数を変えても J は Hz 単位で保持します。

数値検証の範囲と残る制約は [Scientific validation](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/docs/SCIENTIFIC_VALIDATION.md) を参照してください。

-----

## 5. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: NMR 2D Predictor (nmrshiftdb2)](./Plugin-NMR-2D-Predictor-nmrshiftdb2-JP) — 3D 構造からの HSQC・HMBC・COSY・NOESY 相関ピーク予測
- [プラグイン: NMR Predictor (CASCADE)](./Plugin-NMR-Predictor-CASCADE-JP) — Web サーバー上のグラフニューラルネットワークによる $^{1}\mathrm{H}$/$^{13}\mathrm{C}$ 予測（SMILES を外部送信）
- [プラグイン: MS Spectrum Simulation Neo](./Plugin-MS-Spectrum-Simulation-Neo-JP) — 質量分析（MS）分子イオン同位体パターンの予測・シミュレーション
- [プラグイン: ORCA NICS Analyzer](./Plugin-ORCA-NICS-Analyzer-JP) — 量子化学計算による NMR 磁気遮蔽テンソル解析

-----

*このページは **NMR Predictor (nmrshiftdb2) v4.2.0** を対象に、2026-12-25 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
