# プラグイン: Gaussian Freq Analyzer

> **引退しました。** このプラグインは Plugin Installer に表示されなくなりました。後継の [Gaussian Result Analyzer](https://github.com/HiroYokoyama/moleditpy_gaussian_result_analyzer) を使用してください。インストール済みの場合、Plugin Installer に移行先として表示されます。以下は旧版の記録です。

**Gaussian Freq Analyzer** は、Gaussian のフォーマット済みチェックポイントファイル（`.fchk`, `.fch`, `.fck`）から振動数計算結果を読み込み、インタラクティブな赤外（IR）スペクトル表示、3D ビューアでのノーマルモード（基準振動）のアニメーション表示、およびアニメーション GIF の書き出しを行う解析プラグインです。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) 内に同梱 (`plugins/Gaussian_Freq_Analyzer`) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9, <3.15` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `.fchk` ファイル関連付け（Gaussian FCHK Loader 経由）および `Plugins ▸ Gaussian Freq Analyzer...` |
| 追加依存関係 | なし（MoleditPy 環境の RDKit, PySide6, NumPy, Pillow を使用） |

全カタログは [Official Plugins (JP)](./Official-Plugins-JP) を参照してください。

-----

## 1. Gaussian 振動数データの読み込み

- **自動ディスパッチ**: `File ▸ Open` やドラッグ＆ドロップで `.fchk` ファイルを開くと、ファイル内に振動数データが含まれている場合に **Gaussian FCHK Loader** から自動的に本プラグインへと引き渡されます。
- **メニューからの起動**: `Plugins ▸ Gaussian Freq Analyzer...` から直接ファイルを選択して起動することも可能です。
- **取得されるデータ**: 調和振動数（$\mathrm{cm^{-1}}$）、赤外線吸収強度（$\mathrm{km/mol}$）、換算質量、力の定数、および各原子の直交座標変位ベクトル。

-----

## 2. インタラクティブ IR スペクトル

- **シミュレーション IR 曲線**: 計算された棒グラフ状の遷移強度に対し、ローレンツ関数またはガウス関数による線幅ブロードニングを適用してリアルタイムに連続スペクトルを描画。
- **直感的なスペクトル操作**: 拡大・縮小・パン・ピーク位置の追従など、赤外全波長域（$0 - 4000\ \mathrm{cm^{-1}}$）を自由にナビゲーションできます。
- **振動モード一覧テーブル**: 振動番号、波数（$\mathrm{cm^{-1}}$）、対称性、IR 吸収強度、虚振動（遷移状態の虚数周波数）が整理されたテーブルを表示。

-----

## 3. 3D ノーマルモードアニメーションと GIF 出力

- **3D 振動アニメーション**: テーブルで振動モードを選択すると、MoleditPy の 3D ビューア上で原子が固有ベクトルに沿って周期的に振動する様子がリアルタイム表示されます。
- **変位スケーリング**: 振幅倍率をスライダーで調整し、微小な骨格伸縮や環の呼吸振動、面外変角振動を強調表示できます。
- **変位ベクトルの矢印表示**: 各原子の運動方向を示す 3D 矢印の表示／非表示を切り替え可能。
- **アニメーション GIF の書き出し**: 選択した基準振動のアニメーションを、学会発表スライドや講義資料向けにアンチエイリアス処理付きのループ GIF として保存できます。

-----

## 利用上の注意

FCHK 入力には、宣言数と一致する完全で有限の座標・質量・振動特性・モードベクトルが必要です。構造を置き換える、または解析画面を閉じるとアニメーションは停止します。

-----

## 4. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: ORCA Freq Analyzer](./Plugin-ORCA-Freq-Analyzer-JP) — ORCA 出力ファイル（`.out`）からの振動数解析
- [プラグイン: Gaussian MO Analyzer](./Plugin-Gaussian-MO-Analyzer-JP) — `.fchk` ファイルからの分子軌道可視化
- [プラグイン: Gaussian FCHK Loader](./Plugin-Gaussian-FCHK-Loader-JP) — `.fchk` ファイルの自動判別ディスパッチャー

-----

*このページは **Gaussian Freq Analyzer v2026.11.05** を対象に、2026-11-05 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
