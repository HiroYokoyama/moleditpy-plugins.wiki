# Plugin: PMEFF（日本語）

**PMEFF**（"Python Molecular Editor Force Field"）は、周期表全体（Z=1–118）をカバーする、依存関係の少ない自己完結型の汎用力場です。**DFT 実行前の構造クリーンアップツール** として使用します。パラメータは Pyykkö の共有結合半径などの元素特性に基づきます。

> [!WARNING]
> **v2.0.3 以前をお使いの方は v2.1.0 へ更新してください。** 水素の電気陰性度が高すぎた（2.20 のところ 4.25）ため、C-H と N-H の水素が負に帯電し、N-H...O 水素結合が反発になり、金属と水素の結合が最大 0.20 Å 短くなっていました。水素結合を含む構造と金属ヒドリドは最適化し直してください。両バージョンのエネルギーは比較しないでください。
>
> **v2.0.2 以前をお使いの方は v2.0.3 へ更新してください。** 以前のバージョンでは、Au(I)・Ag(I)・Cu(I)・Hg(II) など 2 配位の d ブロック金属が、180° ではなく 90〜111° に曲がっていました。原子を追加・削除すると、配位構造の上書き指定が別の原子に移ることがあり、最適化中にできた水素結合は計算に入っていませんでした。該当する構造は最適化し直してください。
>
> **v2.0.1 以前をお使いの方は v2.0.2 へ更新してください。** 以前のバージョンでは、超原子価の典型元素の形が崩れたまま「converged」と表示されていました。I3⁻ と XeF2 は 90° に曲がり、SF4、XeF4、ClF3、PF5、SF6 と、対イオンとしてよく使う PF6⁻ も形を保てませんでした。該当する構造は最適化し直してください。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy_pmeff-plugin`](https://github.com/HiroYokoyama/moleditpy_pmeff-plugin) |
| 作者 | HiroYokoyama |
| 対応 OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | 選択可能な最適化手法 **PMEFF (v1.5.2)** + `Analysis ▸ Optimize with PMEFF` + `Analysis ▸ PMEFF Single-Point Energy` + `Analysis ▸ PMEFF Minimum Check (Vibrational)` + `Settings ▸ PMEFF Settings...` + `3D Edit ▸ PMEFF Metal Geometry Override...` |
| 追加の依存関係 | NumPy, RDKit |

インストール方法については [Official Plugins](./Official-Plugins-JP) を、MoleditPy 標準の最適化手法との比較については [Tips for force-field selection in 3D optimization](https://github.com/HiroYokoyama/python_molecular_editor/wiki/Tips-for-force-field-selection-in-3D-optimization-JP) を参照してください。

-----

## 1. 概要

PMEFF はメインアプリの **Optimize 3D** で選べる最適化手法です。"PMEFF (v1.5.2)" を選ぶと、分子のコピーをバックグラウンドで計算し、進捗とキャンセルのダイアログを表示します。最適化・単一点の結果はステータスバーに表示し、最小点チェックのみ簡潔な結果ダイアログと **Details…** からの全データ表示を利用できます。設定と金属配位ジオメトリの上書きも利用できます。

-----

## 2. 力場の項

- **Bonds（結合）** — Morse（オプション）または調和振動子、極性結合の平衡長短縮を含みます。
- **Angles（角度）** — 調和振動子で、混成に基づく平衡角、sp³ N/O/S/P 中心の孤立電子対圧縮、3員環内での余弦定理に基づくターゲット角、直線状 sp 中心のための `k(1+cosθ)` 項を持ちます。
- **Torsions（二面角）** — 混成に応じて2、3、または6回対称のコサイン型二面角項と、π 性で重みづけされた2回対称の障壁。
- **Out-of-plane（面外）** — sp² 3配位中心へのピラミッド化ペナルティ。
- **Van der Waals** — 12-6 Lennard-Jones、原子ごとの半径 = 共有結合半径 + 0.90&nbsp;Å、Lorentz–Berthelot 混合則、1-2/1-3 ペアは除外、1-4 ペアは深さ半分。
- **Electrostatics（静電）** — シールド付きクーロン相互作用を伴う動的 QEq（電荷平衡化）で、最適化中に再計算されます。
- **Hydrogen bonds（水素結合、オプション）** — N/O/F/S のドナー/アクセプターに対する幾何依存の D–H···A 項：12-6 動径項 × `min(cos(∠DHA), 0)²`。180°を優先し、90°以下では水素結合補正をゼロにします。
- **Dispersion（分散、オプション）** — LJ 項に重ねた Becke-Johnson ダンピング付き C₆/r⁶。

電子効果（QEq + シールド付きクーロン）は、4配位の d⁸ 金属（Ni, Pd, Pt, Rh, Ir, Au）に平面四配位ターゲットを、6配位の d ブロック金属に八面体ターゲットを割り当てます — 自動判定が誤っている場合にこれを修正できるのが **Metal Geometry Override** テーブル（§4）です。超原子価の典型元素は、電子効果がオフでも VSEPR の形になります（2.0.2）。

-----

## 3. PMEFF Settings ダイアログ

`Settings ▸ PMEFF Settings...` には、最大ステップ数と、オプション項ごとのチェックボックス・説明ラベルが表示されます。

| 項 | デフォルト |
| :--- | :--- |
| 最大最適化ステップ数 | 1,000（1～100,000） |
| Electronic effects（QEq 動的電荷 + 平面四配位/八面体の金属ターゲット） | On |
| Morse bond stretching | On |
| Hydrogen bond correction | On |
| Dispersion correction | Off |
| Polar bond contraction（極性結合の平衡長短縮。例：Si-O, P=O, B-O, C-F） | On |

下部の **Metal Geometry Override…** ボタンから、以下で説明する同じテーブルを開けます。

-----

## 4. PMEFF Metal Geometry Override ウィンドウ

`3D Edit ▸ PMEFF Metal Geometry Override...` からも直接開けるモードレスウィンドウで、以下を含みます。

- **"Show metals only"** チェックボックス（デフォルトでオン）。
- テーブル：**Atom ID / Element / Neighbors / Geometry** — Geometry は行ごとのドロップダウンで、原子の配位数に適合する選択肢のみに制限されます：Auto, Linear, Trigonal Planar, Square Planar, Tetrahedral, Trigonal Bipyramidal, Square Pyramidal, Octahedral。
- 行は色分けされます：青（未保存の変更）、緑（適用済み）、白（上書きなし）。3Dビューで原子をクリックすると対応する行にジャンプしてハイライトします。
- ボタン：**Apply**（原子を動かさずに上書きを保存）、**Apply and Optimize**（保存して即座に構造を緩和）、**Clear All**、**Close**。

-----

## 5. 最適化と診断

最適化ルーチンは、極小点から遠い領域では FIRE 2.0 ミニマイザーを実行し、収束が近づくと L-BFGS フィニッシャーに引き継ぎます。二面角項とクーロン項を含め、全体を通して解析的勾配を使用します。O(N) のセルリスト探索とベルレリスト（原子がスキン幅の半分を超えて移動すると再構築）、最後の 2&nbsp;Å で CHARMM 型のスイッチング関数を適用した 12&nbsp;Å の van der Waals カットオフ、著しく歪んだ初期構造でも FIRE を安定させるための原子ごとの変位クランプ（デフォルト 1ステップあたり 0.20&nbsp;Å）を使用します。

- **Optimize with PMEFF**（`Analysis` メニュー）は、読み込んだ 3D 構造に PMEFF の最適化を実行します。RDKit のサニタイズに失敗した構造などで本体の Optimize 3D ボタンが無効なときにも使えます。結果は再描画され、元に戻せます。
- **PMEFF Single-Point Energy**（`Analysis` メニュー）は、原子を一切動かさずに9項のエネルギー内訳（結合/角度/二面角/面外/vdW/静電/水素結合/分散/合計）を報告します。
- **PMEFF Minimum Check (Vibrational)**（`Analysis` メニュー）は解析的勾配上で有限差分ヘッシアンを計算し、単位質量の基準振動モード解析を実行して、虚数モードとゼロモードの数、および PMEFF の曲率が極小点と整合するかを報告します。停留点の判断には残留力も確認します。表示するモードは PMEFF の曲率を分類する値です。物理的な振動数には ORCA/Gaussian/PySCF の振動解析を使用します。

-----

## 6. 典型的なワークフロー

1. 特に金属配位が特殊な、大まかな3D構造を描画または読み込む。
2. 必要であれば **PMEFF Metal Geometry Override...** を開き、最適化前に曖昧な金属中心の正しい配位ジオメトリを設定する。
3. Optimize 3D の手法として "PMEFF (v1.5.2)" を選択して実行する。
4. **PMEFF Minimum Check (Vibrational)** を実行し、虚数モードと残留力を確認する。モードと残留力を合わせて停留点を判断します。
5. 必要に応じて **PMEFF Single-Point Energy** を実行し、項ごとのエネルギー内訳を確認する。
6. クリーンアップした構造を ORCA、PySCF、Gaussian のプラグインに渡し、本格的な DFT 計算を行う。

-----

## 利用上の注意

最適化、単一点、最小点チェックはバックグラウンドで実行し、**Calculating…** と **Cancel** を表示します。キャンセル時は元の構造を保持します。最適化・単一点の結果はステータスバーに表示し、最小点チェックは結果ダイアログの **Details…** から全データの表示・コピーができます。最適化は完了した座標を適用し、未収束の場合は `stopped (max iterations)` と表示します。最大ステップ数は Settings で設定でき、既定は1,000です。

**精度:** PMEFF は DFT 前の初期構造を近似的に準備する力場です。定量的な構造・エネルギー・スペクトルには DFT を使用してください。チェックは単位質量の曲率モードを示し、虚振動と残留力を合わせて判断します。物理的な波数や正確な IR/Raman スペクトルには量子化学計算による振動解析が必要です。

GUI 非依存の単独 **`pmeff`** パッケージは NumPy が必須で、RDKit をオプションで利用できます（`pip install "pmeff[rdkit]"`）。最適化 API は進捗・キャンセルのコールバックを提供します。

-----

## 7. See also

- [Official Plugins](./Official-Plugins-JP) — プラグイン全カタログ
- [Tips for force-field selection in 3D optimization](https://github.com/HiroYokoyama/python_molecular_editor/wiki/Tips-for-force-field-selection-in-3D-optimization-JP)

-----

*このページは **PMEFF v2.1.0** を対象に、2026-12-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
