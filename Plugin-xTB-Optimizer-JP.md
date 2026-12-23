# プラグイン: xTB Optimizer

**xTB Optimizer** は、Stefan Grimme らによって開発された拡張タイトバインディング（xTB: extended Tight-Binding）法（GFN2-xTB, GFN1-xTB）を用い、Python の `tblite` ライブラリおよび ASE を通じて量子化学的な構造最適化をバックグラウンドスレッドで高速に実行するプラグインです。

> [!WARNING]
> **v2026.10.19 以前をお使いの方は v2026.12.24 へ更新してください。** 収束せずにステップ数の上限に達した場合も「Optimization complete」と表示していました。上限まで進んだ構造は、もう一度最適化してください。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) 内に同梱 (`plugins/XTB_Optimizer`) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9, <3.15` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `3D Edit ▸ xTB Optimizer…` |
| 追加依存関係 | `tblite`, `ase`（Windows では `conda install -c conda-forge tblite-python ase` による導入を推奨） |

全カタログは [Official Plugins (JP)](./Official-Plugins-JP) を参照してください。

-----

## 1. 半経験的タイトバインディング法

古典力場（MMFF94 や UFF）を大幅に超える量子論的精度での高速最適化を実現します：
- **GFN2-xTB**: 異方性多重極子静電相互作用と D4 分散力補正を取り入れた最新の標準手法。広範な有機化合物、配位錯体、超分子クラスターに対して優れた構造再現性を示します。
- **GFN1-xTB**: 第1世代 GFN パラメータ。比較検証や特定の系で利用可能。
- **電荷とスピン多重度**: RDKit 分子グラフから形式電荷およびスピン状態を自動判定（手動指定も可能）。
- **電子温度**: フェルミ・スメアリング温度（既定値: 300 K）の調整に対応。

-----

## 2. バックグラウンド実行と安全な停止

- **非同期スレッド最適化**: 構造緩和計算は専用のバックグラウンドスレッドで実行されるため、原子数の多い巨大分子の最適化中も MoleditPy の UI がフリーズしません。
- **収束状況のリアルタイム表示**: 各最適化ステップにおける全エネルギーと最大原子間力の推移がダイアログ内にリアルタイム表示されます。
- **中断（Stop）機能**: 最適化に時間がかかりすぎる場合、いつでも安全に計算を中断でき、中断時点での最安定中間構造をそのまま 3D ビューアに反映できます。

-----

## 3. Windows 環境でのインストール手順

PyPI 上には現在 Windows 向けの `tblite-python` prebuilt wheel が提供されていませんが、Conda-Forge チャンネルから問題なく導入できます：
```bash
conda install -c conda-forge tblite-python ase
```
Linux および macOS 環境では、通常の pip インストールが可能です：
```bash
pip install tblite ase
```

-----

## 利用上の注意

停止するには **Cancel** を押します。バックエンドの計算が終わるまでキャンセルを待つ場合があり、その間はダイアログに状態を表示します。化学チェックなしで読み込んだ、金属やダミー原子を含む XYZ も最適化できます（2026.12.24）。

-----

## 4. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: PMEFF](./Plugin-PMEFF-JP) — 全元素（Z=1–118）対応の汎用力場
- [プラグイン: Conformational Search](./Plugin-Conformational-Search-JP) — ETKDG 法による配座異性体探索
- [プラグイン: Step Optimizer](./Plugin-Step-Optimizer-JP) — 1ステップずつの可視化構造最適化

-----

*このページは **xTB Optimizer v2026.12.24** を対象に、2026-12-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
