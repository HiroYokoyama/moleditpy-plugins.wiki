# プラグイン: Symmetry Analyzer

**Symmetry Analyzer** は、`pymatgen` の点群解析ルーチンを利用して 3D 分子構造の点群対称性（Point Group）を自動判定し、わずかに歪んだ構造を数学的に厳密な対称化構造へと射影・修正するプラグインです。

> [!WARNING]
> **v2026.10.29 以前をお使いの方は v2026.12.24 へ更新してください。** 細長い分子を直線分子と判定することがあり、わずかに曲がった直線分子はまっすぐになりませんでした。該当する分子は解析し直してください。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) 内に同梱 (`plugins/Symmetry_Analyzer`) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `3D Edit ▸ Symmetrize...` |
| 追加依存関係 | `pymatgen`（点群対称性解析ルーチン PointGroupAnalyzer に使用） |

全カタログは [Official Plugins (JP)](./Official-Plugins-JP) を参照してください。

-----

## 1. 点群対称性の自動判定

- **シェーンフリース記号の同定**: 分子の原子座標と慣性主軸テンソルを解析し、所属する点群（$C_1, C_s, C_i, C_n, C_{nv}, C_{nh}, D_n, D_{nd}, D_{nh}, T_d, O_h, I_h$ など）を高速に同定します。
- **トレランス（許容誤差）スライダー**: 対称判定の許容閾値（$\mathrm{\AA}$）をスライダーで動的に調整可能。厳密な対称拘束なしで最適化された計算構造などの潜在的な対称性を柔軟に検出できます。
- **対称操作の内訳表示**: 検出された対称要素（回転軸 $C_n$、鏡映面 $\sigma$、反転中心 $i$、回反軸 $S_n$）の詳細をリスト形式で確認できます。

-----

## 2. 構造の完全対称化（Symmetrization）

- **座標の対称部分空間への射影**: 検出された点群の対称操作に基づき、等価な結合長や結合角を平均化して数学的に完全な対称構造へと補正。
- **量子化学計算の前処理**: Gaussian, ORCA, GAMESS, PySCF などの計算プログラムは、分子が完全な対称性を持つ場合にアーベル点群／非アーベル点群の対称性を利用して SCF 反復計算を大幅に高速化し、分子軌道や振動モードに既約表現ラベルを正しく付与できます。
- **インタラクティブなプレビュー**: 対称化による座標変位を画面上で事前確認してからエディタ本体へ適用できます。

-----

## 利用上の注意

解析には実在元素と有限の座標が必要です。回転の次数は各対称回転の繰り返しも含めて求めます。スキャンのキャンセルはバックエンドの完了まで待つ場合があります。

-----

## 3. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: Molecule Comparator](./Plugin-Molecule-Comparator-JP) — 複数分子の 3D 重ね合わせと RMSD 評価
- [プラグイン: Camera Position Setter](./Plugin-Camera-Position-Setter-JP) — 主軸や対称面に合わせた視点整列

-----

*このページは **Symmetry Analyzer v2026.12.24** を対象に、2026-12-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
