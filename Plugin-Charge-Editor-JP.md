# Plugin: Charge Editor (日本語)

**Charge Editor** は、原子ごとの形式電荷およびラジカル電子数をテーブルと3Dビューポートの連動操作で設定し、分子全体の総電荷とスピン多重度（$2S+1$）を自動算出するプラグインです。DFT計算などの量子化学計算用インプット作成に不可欠な電子状態設定を支援します。

> [!WARNING]
> **v2026.10.19 以前をお使いの方は v2026.12.24 へ更新してください。** 編集した電荷が XYZ の書き出しに反映されず、タイトルの `chrg` が古い値のままでした。該当するファイルは書き出し直してください。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) に同梱 (`plugins/Charge_Editor`) |
| 作者 | HiroYokoyama |
| 対応 OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー配置 | `3D Edit ▸ Charge Editor...` |
| 追加依存パッケージ | なし (MoleditPy環境の RDKit, NumPy, PyVista, PySide6 を利用) |

プラグイン全体のカタログは [Official Plugins (日本語)](./Official-Plugins-JP) を参照してください。

-----

## 1. 主な機能

- **原子単位の形式電荷・ラジカル指定**:
  - 各原子の形式電荷を $-4$ から $+4$ まで設定。
  - 各原子のラジカル電子数を $0$ から $4$ まで設定（開殻系、モノラジカル、ビラジカル等に対応）。
- **全電荷とスピン多重度の自動計算**:
  - **総形式電荷（Net Formal Charge）**: 原子電荷の総和 $\sum q_i$ を自動表示。
  - **スピン多重度（Spin Multiplicity）**: ラジカル電子数から自動的にスピン多重度 $2S+1$（一重項、二重項、三重項、四重項など）を算出し、GaussianやORCAのインプットに必要な値を提示。
- **3Dビューポートでの選択連動**:
  - 3Dビューポート上の原子をクリックすると、テーブルの該当行が自動選択されます。
  - `Ctrl` キーを押しながらクリックすることで複数原子の追加・解除選択が可能。
  - 選択原子には黄色の半透明ハイライト球が重畳表示されます。
- **一括変更対応**: 複数選択した原子に対して一括で電荷やラジカル数を適用できます。

-----

## 2. 基本的な操作手順

1. `3D Edit ▸ Charge Editor...` を開きます。
2. 3D画面またはテーブルで対象の原子（イオン化している窒素、酸素、金属中心など）を選択します。
3. スピンボックスで **Formal Charge** や **Radical Electrons** を設定します。
4. ウィンドウ上部に表示される **Total Charge** および **Spin Multiplicity** を確認します。
5. **Apply to Molecule** をクリックして分子モデルに電子状態を適用します。今の結合では持てない電荷は受け付けません。NH4+ を NH3 にするには、先に水素を 1 個除きます（2026.12.24）。

-----

## 3. 関連項目

- [Official Plugins (日本語)](./Official-Plugins-JP) — 公式プラグインカタログ
- [Plugin: ORCA Input Generator Pro (日本語)](./Plugin-ORCA-Input-Generator-Pro-JP) — 電荷・多重度を反映したORCAインプット作成
- [Plugin: Gaussian Input Generator Pro (日本語)](./Plugin-Gaussian-Input-Generator-Pro-JP) — 電荷・多重度を反映したGaussianインプット作成
- [Plugin: PySCF Calculator (日本語)](./Plugin-PySCF-Calculator-JP) — アプリ内直接量子化学計算

-----

*このページは **Charge Editor v2026.12.24** を対象に、2026-12-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
