# 互換性・ライセンス・セキュリティ

保守中のプラグインは MoleditPy `>=5.0.0, <6.0.0` と PySide6 を使用します。PyQt6 のプラグインを同じプロセスへ読み込まないでください。Python の対応範囲は各ページとレジストリで確認してください。

旧 MoleditPy 4 用コレクションは [`2026.10.19-MoleditPy_4`](https://github.com/HiroYokoyama/moleditpy-plugins/tree/2026.10.19-MoleditPy_4)、3 用は [`2026.06.19-MoleditPy_3`](https://github.com/HiroYokoyama/moleditpy-plugins/tree/2026.06.19-MoleditPy_3)、2 用は [`2026.03.31-MoleditPy_2`](https://github.com/HiroYokoyama/moleditpy-plugins/tree/2026.03.31-MoleditPy_2) を参照してください。過去のタグは再現用で、セキュリティ修正の対象ではありません。外部プラグインにはそれぞれ独自のリリースがあります。

独立したプラグインは作者がライセンスを選べます。保守中の第一者コードは原則 LGPL-3.0-or-later です。NMR Predictor (nmrshiftdb2)、NMR 2D Predictor (nmrshiftdb2)、PySCF Calculator は GPL-3.0-only、OpenBabel Conversion Tool と Open Babel Optimizer は GPL-2.0-or-later、Cell Editor は GPL-3.0-or-later です。Molibrary のプラグインは LGPL、別サーバーは GPLv3 です。第三者ライブラリ・モデル・データにはそれぞれの条件が適用されます。[適用範囲](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/LICENSING.md)と各配布物の通知を確認してください。

プラグインはユーザーと同じ権限で動作し、サンドボックス化されていません。Plugin Installer の SHA-256 検証は、取得したファイルがレジストリに記録されたレビュー済みバージョンから変更されていないことを確認します。不一致の場合はインストールをブロックし、実際にインストールするファイルとレビュー対象の同一性を確保します。[Security Policy](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/SECURITY.md)に従って非公開で報告してください。

Plugin Installer と Plugin Explorer にはレジストリのライセンス情報を表示します。**Not specified** は情報が未指定であることを意味します。依存ライブラリやデータの条件は、配布元の通知を確認してください。作者は `PLUGIN_LICENSE` を宣言できます。詳細は[プラグイン投稿ガイド](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/CONTRIBUTING.md)を参照してください。
