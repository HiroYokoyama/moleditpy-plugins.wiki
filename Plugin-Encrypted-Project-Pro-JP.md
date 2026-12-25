# Plugin: Encrypted Project Pro（日本語）

**Encrypted Project Pro** は、分子のプロジェクトを認証付き暗号で `.pmeecp` ファイルに保存します。開くには、パスワード、鍵ファイル、PEM の公開鍵・秘密鍵、YubiKey PIV のいずれかを使います。暗号化と復号はすべてローカルで行います。基本の [Encrypted Project](./Plugin-Encrypted-Project-JP) プラグインの `.pmeenc` とは別の形式です。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy_encrypted_project_pro`](https://github.com/HiroYokoyama/moleditpy_encrypted_project_pro) |
| 作者 | HiroYokoyama |
| 対応 OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.10` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `File ▸ Export ▸ Encrypted Project Pro (.pmeecp)...` + `.pmeecp` のオープナー + `File ▸ Generate encryption key file...` |
| 追加の依存関係 | `cryptography>=46,<52`。任意で `yubikey-manager>=5.9,<6` |

全プラグインの一覧は [Official Plugins](./Official-Plugins-JP) を参照してください。

-----

## 1. 保存と読み込み

1. `File ▸ Export ▸ Encrypted Project Pro (.pmeecp)...` を選ぶ。
2. **Password** を追加してパスワードを入力・確認し、保存する。同じダイアログで鍵による方法も追加できます。
3. `File ▸ Import`、ドラッグ＆ドロップ、またはコマンドライン（`moleditpy project.pmeecp`）でファイルを開き、求められた認証情報を入力する。読めないプロジェクトは、開いているものを閉じる前に断り、YubiKey の PIN の誤りなど原因を表示します。

ファイルごとにポリシーは 1 つです。**Any one method can unlock (recovery alternatives)**（登録したどれか 1 つで開ける）か、**All listed methods are required**（1 つでも失うと復元できない）です。手段は 8 つまで登録でき、YubiKey は 1 つまでです。それぞれ独立した認証情報を使ってください。バックドア、パスワードのリセット、自動復旧はないので、鍵とファイルのバックアップを取ってください。

| 手段 | 認証情報 |
| :--- | :--- |
| パスワード | 確認入力したパスフレーズ。scrypt でラップ用の鍵を導出 |
| 鍵ファイル | ちょうど 32 バイトの乱数。`File ▸ Generate encryption key file...` で作成。既存の鍵は上書きしません |
| 公開鍵・秘密鍵 | 保存には PEM の公開鍵または証明書、開くには対応する PEM の秘密鍵（パスフレーズ付き PKCS#8 も可）。RSA 2048/3072/4096、X25519、ECDH P-256 |
| YubiKey PIV | PIV スロット 9d にある、デバイス内で生成した RSA または P-256 の鍵と証明書。PIN ポリシー Once/Always、タッチポリシー Always |

公開鍵による暗号化に秘密鍵は不要で、送り主の認証にもなりません。公開鍵で暗号化したファイルは、信頼できる相手からのものだけを開いてください。

-----

## 2. YubiKey

同じ Python に任意の SDK を入れます：`python -m pip install "yubikey-manager>=5.9,<6" "cryptography>=46,<49"`（SDK は現在 cryptography 49 未満が必要）。Linux では PC/SC サービスも必要です。先に Yubico のツールで PIV の鍵と証明書を用意してください。保存時は YubiKey を 1 本だけ接続し、開くときはシリアルと鍵の指紋がファイルと一致する必要があります。PIV PIN を入力してから鍵にタッチします。プラグインは鍵の作成、PIN の変更、デバイスのリセット、失敗した PIN の再試行を行いません。実機ではまだ検証していないため、トークンを唯一の復旧手段にしないでください。

-----

## 3. セキュリティとファイルの扱い

`.pmeecp` から開いたプロジェクトを MoleditPy の Save や Save As で暗号化なしの `.pmeprj` に保存しようとすると、先に確認します。

AES-256-GCM で暗号化したプロジェクトとヘッダーを認証し、書き出しのたびに新しい乱数のデータ鍵とナンスを使います。Any モードでは各手段がデータ鍵を独立にラップし、All モードでは独立した XOR 分割をラップします。パスワードは scrypt（N=131072, r=8, p=1）と 16 バイトの乱数ソルト、公開鍵は RSA-OAEP-SHA256、またはエフェメラルな X25519/P-256 鍵共有と HKDF-SHA256 を使います。ヘッダーにはポリシー、手段の種類、ソルト、ナンス、鍵の指紋、YubiKey の識別情報を平文で記録し、プロジェクトのデータとプラグインの状態は暗号化します。パスワード、PIN、秘密鍵、鍵ファイルは保存しません。ファイルはプロジェクト JSON 64 MiB、ヘッダー 64 KiB までです。

-----

## 4. 関連項目

- [Official Plugins](./Official-Plugins-JP) — プラグインの一覧
- [Encrypted Project](./Plugin-Encrypted-Project-JP) — パスワードだけの基本形式 `.pmeenc`

-----

*このページは **Encrypted Project Pro v1.1.0** を対象に、2026-12-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
