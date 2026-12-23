# Plugin: OrbMol Calculator（日本語）

**OrbMol Calculator** は、[OrbMol](https://github.com/orbital-materials/orb-models) を ASE 計算機経由で使う、機械学習ポテンシャルの計算プラグインです。金属錯体、イオン、開殻種を含む、ほぼすべての元素の分子について、DFT に近い精度（ωB97M-V/def2-TZVPD）のエネルギーと力を出します。

> [!WARNING]
> **v0.2.1 以前をお使いの方は v0.2.2 へ更新してください。** 同じセッションで前に使った精度へ戻すと、最後に読み込んだモデルの精度で計算されていました。振動の再生中に保存したファイルやプロジェクトは、ずれた座標を含むことがあるので確認してください。直線分子で 3N-6 個のモードが出ている振動数は、計算し直してください。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy_orbmol_calculator`](https://github.com/HiroYokoyama/moleditpy_orbmol_calculator) |
| 作者 | HiroYokoyama |
| 対応 OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.12, <3.13` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `Extensions ▸ OrbMol Calculator...` |
| 追加の依存関係 | `orb-models`（`pip install orb-models`。PyTorch も入ります）。**Python 3.12 のみ**：orb-models 0.7.0 は `dm-tree==0.1.8` に固定されており、これには Python 3.13 以降用のホイールがなく、ソースからもビルドできません。PyTorch は 2.16 より前の版が必要です。orb-models 0.7.0 が使う `torch.jit.script` が PyTorch 2.16 で削除されたためです（`pip install "torch<2.16" orb-models`）。NVIDIA GPU のないマシンでは、先に PyTorch の CPU 版を入れてください（`pip install "torch<2.16" --index-url https://download.pytorch.org/whl/cpu`）。各モデルの最初の計算で重み（約 100 MB）をダウンロードし、以降はオフラインで動きます。 |

インストール方法については [Official Plugins](./Official-Plugins-JP) を参照してください。

![OrbMol Calculator](https://raw.githubusercontent.com/HiroYokoyama/moleditpy_orbmol_calculator/main/docs/screenshot.png)

-----

## 1. 機能

- **計算の種類**：一点計算、構造最適化、調和振動数、最適化に続く振動数計算。
- **モデル**：公開されているすべての OrbMol モデル。OrbMol-v2（学習した長距離クーロン項を追加、既定）、OrbMol-v1 conservative（力は厳密なエネルギー勾配）、OrbMol-v1 direct（最速。力は直接予測）。
- **精度**：Automatic（0.2.3 からの既定。振動数を含むタスクは float32-highest、ほかは float32-high）、float32-high、float32-highest、float64。
- **得られる量**：全エネルギー（eV、Hartree、kcal/mol）、力（最大・RMS）、虚数モードに印を付けた振動数とゼロ点エネルギー。0.7.0 より後の orb-models では、OrbMol-v2 の実験的な原子電荷と、それから求めた双極子も出ます。
- **構造最適化**：LBFGS、BFGS、FIRE（ASE）。ステップごとのエネルギーと最大の力のリアルタイムグラフ、ステップ表、Cancel 付き。最適化した座標は undo のチェックポイント付きでエディタに戻ります。
- **振動数**：力からの数値ヘシアン。並進と回転は除去されます。
- **振動モード**：上記のとおり。スティックスペクトルはバンド位置のみです。orb-models 0.7.0 は原子電荷を出さないためで、電荷を出す後のリリースでは近似的な IR 強度が付きます。
- **電荷とスピン**：分子から読み取るか手で指定します。どのモデルも任意の電荷と多重度を受け付けます。d・f ブロック金属を含む XYZ や、化学チェックを省いて読み込んだ XYZ には電荷とスピンの情報がないため、Run の前に使う値を表示して確認します（0.2.1。以前のバージョンではエラーで停止していました）。
- **デバイス**：CPU、CUDA、自動。
- **概要**：エネルギーを上に、そのほかの結果をラベル付きの表に並べ、警告は強調され、プレーンテキストの Copy ボタンがあります。計算はバックグラウンドスレッドで動き、ダイアログは固まりません。
- **レイアウト**：Tblite Calculator と同じく、設定は左のスクロールする列（マウスホイールはポインタ下の入力欄を変えずに列をスクロールします）、概要と結果タブは右にあります。
- **保存**：Save plot で最適化グラフや IR スペクトルを PNG・SVG・CSV に保存します。Save GIF で選んだモードのアニメーションを、FPS・透明背景・高画質・矢印の倍率を指定して保存します。Save results でテキストレポート（`.txt`）と計算結果の JSON（`.json`）を書き出し、Load results で保存した結果を分子ごと再表示します。最適化では各ステップの最大の力も記録します。

## 2. 対応元素

H から Bi まで（原子番号 1〜83）。OMol25 の学習データの範囲です。

## 3. 注意

- 3 つのモデルはどれも ωB97M-V を基準にしているので、エネルギーは同じスケールです。
- 振動数は停留点でのみ意味を持ちます。最大の力が 0.05 eV/Å を超えると概要に警告が出るので、その場合は「最適化＋振動数」を使ってください。
- direct モデルの力は厳密なエネルギー勾配ではないため、振動数は conservative モデルより信頼性が低くなります。
- OrbMol は分子で学習されており、周期系はここでは扱えません。
- orb-models 0.7.0 と `aimnet` は `nvalchemi-toolkit-ops` の必要なバージョンが違うため、これらのリリースでは OrbMol Calculator と AIMNet2 Calculator を同じ Python 環境に入れられません。

## 4. 引用

OrbMol の結果を使う場合は、Orb-v3 の論文（Rhodes et al., 2025, arXiv:2504.06231）、OMol25 データセット（Levine et al., 2025, arXiv:2505.08762）、このプラグイン [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25275686.svg)](https://doi.org/10.5281/zenodo.25275686) を引用してください。orb-models と OrbMol の重みは、Orbital Materials により Apache-2.0 ライセンスで公開されています。

-----

## 5. See also

- [Official Plugins](./Official-Plugins-JP) — プラグインの一覧
- [AIMNet2 Calculator](./Plugin-AIMNet2-Calculator-JP) — 同じ構成で、バックエンドが違うもの
- [Tblite Calculator](./Plugin-Tblite-Calculator-JP) — GFN-xTB の計算

-----

*このページは **OrbMol Calculator v0.2.3** を対象に、2026-12-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
