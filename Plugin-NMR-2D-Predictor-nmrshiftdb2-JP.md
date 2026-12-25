# プラグイン: NMR 2D Predictor (nmrshiftdb2)

**NMR 2D Predictor (nmrshiftdb2)** は、HSQC・HMBC・COSY・NOESY の相関ピークを 3D 構造から予測し、同梱の nmrshiftdb2 実験データから求めた化学シフトの位置に表示します。すべてローカルで動作します。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy_nmr_2d_predictor_nmrshiftdb2`](https://github.com/HiroYokoyama/moleditpy_nmr_2d_predictor_nmrshiftdb2) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.10` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | GPL-3.0-only |
| メニュー位置 | `Analysis ▸ 2D NMR Prediction (nmrshiftdb2)...` |
| 追加依存関係 | MoleditPy 環境以外は不要。参照データは ZIP に同梱 |

全カタログは [Official Plugins (JP)](./Official-Plugins-JP) を参照してください。

プラグインのコードは GPL-3.0-only、同梱の参照データは nmrshiftdb2 Database License に従います。ライセンス・帰属表示はコードやデータと一緒に保持してください。

-----

## 1. 使い方

1. 公開 ZIP 全体を Plugin Installer でインストールします。
2. 分子を描くか読み込み、`Analysis ▸ 2D NMR Prediction (nmrshiftdb2)...` を選びます。
3. 参照溶媒（CDCl3、DMSO-d6、CD3OD、D2O、Acetone-d6、C6D6、Pyridine-d5、THF-d8、CD3CN、CCl4）と構造の扱いを選び、**Predict** を押します。

| 構造の扱い | 向いている場合 |
| :--- | :--- |
| **Current 3D structure** | 剛直な分子、または特定の配座を調べたいとき |
| **Conformer ensemble** | 柔軟な分子。配座を生成し、気相の力場エネルギーで重み付けして平均します |

-----

## 2. 対応するスペクトル

| スペクトル | ピークの意味 | 求め方 |
| :--- | :--- | :--- |
| HSQC | 直接結合した H と C。CH2 は負（赤） | 結合 |
| HMBC | 2 または 3 結合離れた H と C | 結合。3J は H–C–X–C 二面角も使用 |
| COSY | 分裂が見える J を持つ H と H（アリル位の 4J を含む） | 結合。環内は Karplus 式 |
| NOESY | 5 Å 以内の H と H | 距離（r⁻⁶ 平均） |

-----

## 3. 結果画面

- スペクトルを 1 種類ずつ、2D 図と表で表示します。図の上と左には 1D のスティック投影が付きます。
- **Show weak** で弱いピークの表示を切り替えます。**NOE up to** で NOESY に表示する距離の上限を決めます。
- ピークを選ぶと、3D 画面で両方の原子が強調され、線で結ばれます。原子番号とシフトも表示されます。
- 破線のピークは、選んだ溶媒に値がなく、少なくとも一方のシフトを全溶媒のデータから補ったものです。参照シフトがまったくない相関は、位置を空欄にして表に残します。
- **Export CSV** は 4 種類すべてを書き出します。

-----

## 4. 立体化学

- E/Z と四面体立体配置が二面角と距離を決めるので、異性体ごとに J 値と NOE が変わります。
- ジアステレオトピックな水素（不斉中心の隣の CH2、アキシアル・エクアトリアル、=CH2）は別の行に分けます。データベースには炭素ごとに 1 つのシフトしかないため、CH2 の 2 つの水素はカップリングや NOE が違っても同じ位置に表示されます。
- 立体配置が未指定の中心には、配座の生成時に任意の配置を 1 つ割り当て、その旨を結果に表示します。

-----

## 5. 精度と制約

> [!IMPORTANT]
> 予測した相関は、実測の 2D スペクトルと**照合していません**。帰属の計画や確認の補助に使い、構造の証明には使わないでください。

- 検証用に除外した分子でのシフトの平均誤差は、CDCl3 で 1H 0.130 ppm、13C 1.68 ppm です。値が出るのは約半数の原子です。全溶媒のデータだけでは 0.163 ppm と 1.81 ppm で、約 7 割の原子に値が出ます。
- J 値は典型値と Karplus 式によるもので、量子化学計算の結果ではありません。強・中・弱は J または距離による区分で、強度のシミュレーションではありません。
- NOE の符号は扱いません。中程度の大きさの分子（およそ 1000 g/mol）では NOE がほぼゼロになることがあり、その場合は ROESY が必要です。
- 4 結合の HMBC ピーク、HMBC に残る 1 結合ピーク、交換性水素（OH、NH、SH）は表示しません。
- 荷電分子、ラジカル、H・C・N・O・F・Si・P・S・Cl・Br・I 以外の元素を含む分子は扱えません。

詳しくは [Validation](https://github.com/HiroYokoyama/moleditpy_nmr_2d_predictor_nmrshiftdb2/blob/v0.1.1/docs/VALIDATION.md)（英語）を参照してください。

-----

## 6. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: NMR Predictor (nmrshiftdb2)](./Plugin-NMR-Predictor-nmrshiftdb2-JP) — 同じデータによる 1D の 1H・13C スペクトル
- [プラグイン: NMR Predictor (CASCADE)](./Plugin-NMR-Predictor-CASCADE-JP) — Web サーバー上のグラフニューラルネットワークによる 1D 予測（SMILES を外部送信）

-----

*このページは **NMR 2D Predictor (nmrshiftdb2) v0.1.1** を対象に、2026-12-25 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
