# Plugin: AIMNet2 Calculator（日本語）

**AIMNet2 Calculator** は、[AIMNet2](https://github.com/isayevlab/aimnetcentral) を ASE 計算機経由で使う、機械学習ポテンシャルの計算プラグインです。有機分子について、DFT に近い精度（ωB97M-D3 / B97-3c）のエネルギーと力を、ノート PC の CPU でも動く速さで出します。

> [!WARNING]
> **v0.2.0 以前をお使いの方は v0.2.1 へ更新してください。** 既定のモデルによる閉殻の計算と、開殻の計算（自動で AIMNet2-NSE に切り替わります）を組み合わせた結合エネルギー・イオン化エネルギー・電子親和力は、別々のモデルの値を混ぜています。閉殻の分子も AIMNet2-NSE で計算してください。AIMNet2-rxn は学習していない元素も受け付けていましたが、今は H・C・N・O だけです。振動の再生中に保存したファイルやプロジェクトは、ずれた座標を含むことがあるので確認してください。直線分子で 3N-6 個のモードが出ている振動数は、計算し直してください。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy_aimnet2_calculator`](https://github.com/HiroYokoyama/moleditpy_aimnet2_calculator) |
| 作者 | HiroYokoyama |
| 対応 OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.11, <3.15` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `Extensions ▸ AIMNet2 Calculator...` |
| 追加の依存関係 | `aimnet` と ASE 拡張（`pip install "aimnet[ase]"`。PyTorch も入ります）。NVIDIA GPU のないマシンでは、先に PyTorch の CPU 版を入れる（`pip install torch --index-url https://download.pytorch.org/whl/cpu`）と、数 GB の CUDA ライブラリを避けられます。各モデルの最初の計算で重み（約 9 MB）をダウンロードし、以降はオフラインで動きます。 |

インストール方法については [Official Plugins](./Official-Plugins-JP) を参照してください。

![AIMNet2 Calculator](https://raw.githubusercontent.com/HiroYokoyama/moleditpy_aimnet2_calculator/main/docs/screenshot.png)

-----

## 1. 機能

- **計算の種類**：一点計算、構造最適化、調和振動数、最適化に続く振動数計算。
- **モデル**：公開されているすべての AIMNet2 モデル。AIMNet2（ωB97M-D3、一般的な有機化学、閉殻、既定）、AIMNet2-NSE（ωB97M、ラジカル・三重項などの開殻種）、AIMNet2-2025（B97-3c、推奨される B97-3c モデル）、AIMNet2-B97-3c（旧版）、AIMNet2-rxn（結合の切断と遷移状態付近、中性のみ）、AIMNet2-Pd（B97-3c、暗黙の THF、パラジウム化学）。
- **アンサンブル**：各モデルの 4 つのアンサンブルメンバーから 1 つを選ぶか、4 つの平均を取ります。
- **得られる量**：全エネルギー（eV、Hartree、kcal/mol）、力（最大・RMS）、虚数モードに印を付けた振動数とゼロ点エネルギー。
- **原子電荷**：部分電荷と、それから求めた双極子。
- **構造最適化**：LBFGS、BFGS、FIRE（ASE）。ステップごとのエネルギーと最大の力のリアルタイムグラフ、ステップ表、Cancel 付き。最適化した座標は undo のチェックポイント付きでエディタに戻ります。
- **振動数**：AIMNet2 の解析的ヘシアン。並進と回転は除去されます。
- **振動モード**：上記のとおり。スティックスペクトルには、AIMNet2 の原子電荷から求めた近似的な IR 強度（点電荷による双極子微分）が付きます。DFT の IR スペクトルではなく、定性的な目安です。
- **電荷とスピン**：分子から読み取るか手で指定します。開殻分子を既定のモデルで実行すると AIMNet2-NSE に自動で切り替わり、ほかの閉殻モデルは、黙って閉殻として計算せず拒否します。
- **デバイス**：CPU、CUDA、自動。
- **概要**：エネルギーを上に、そのほかの結果をラベル付きの表に並べ、警告は強調され、プレーンテキストの Copy ボタンがあります。計算はバックグラウンドスレッドで動き、ダイアログは固まりません。
- **レイアウト**：Tblite Calculator と同じく、設定は左のスクロールする列（マウスホイールはポインタ下の入力欄を変えずに列をスクロールします）、概要と結果タブは右にあります。
- **保存**：Save plot で最適化グラフや IR スペクトルを PNG・SVG・CSV に保存します。Save GIF で選んだモードのアニメーションを、FPS・透明背景・高画質・矢印の倍率を指定して保存します。Save results でテキストレポート（`.txt`）と計算結果の JSON（`.json`）を書き出し、Load results で保存した結果を分子ごと再表示します。最適化では各ステップの最大の力も記録します。

## 2. 対応元素

H、B、C、N、O、F、Si、P、S、Cl、As、Se、Br、I。AIMNet2-Pd は As の代わりに Pd を扱い、AIMNet2-rxn は H・C・N・O だけです。ほかの金属はありません。金属錯体には [OrbMol Calculator](./Plugin-OrbMol-Calculator-JP) を使ってください。

## 3. 注意

- 異なるモデル（ωB97M-D3、NSE、B97-3c、B97-3c 2025、rxn、Pd）のエネルギーは基準のスケールが違うので、エネルギーの比較は同じモデルの中だけで行ってください。
- 振動数は停留点でのみ意味を持ちます。最大の力が 0.05 eV/Å を超えると概要に警告が出るので、その場合は「最適化＋振動数」を使ってください。
- アンサンブル平均はエネルギーと力を平均します。部分電荷は出ず、ヘシアンは数値微分になるので約 4 倍遅く（振動数はそれ以上）なります。
- `aimnet` と orb-models 0.7.0 は `nvalchemi-toolkit-ops` の必要なバージョンが違うため、これらのリリースでは AIMNet2 Calculator と OrbMol Calculator を同じ Python 環境に入れられません。

## 4. 引用

AIMNet2 の結果を使う場合は、AIMNet2 の論文（Anstine, Zubatyuk and Isayev, *Chem. Sci.* 2025, doi:10.1039/D4SC08572H）と、このプラグイン [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25275658.svg)](https://doi.org/10.5281/zenodo.25275658) を引用してください。AIMNet2 とその重みは、作者により MIT ライセンスで公開されています。

-----

## 5. See also

- [Official Plugins](./Official-Plugins-JP) — プラグインの一覧
- [OrbMol Calculator](./Plugin-OrbMol-Calculator-JP) — 同じ構成で、バックエンドが違うもの
- [Tblite Calculator](./Plugin-Tblite-Calculator-JP) — GFN-xTB の計算

-----

*このページは **AIMNet2 Calculator v0.2.1** を対象に、2026-12-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
