# Plugin: Charge Editor (日本語)

**Charge Editor** は、原子ごとの形式電荷およびラジカル電子数をテーブルと3Dビューポートの連動操作で設定し、分子全体の総電荷とスピン多重度（$2S+1$）を自動算出するプラグインです。DFT計算などの量子化学計算用インプット作成に不可欠な電子状態設定を支援します。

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

- **原子ごとの電荷とラジカル**:
  - テーブルのスピンボックスで、各原子の形式電荷（$-4$ から $+4$）とラジカル電子数（$0$ から $4$）を設定します。変更はすぐに分子へ反映され、元に戻せます。
  - 今の結合と水素では持てない電荷は受け付けません。たとえば NH4+ を NH3 にするには、先に水素を1個削除します。
  - 不対電子には空いた原子価が必要です。空きがない場合は警告が出ます。
- **テーブル下の集計行**:
  - **Total charge** は形式電荷の総和です。
  - **Multiplicity** は不対電子数に1を加えた値です。
- **3Dビューポートでの選択**:
  - 3D画面の原子をクリックすると、その行が選択されます。`Ctrl` を押しながらクリックすると、選択に追加または解除できます。
  - 選択した原子は黄色の半透明ハイライトで示されます。
- **ボタン**: **Clear All Charges**、**Clear All Radicals**、**Unselect**。

-----

## 2. 基本的な操作手順

1. `3D Edit ▸ Charge Editor...` を開きます。
2. 3D画面で対象の原子（イオン化した窒素や酸素、金属中心など）をクリックします。
3. ハイライトされた行で **Formal Charge** や **Radical e⁻** を変更します。
4. テーブル下の **Total charge** と **Multiplicity** を確認します。

-----

## 3. 関連項目

- [Official Plugins (日本語)](./Official-Plugins-JP) — 公式プラグインカタログ
- [Plugin: ORCA Input Generator Pro (日本語)](./Plugin-ORCA-Input-Generator-Pro-JP) — 電荷・多重度を反映したORCAインプット作成
- [Plugin: Gaussian Input Generator Pro (日本語)](./Plugin-Gaussian-Input-Generator-Pro-JP) — 電荷・多重度を反映したGaussianインプット作成
- [Plugin: PySCF Calculator (日本語)](./Plugin-PySCF-Calculator-JP) — アプリ内直接量子化学計算

-----

*このページは **Charge Editor v2026.12.24** を対象に、2026-12-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
