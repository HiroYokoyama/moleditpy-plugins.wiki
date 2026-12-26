# プラグイン: Gaussian Freq Analyzer

> **引退しました。** このプラグインは Plugin Installer に表示されなくなりました。後継の [Gaussian Result Analyzer](https://github.com/HiroYokoyama/moleditpy_gaussian_result_analyzer) を使用してください。インストール済みの場合、Plugin Installer に移行先として表示されます。以下は旧版の記録です。

**Gaussian Freq Analyzer** は、Gaussian のフォーマット済みチェックポイントファイル（`.fchk`, `.fch`, `.fck`）から振動数計算の結果を読み込み、IR スペクトルの表示、3D での基準振動のアニメーション、GIF の書き出しを行うプラグインです。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) 内に同梱 (`plugins/_old/Gaussian_Freq_Analyzer`) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9, <3.15` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `.fchk` ファイル関連付け（Gaussian FCHK Loader 経由）および `Plugin ▸ Gaussian Freq Analyzer` |
| 追加依存関係 | なし（MoleditPy 環境の RDKit, PySide6, NumPy, Pillow を使用） |

全カタログは [Official Plugins (JP)](./Official-Plugins-JP) を参照してください。

-----

## 1. 振動数データを開く

`.fchk`、`.fch`、`.fck` ファイルを開くかドロップします。`Plugin ▸ Gaussian Freq Analyzer` や **Open FCHK File** からも開けます。[Gaussian FCHK Loader](./Plugin-Gaussian-FCHK-Loader-JP) がある場合は、先にローダーがファイルを受け取って渡します。

構造、振動数（cm⁻¹）、IR 強度（km/mol）、基準振動を読み取ります。

-----

## 2. IR スペクトル

モードの表には、番号、振動数、強度を一覧にします。**Scaling Factor** で振動数にスケール因子を掛けます。

**Show Spectrum** は、ガウス関数で幅を付けた IR スペクトルを描きます。半値全幅（FWHM）と波数の範囲を設定でき、データは CSV、図は PNG で保存できます。

-----

## 3. 3D アニメーションと GIF 出力

- 表でモードを選び、**Play** を押すとアニメーションを再生します。**Amplitude** と **FPS** で動きを調整します。
- **Show Vectors** は、原子に変位の矢印を表示します。矢印の大きさは **Scale** で変えます。
- **Export GIF** は、ループする GIF を保存します。フレームレート、背景の透過、高画質を設定できます。
- 構造を置き換えるか、解析画面を閉じると、アニメーションは停止します。

-----

## 4. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: ORCA Freq Analyzer](./Plugin-ORCA-Freq-Analyzer-JP) — ORCA 出力ファイル（`.out`）からの振動数解析
- [プラグイン: Gaussian MO Analyzer](./Plugin-Gaussian-MO-Analyzer-JP) — `.fchk` ファイルからの分子軌道可視化
- [プラグイン: Gaussian FCHK Loader](./Plugin-Gaussian-FCHK-Loader-JP) — `.fchk` ファイルの自動判別ディスパッチャー

-----

*このページは **Gaussian Freq Analyzer v2026.11.05** を対象に、2026-11-05 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
