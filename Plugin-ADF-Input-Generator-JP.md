# Plugin: ADF Input Generator（日本語）

**ADF Input Generator** は、MoleditPy で開いている分子から [ADF](https://www.scm.com/product/adf/) エンジン用の AMS 入力ファイルを書き出し、入力全体をプレビューします。AMS2020 から必要な AMS ドライバー形式を使い、`Task` 行、原子と全電荷の `System` ブロック、基底関数と XC 汎関数の `Engine ADF` ブロックを書きます。

> [!WARNING]
> **v0.1.2 以前をお使いの方は v0.1.3 へ更新してください。** 以前のバージョンでは、XYZ Editor のゴースト原子が実際の原子として書き出されていました。その入力による counterpoise 計算はやり直してください。凍結内殻を使った HF と混成汎関数の結果は、全電子基底のつもりではなかったか確認してください。
>
> **v0.1.1 以前をお使いの方は v0.1.2 へ更新してください。** 以前のバージョンでは、電荷と多重度を手で設定しない限り、イオンやラジカルも中性の閉殻分子として書き出されていました。また、ADF のマニュアルが凍結内殻を認めていない TPSS、TPSSh、SSB-D の構造最適化で、凍結内殻が残っていました。該当する入力は作り直してください。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy_adf_input_generator`](https://github.com/HiroYokoyama/moleditpy_adf_input_generator) |
| 作者 | HiroYokoyama |
| 対応 OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `File ▸ Export ▸ ADF Input (AMS)...` + Plugins menu |
| 追加の依存関係 | なし（AMS/ADF（SCM のライセンス製品） は入力の実行にだけ必要） |

インストール方法については [Official Plugins](./Official-Plugins-JP) を参照してください。

-----

## 1. 書き出す内容

- **ジョブ**：一点計算、構造最適化、振動数。振動数はマニュアルどおり `Task SinglePoint` ＋ `Properties NormalModes Yes` で書きます（AMS に `Task Frequencies` はありません）。
- **基底関数**：マニュアルにある Slater 型の一覧（SZ〜QZ4P と AUG/、ET/、Corr/、POLTDDFT/ 系）と凍結内殻の設定。Hartree-Fock か混成汎関数を選ぶと、frozen core は None になります（0.1.4）。frozen core の有無が違うエネルギーは比較しないでください。
- **XC 汎関数**：Hartree-Fock、LDA、マニュアルにある GGA、混成汎関数、TPSS/TPSSh、LibXC の一部（M06 系、CAM-B3LYP、HSE06、ωB97X など）。LibXC を選ぶと、マニュアルの要求どおり全電子基底に切り替えます。TPSS、TPSSh と SSB-D の構造最適化も全電子になります（0.1.2）。
- **分散補正**：D3、D3-BJ、D4、dDsC、UFF、MBD、旧 DFT-D。
- **電荷と多重度**は分子から取り、開殻には `Unrestricted` と `SpinPolarization` を付けます。あり得ない組み合わせは断り、XYZ Editor のゴースト原子は `Gh.C` の形で書きます（0.1.3）。
- **詳細設定**：数値精度、相対論（既定は ZORA スカラー）、SCF と最適化の収束、TDDFT の励起。X2C と RA-X2C は全電子基底の一点計算だけに使えます（0.1.3）。
- 原子の一覧はダイアログで編集できるので、分子を読み込まずに入力を書いたり直したりもできます。

プログラムの公式マニュアルで確認したキーワードだけを書き出します。確認したキーワードとその出典、意図的に除外したものはリポジトリの `design.md` にあります。

-----

## 2. 典型的なワークフロー

1. 分子を読み込むか描き、`File ▸ Export ▸ ADF Input (AMS)...` を開きます。
2. ジョブ・基底関数・XC 汎関数を選び、必要なら電荷と多重度を直します。
3. プレビューを確認して保存します（現在のファイル名に `.in`、または `adf_job.in`）。AMS で `$AMSBIN/ams < adf_job.in` のように実行します。

-----

## 3. See also

- [Official Plugins](./Official-Plugins-JP) — プラグインの一覧
- [Job Manager](./Plugin-Job-Manager-JP) — 保存した入力をクラスタや Job Server に投入

-----

*このページは **ADF Input Generator v0.1.4** を対象に、2026-12-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
