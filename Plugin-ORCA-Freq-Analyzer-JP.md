# プラグイン: ORCA Freq Analyzer

> **引退しました。** このプラグインは Plugin Installer に表示されなくなりました。後継の [ORCA Result Analyzer](./Plugin-ORCA-Result-Analyzer-JP) を使用してください。インストール済みの場合、Plugin Installer に移行先として表示されます。以下は旧版の記録です。

**ORCA Freq Analyzer** は、ORCA の計算出力ファイル（`.out`, `.log`）から振動数計算結果を読み取り、赤外（IR）スペクトル表示、3D ビューアでの基準振動（ノーマルモード）アニメーション表示、およびアニメーション GIF の書き出しを行う解析プラグインです。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) 内に同梱 (`plugins/ORCA_Freq_Analyzer`) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9, <3.15` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `.out` / `.log` ファイル関連付けおよび `Plugins ▸ ORCA Freq Analyzer...` |
| 追加依存関係 | なし（MoleditPy 環境の RDKit, PySide6, NumPy, Pillow を使用） |

全カタログは [Official Plugins (JP)](./Official-Plugins-JP) を参照してください。

-----

## 1. ORCA 振動数データの読み込み

- **ファイル関連付け**: ORCA の振動数計算（`! NumFreq` または `! AnFreq`）で出力された `.out` や `.log` ファイルを直接開くことができます。
- **取得されるデータ**: 波数（$\mathrm{cm^{-1}}$）、IR 双極子微分強度（$\mathrm{km/mol}$）、ラマン散乱活性（計算されている場合）、換算質量、および直交座標系での変位ベクトル。
- **虚振動の検知**: 負の振動数（虚振動: $\nu < 0\ \mathrm{cm^{-1}}$）を検知するとテーブル上でオレンジ／赤色に強調表示され、遷移状態（虚振動が正確に1個）や高次鞍点の確認が容易です。

-----

## 2. インタラクティブ IR スペクトル

- **シミュレーション IR 曲線**: 各振動モードの離散強度に対し、ローレンツ関数によるブロードニングを適用して滑らかな連続吸収曲線をリアルタイム生成。
- **スペクトル操作**: 指紋領域や官能基特性吸収領域の拡大表示、ピークへのマウスホバーによる精密な波数・強度の読み取りに対応。
- **振動モードテーブル**: 計算されたすべてのモードの周波数、対称性ラベル、吸収強度を整理して一覧表示。

-----

## 3. 3D ノーマルモードアニメーションと GIF 出力

- **リアルタイム 3D 振動表示**: テーブルから任意の振動モードを選択するだけで、MoleditPy の 3D ビューア上で分子が固有ベクトルに沿って滑らかに伸縮・変角運動を開始します。
- **変位スケーリング**: スライダーにより振動の振幅をリアルタイムに拡大・縮小可能。
- **運動ベクトルの重畳表示**: 各原子の振動方向と大きさを 3D 矢印で重ね合わせて表示できます。
- **アニメーション GIF の書き出し**: 選択した基準振動の周期的アニメーションを、高品質なループ再生 GIF ファイルとしてエクスポートできます。

-----

## 利用上の注意

出力内の対応する計算から振動数と基準振動の表を読み取ります。各モードには一意の番号と完全で有限のベクトルが必要です。対象分子を置き換えるとアニメーションは停止します。

-----

## 4. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: Gaussian Freq Analyzer](./Plugin-Gaussian-Freq-Analyzer-JP) — Gaussian `.fchk` ファイルからの振動数解析
- [プラグイン: ORCA Result Analyzer](./Plugin-ORCA-Result-Analyzer-JP) — ORCA 計算結果の総合解析スイート
- [プラグイン: ORCA Input Generator Pro](./Plugin-ORCA-Input-Generator-Pro-JP) — ORCA 振動数計算の入力作成

-----

*このページは **ORCA Freq Analyzer v2026.11.05** を対象に、2026-11-05 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
