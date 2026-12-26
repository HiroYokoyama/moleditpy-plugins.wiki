# プラグイン: Symmetry Analyzer

**Symmetry Analyzer** は、`pymatgen` で分子の点群を調べ、わずかに歪んだ 3D 構造をその点群に合わせて対称化するプラグインです。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) 内に同梱 (`plugins/Symmetry_Analyzer`) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `3D Edit ▸ Symmetrize...` |
| 追加依存関係 | `pymatgen`（`pip install pymatgen`） |

プラグインの全一覧は [Official Plugins (JP)](./Official-Plugins-JP) を参照してください。

-----

## 1. 点群の解析

3D 座標があり、実在の元素だけからなる分子を開いて、**3D Edit ▸ Symmetrize...** を選びます。

1. **Min Tol (Å)**（既定値 0.01）と **Max Tol (Å)**（既定値 0.5）を設定します。この範囲の許容誤差を順に調べます。約 0.7 Å を超えると別々の原子が同一視されるため、結果に意味がなくなります。
2. **Analyze (Scan)** を押します。スキャン中はボタンが **Stop** になります。停止しても、それまでの結果は表示されます。
3. **Likely Point Groups** に、$C_{2v}$ や $T_d$ などの点群と、その点群になる許容誤差の範囲が並びます。ほぼ対称な構造は、許容誤差を緩くすると高い対称性の点群になります。
4. **Symmetry Operations** に、選んだ点群の対称操作が並びます。1 つ以上選ぶと、軸・面・反転中心を 3D ビューに描きます。**Operation Details** には行列を表示します。

-----

## 2. 構造の対称化

点群を選んで **Symmetrize Detected** を押します。点群の対称操作にわたって原子位置を平均します。結果は元に戻せます。事前のプレビューはありません。量子化学計算の前に対称化すると、計算プログラムが対称性を利用できます。

スキャンの後に分子を変更した場合は、もう一度 **Analyze (Scan)** を実行してください。対称操作で対応する原子が見つからない場合は、構造が崩れるおそれがあるため、適用前に確認します。

-----

## 3. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: Molecule Comparator](./Plugin-Molecule-Comparator-JP) — 複数分子の 3D 重ね合わせと RMSD 評価
- [プラグイン: Camera Position Setter](./Plugin-Camera-Position-Setter-JP) — 軸方向・等角投影ビュー、回転、ズーム、視点の保存

-----

*このページは **Symmetry Analyzer v2026.12.24** を対象に、2026-12-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
