# プラグイン: MS Spectrum Simulation Neo

**MS Spectrum Simulation Neo** は、MoleditPy の分子構造から分子イオンピークおよびその同位体ピーク分布を予測・シミュレーションし、ガウス関数による線幅ブロードニングを適用したインタラクティブな質量スペクトルを描画する解析プラグインです。

> [!NOTE]
> 本プラグインは**分子イオンピーク**（$[M]^{+\bullet}$）および各種アダクトイオン（$[M+\mathrm{H}]^+$, $[M+\mathrm{Na}]^+$ 等）の同位体ピークパターンの予測に特化しています。開裂反応（フラグメンテーション）や中性分子脱離などのシミュレーションには対応していません。

> [!WARNING]
> **v2026.12.13 以前をお使いの方は v2026.12.24 へ更新してください。** 電荷を持つ構造では、付加するイオンの数が誤っていました。安息香酸イオンの z = +1 は $[M+2\mathrm{H}]^+$（m/z 123.04）です。電荷を持つ構造のアダクトは計算し直してください。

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

## 1. 質量分析シミュレーションの特長

- **分子イオンと同位体ピークパターン**: 単同位体質量（Exact Mass）を精密算出し、天然同位体比（$^{13}\mathrm{C}, ^{2}\mathrm{H}, ^{15}\mathrm{N}, ^{18}\mathrm{O}, ^{34}\mathrm{S}, ^{37}\mathrm{Cl}, ^{81}\mathrm{Br}$ など）に基づく精密な同位体クラスター存在比（$M, M+1, M+2$ 等）を算出。塩素や臭素を含む化合物の特徴的なパターンも忠実に再現します。
- **電荷・アダクトの選択**: イオンの価数（$z = \pm 1, \pm 2, \dots$）および代表的な付加イオン種（$[M]^{+\bullet}, [M+\mathrm{H}]^+, [M+\mathrm{Na}]^+, [M+\mathrm{K}]^+, [M-\mathrm{H}]^-$ 等）の指定に対応。
- **フラグメンテーション非対応**: 本プラグインは分子イオン／アダクトイオンの同位体分布計算に特化しており、$\alpha$ 開裂やマクラファティ転位などの化学結合開裂（フラグメンテーション）やフラグメントピークの予測は行いません。
- **ガウス関数によるピークブロードニング**: 離散的な $m/z$ スティック線に対し、実際の質量分析計の分解能を模したガウシアンコンボリューション（線幅 $\sigma$ を Da 単位で調整可能）を施して連続曲線を生成。

-----

## 2. インタラクティブスペクトルビューア・出力機能

- **操作性**: $m/z$ 領域のズームイン・ズームアウト、ドラッグによるパン移動、カーソル追従に対応。
- **ピーク情報表示・ラベリング**: 分子イオンクラスタ内の各同位体ピークの $m/z$ 値および相対強度を表示。
- **多彩なエクスポート**: シミュレーション結果の画像保存、CSV ピークリスト出力、PDF レポート出力に対応。
- **リアルタイム同期**: メインウィンドウの分子編集に追従する自動同期機能を搭載（2D 分子・3D 分子の双方に対応）。2D の描画がない場合（XYZ の読み込みなど）は 3D 構造を使います（2026.12.24）。

-----

## 利用上の注意

イオン質量と同位体パターンには明示された同位体組成を使用します。m/z にイオン電荷を反映し、取得できる場合は分子の形式電荷を使います。分子式・イオンは10,000原子、プロファイルは500,000グリッド点までです。

-----

## 3. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: NMR Predictor (nmrshiftdb2)](./Plugin-NMR-Predictor-nmrshiftdb2-JP) — NMR 化学シフト予測
- [プラグイン: Compound Info Report](./Plugin-Compound-Info-Report-JP) — 分子物性・記述子の一括レポート

-----

*このページは **MS Spectrum Simulation Neo v2026.12.24** を対象に、2026-12-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
