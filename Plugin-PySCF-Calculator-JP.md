# Plugin: PySCF Calculator（日本語）

> [!WARNING]
> **v5.1.4 以前をお使いの方は v5.1.5 へ更新してください。** 更新の前にプロジェクトを保存してください。v5.1.4 以前には、エラーを出さずに誤った結果になる不具合（Wrong results）がありました。
> - **対称性の高い分子の自由エネルギー**: 座標が丸められた、またはわずかに歪んだ構造で回転対称数が小さく見積もられ（CH₄ で 12 ではなく 3）、確認した例では G が 0.7〜1.9 kcal/mol ずれていました。使われた値はログと熱化学の表で確認できます。
> - **Enable Symmetry**: 停留点でない構造が「consistent with a minimum」と表示されることがありました。
> - **緩和スキャン**: 最終エネルギーが、その構造とは別の SCF 解のものになることがありました。
> - **振動・スキャンの表示画面**: 編集前の構造で Run される、アニメーション中にプロジェクトを保存すると変位した構造が保存される、後から開いた分子がスキャンの構造に置き換わる、という場合がありました。
> - **数値でない収束しきい値**（`10^-10` など）が、通知なしで既定値に置き換えられていました。
> - **プラグインの再読み込み**で、プロジェクトの PySCF 設定と結果履歴が消えていました。
>
> **v5.1.3 以前をお使いの方は v5.1.4 へ更新してください。** v5.1.3 以前には、エラーを出さずに誤った値を出す不具合（Wrong results）がありました。
> - **完全にはまっすぐでない直線分子**を非直線分子として解析していました。変角振動が 1 つ抜け、ZPE・エントロピー・H・G が誤っていました（N₂O で G が 1.6 kcal/mol）。直線分子なのに振動が 3N−5 個ではなく 3N−6 個になっている結果は、計算し直してください。
> - **Enable Symmetry と数値 Hessian を使った直線分子**では、変角振動がほぼ 0 または虚数になっていました。溶媒中の振動数計算は数値 Hessian が必要なため、同じ影響を受けます。
> - **溶媒中の TDDFT** では、どの溶媒でも水の光学誘電率を使っていました。励起エネルギーのずれは、トルエンで最大約 40 meV です。
> - **構造最適化後の最後の SCF** が、最適化した電子状態とは別の状態に収束することがありました（一重項 O₂ の UHF で確認。閉殻分子では見つかっていません）。
>
> **v5.0.3 以前をお使いの方は v5.1.0 へ更新してください。** 以前のバージョンには、画面上では気づきにくい不具合（Wrong results）がありました。`def2`・`ma-def2`・`LANL2` 基底で有効内殻ポテンシャル（ECP）が適用されず重原子（Rb 以降）のエネルギーと構造が誤っていたほか、未収束の構造最適化が収束済みとして報告されていました。5.0.4 以前の結果ウィンドウの表示不具合も 5.1.0 で修正済みです。該当する重原子の計算やステップ上限に達した最適化は **v5.1.0** で再計算してください。
>
> **v5.1.1 以前をお使いで、次のいずれかに当てはまる方は v5.1.2 へ更新してください。** 同位体ラベル（D、¹³C など）と ECP を使う基底（Rb 以降の `def2-*`、`ma-def2-*`、`lanl2dz`）を組み合わせると、ラベルのない ECP 付きの原子すべてに別の元素の質量が使われ、振動数と熱化学の値が誤っていました（lanl2dz の Cl に窒素の質量、def2 の I にマンガンの質量）。両方を組み合わせた振動数計算はやり直してください。また、振動数ビューアでモードを表示中、またはアニメーション再生中にジョブを実行すると、変位した構造が投入されていました。**Run** は先にビューアを閉じ、エディタの構造を元に戻すようになりました。

**PySCF Calculator** は [PySCF](https://pyscf.org/) をバックエンドとして、MoleditPy 内で実際の量子化学計算を実行します：一点エネルギー、構造最適化、遷移状態探索、振動数解析、TD-DFT、剛体/緩和ポテンシャルエネルギー面スキャンに加え、得られた分子軌道・電子密度・静電ポテンシャルを見るための対話的な3Dビューアを備えます。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy_pyscf-calculator`](https://github.com/HiroYokoyama/moleditpy_pyscf-calculator) |
| 作者 | HiroYokoyama |
| 対応 OS | macOS, Linux, WSL のみ（PySCF にはネイティブの Windows ビルドがありません） |
| 対応 Python | `>=3.9, <3.15` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | GPLv3 (retained) |
| メニュー位置 | `Extensions ▸ PySCF Calculator...` |
| 追加の依存関係 | PySCF, GeomeTRIC, NumPy, Matplotlib, PySide6；任意：pyberny（予備の最適化器）、pyscf-dispersion（D3/D4 — Apple Silicon の Mac では入れないこと。入手できる唯一の wheel で `import pyscf` が失敗します） |

インストール方法については [Official Plugins](./Official-Plugins-JP) を参照してください。

動画: [PySCF Calculator for MoleditPy – DFT, Orbitals & Scans in One Editor](https://www.youtube.com/watch?v=Iwm9JFXpXE4)

プラグインの GPLv3 を維持し、作者自身のコードにのみ geomeTRIC との組み合わせの追加許可を付与しています。geomeTRIC 1.1.1 の BSD 3-clause Non-AI 条件は変更されません。独立した第三者コードの再ライセンスではありません。[追加許可](https://github.com/HiroYokoyama/moleditpy_pyscf-calculator/blob/main/GEOMETRIC_EXCEPTION)と[適用範囲](https://github.com/HiroYokoyama/moleditpy_pyscf-calculator/blob/main/LICENSING.md)を確認してください。

-----

## 1. 概要

ダイアログには2つのタブがあります — バックグラウンドスレッドでジョブを設定・実行する **Calculation** タブと、ジョブの出力フォルダを読み込んで軌道、密度/ESP 表面、軌道エネルギー図、（振動数ジョブの場合は）熱力学的性質を確認する **Visualization** タブです。各実行はそれぞれ独自の `output/job_N` フォルダに書き込まれるため、異なるジョブの結果やチェックポイントが衝突することはありません。

-----

## 2. Calculation タブ

**Calculation Settings:**

| 項目 | 選択肢 |
| :--- | :--- |
| Job Type | Energy, Geometry Optimization, Frequency, Optimization + Frequency, Transition State Optimization, TS Optimization + Frequency, TDDFT, Rigid Surface Scan, Relaxed Surface Scan |
| Configure Scan | 2つのスキャン系ジョブタイプでのみ表示されるボタン — Scan Configuration ダイアログ（§2.1）を開く |
| N States | スピンボックス（1–100、デフォルト 10）、TDDFT の場合のみ表示 |
| Hessian | Analytic または Numerical（有限差分）、振動数ジョブの場合のみ表示。Numerical は解析勾配の中心差分（勾配計算 6 × 原子数 回）；溶媒中の振動数（PySCF の ddCOSMO 解析 Hessian は動作しません）や解析 Hessian のない手法に使います |
| Temperature / Pressure | 熱化学の条件（K、atm；デフォルト 298.15 K、1 atm）、振動数ジョブの場合のみ表示 |
| Method | RKS, RHF, UKS, UHF, ROKS, ROHF |
| Functional | K 系メソッドでのみ有効。GGA（B3LYP, PBE, BP86, BLYP, PW91）；Hybrid GGA（PBE0, B3PW91, HSE06）；Meta-GGA（TPSS, SCAN, r²SCAN, M06-L）；Hybrid Meta-GGA（M06, M06-2X, TPSSh, M11）；Range-Separated（ωB97X-V, ωB97M-V, CAM-B3LYP, LRC-ωPBE, LRC-ωPBEh）；LDA（LDA, SVWN） |
| Basis Set | Pople（STO-3G から 6-311++G(3df,3pd) まで）、Dunning cc-pVDZ/TZ/QZ/5Z と aug- 変種、Karlsruhe def2-SVP/TZVP/QZVP/TZVPP/QZVPP、最小拡張の "ma-" def2 変種、LANL2DZ |
| Solvent | None (Vacuum), Water, Ethanol, Methanol, Acetone, THF, Chloroform, Dichloromethane, Toluene, Benzene — ddCOSMO、すべてのジョブタイプに適用 |
| Dispersion | None, D3(BJ), D3(zero), D4（`pyscf-dispersion` が必要；VV10 を含む ωB97X-V/ωB97M-V とは併用不可） |
| Charge / Spin Multiplicity | 電荷 -5..5、多重度 Singlet..Sextet；**Auto Detect** ボタンで読み込んだ分子から両方を自動入力（分子が既に読み込まれていれば、ダイアログを開いてから約100&nbsp;ms後に自動実行もされます。自動実行では、自分で選んだ UKS/UHF は変わりません） |
| Max Threads / Max Memory | 0（自動）から最大64スレッド；500–256000&nbsp;MB |
| Enable Symmetry / Break Initial Guess Symmetry | チェックボックス — 前者は点群対称性を使用（入力の向きは保持）；後者は閉殻の UHF/UKS をスピン対称性を破った初期推測から開始（一重項ジラジカル、反強磁性的結合） |
| Max SCF Cycles | 1–2000、デフォルト 100 |
| Conv. Tolerance | テキストフィールド、デフォルト `1e-9` |
| DFT Grid Level | 0–9、デフォルト 3 |
| Output Dir | デフォルトは `~/PySCF_Results`、Browse ボタンあり |

開殻の RHF/RKS ジョブは自動的に UHF/UKS に切り替わります。**Save as Default** で現在の設定を今後のセッションの初期値として保存します（すべての設定はプロジェクトにも保存されます）。**Run Calculation** / **Stop** はバックグラウンドのワーカースレッドを制御し、不確定プログレスバーとログペインがライブ更新されます。ジョブが出力するもの — PySCF の出力、C ライブラリの出力、プラグインの要約 — はすべてジョブの `pyscf.out` にも書き込まれます。

各ジョブは `pyscf_input.py`（その SCF を再現する単独のスクリプト）も書き出し、双極子モーメントと Mulliken 電荷をログに出します。振動数ジョブは虚振動の数をジョブの目的 — 極小なら0個、遷移状態ならちょうど1個 — と照合し、合わなければ警告します。SCF が収束しなかった場合はどのジョブタイプでも報告されます。

### 2.1 Scan Configuration ダイアログ

2つのスキャン系ジョブタイプでは、**Configure Scan** をクリックすると3Dビューアで2、3、または4個の原子をクリックするよう求めるダイアログが開きます — クリックした原子数によって、スキャン座標が結合・角度・二面角のいずれかに自動判定されます。現在の選択、座標タイプ、現在値に加えて Start/End/Steps フィールド（デフォルト 10 ステップ）が表示されます。ダイアログを開いている間はメインウィンドウを一時的に測定選択モードに切り替え、200&nbsp;ms ごとに3D選択をポーリングしてプレビューをライブ更新し、閉じると元のモードに戻します。

-----

## 3. Visualization タブ

- **Result Folder** — 読み取り専用のパスと **Load Result Folder...** ボタン。チェックポイントベースの結果（`pyscf.chk` / `checkpoint.chk`）とスキャン結果フォルダ（`scan_results.csv` + `scan_trajectory.xyz`）のどちらであるかを自動判定します。
- **Load Optimized Structure** — 最適化されたジオメトリをメインの2D/3Dエディタに読み戻します（5.1.0 から最適化ジョブのみに表示。一点・振動数・TD-DFT ジョブがエディタ上の編集を上書きしなくなりました）。
- **Post-Calculation Analysis** グループ：自動生成された軌道/プロパティのリスト（占有/仮想 MO、HOMO/LUMO、密度オプション）、任意軌道のための手動 MO インデックス入力、**Generate & Visualize Selected**（オンデマンドで cube ファイルを構築）、**Show Orbital Energy Diagram**、**Show Thermodynamic Properties**（Frequency ジョブの後にのみ有効）。
- **Visualization Controls**（MO/密度 cube 用）：等値（0.0001–10.0、デフォルト 0.04）、正/負を別々に指定できるカラーピッカー、不透明度スライダー（デフォルト 40%）。
- **ESP Mapping Controls**（マッピング済み/ESP 表面の場合のみ表示）：表面等値（デフォルト 0.004）、**Fit** ボタン付きの最小/最大カラーレンジ（表面の値分布に自動フィット）、カラーマップのドロップダウン（jet, jet_r, bwr, bwr_r, seismic, seismic_r, coolwarm, coolwarm_r, viridis, viridis_r — デフォルト jet_r）、不透明度。

### 3.1 Orbital Energy Diagram

対話的な HOMO/LUMO エネルギー準位プロット：準位をクリックすると（必要なら生成した上で）その cube を3D表示、ドラッグでズーム、スクロールでパン、ダブルクリックで HOMO–LUMO ギャップの表示に戻す、eV/Hartree 単位の切り替え、**Save to PNG**（UI 装飾を自動的に隠してきれいな図を保存）。

### 3.2 Thermodynamic Properties ダイアログ

Frequency 系ジョブの後にのみ有効になる独立したウィンドウで、熱化学量のテーブルと **Export CSV** を表示します。

-----

## 4. 典型的なワークフロー

1. MoleditPy で分子を作成または読み込み、`Extensions ▸ PySCF Calculator...` を開く。
2. Calculation タブで Job Type、Method/Functional、Basis、Solvent、電荷/スピン（または Auto Detect）を選び、リソース上限を設定する。スキャンジョブの場合は Configure Scan をクリックし、3Dビューアで原子を選ぶ。
3. Run Calculation を実行し、ログとプログレスバーを確認する。必要なら Stop で中断する。
4. 完了すると自動的に Visualization タブに切り替わる（または Load Result Folder で過去のジョブを開く）。
5. 軌道/プロパティを選択して Generate & Visualize し、等値/色/不透明度や ESP のカラーマップ/レンジを調整する。必要に応じて Orbital Energy Diagram や Thermodynamic Properties を開く。

-----

## 利用上の注意

計算・スキャンのキャンセルはネイティブ処理の完了まで待つ場合があります。構造の取り込みは指定したポリシーに従います。Broken-symmetry の初期化と TDDFT の状態数は設定に保存し、計算ごとに出力フォルダーを用意します。

開殻の参照（UHF/UKS、ROHF/ROKS）による TDDFT では、一重項に三重項などが混ざるため、状態のスピンが決まっていないことを表に明記します。計算後に動かした、または差し替えた分子に等値面を重ねると、ログとステータスバーで知らせます。停止・失敗・未収束の構造最適化を読み込んでも、エディタの構造は置き換わりません。**Load Optimized Structure** を使えば取り込めます。

-----

## 5. See also

- [Official Plugins](./Official-Plugins-JP) — プラグイン全カタログ
- [Plugin: ORCA Result Analyzer](./Plugin-ORCA-Result-Analyzer-JP) — ORCA 出力に対する同様の解析ワークフロー
- [Tips for force-field selection in 3D optimization](https://github.com/HiroYokoyama/python_molecular_editor/wiki/Tips-for-force-field-selection-in-3D-optimization-JP) — 高コストな PySCF ジョブを実行する前の構造クリーンアップ

-----

*このページは **PySCF Calculator v5.1.6** を対象に、2026-12-25 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
