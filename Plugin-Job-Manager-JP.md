# Plugin: Job Manager（日本語）

**Job Manager** は、リモートの HPC クラスタに SSH 経由で計算を投入します — あるいは SSH を一切使わずこのマシン上で直接実行します。キューの状態を追跡し、結果を MoleditPy に回収します。入力ジェネレータがファイルを書き出す工程と、結果アナライザーがそれを開く工程の間を埋めるプラグインです：アップロード、投入、監視、回収、オープン。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy_job_manager`](https://github.com/HiroYokoyama/moleditpy_job_manager) |
| 作者 | HiroYokoyama |
| 対応 OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `Extensions ▸ Job Manager ▸ Job Monitor` / `▸ Host Monitor` / `▸ Submit Job...` / `▸ Settings...` / `▸ Local API...` |
| 追加の依存関係 | なし — システムの `ssh`/`scp` を使用。パスワード認証が必要なホストのみ `pip install paramiko` |

インストール方法については [Official Plugins](./Official-Plugins-JP) を参照してください。

-----

## 1. 概要

SLURM、PBS/Torque、SGE/UGE、ネイティブ Windows（PowerShell）、そしてスケジューラのないマシン（このマシン自身を含む）に、同じ投入画面とジョブ一覧で対応します。ラッパースクリプトがコマンドを実行し、終了コードとシグナルを記録します。そのため、どのバックエンドでも `FAILED`、`LOST`、ウォールタイム超過を同じ方法で区別できます。

-----

## 2. ホスト

`Hosts...` で、ホスト名、ユーザー、スケジューラ、リモートの作業ディレクトリを設定します。**Test Connection** で接続を確認できます。上下の矢印で、すべてのホスト選択欄の並び順を決めます。動かしていないホストはアルファベット順で後に続きます。無効にしたホストは投入先に選べません。

バックエンド:

| | OpenSSH（既定） | paramiko（任意） | このマシン | WSL |
| :--- | :--- | :--- | :--- | :--- |
| インストール | 不要 | `pip install paramiko` | 不要（bash、または Windows のスケジューラ） | 不要（bash のある WSL ディストリビューション） |
| 認証 | 鍵 / ssh-agent | 鍵、エージェント、パスワード | 不要 | 不要 |
| `~/.ssh/config` | 自動的に継承 | `HostName`/`User`/`Port`/`IdentityFile` | 該当なし | 該当なし |
| ジョブの連鎖 | キューの依存フラグ | キューの依存フラグ | ラッパーが待機 | ラッパーが待機 |

ネイティブ Windows では、すべて PowerShell で動きます。スケジューラのないホスト向けのヘルパーキューも含みます。WSL では、ジョブディレクトリと出力は Linux 側に置き、入力ファイルをコピーして渡します。ネイティブ Windows では何もインストールする必要がなく、ジョブやキューが何時間動いていても投入はすぐに戻ります。WSL ではクラスタと同じ bash スクリプトを実行し、入力パスは `wslpath` で変換します。

### SSH の安全性

- OpenSSH はバッチモードで実行するので、見えないパスワード入力で止まることはありません。
- パスワードしか使えないホストは paramiko を使い、**Ask for a password when connecting** にチェックを入れます。パスワードはディスクに書かず、再起動後はもう一度尋ねます。
- 未知のホスト鍵は拒否します。登録済みと異なる鍵のホストは、どちらのバックエンドでも警告を出して拒否します。新しい鍵を受け入れると `known_hosts` に 1 行を追記します。paramiko は `@cert-authority` 行を読み、`@revoked` の鍵を拒否します。
- OpenSSH では、パスワードがプロセステーブルに現れることはありません。

### Job Server ホスト

**Backend** で **Job Server (HTTPS)** を選ぶと、別の PC の [MoleditPy Job Server](https://github.com/HiroYokoyama/moleditpy_job_server) に SSH を使わずに接続します。

1. **Server URL** に、サーバー PC の **Server > Copy connection addresses** で得たアドレス（`https://192.168.1.20:8767` など）を入れます。
2. サーバーのローカル HTTPS を使う場合は **Trust local server CA...** を選びます。表示される SHA-256 指紋をサーバー PC のものと見比べ、一致するときだけ **Yes** を選びます。Tailscale Serve のような正規の証明書を使うアドレスでは不要です。
3. **Sign in to Job Server...** を選びます。サインイン後の **Sign out...** は、この端末を失効させて認証情報を削除します。サインインや CA の信頼の待ち時間には読み込み画面が出ます。**Cancel** は待つのをやめるだけで、サーバーが受け付けた端末や CA は保存されます。

Tailscale を使わない場合は、サーバー PC のファイアウォールでポートを許可してください。[設定手順](https://github.com/HiroYokoyama/moleditpy_job_server/blob/main/docs/LAN_SETUP_JP.md) も参照してください。LAN から直接接続するには Job Server 0.6.0 以上が必要です。

- サーバー側で選択済みなら、**Server URL** に `.local` 名（`https://your-pc.local:8767` など）も使えます（Job Server 0.6.2 と Job Manager 3.9.2 以上）。名前を初めて選ぶとサーバーのローカル CA が置き換わるので、各 PC でもう一度信頼してください。`.local` 名は Windows や一部のネットワークで不安定なので、固定アドレス（DHCP 予約）の方が確実です。
- **Advanced > Login commands** は、各ジョブの最初にサーバー PC のシェル（Windows は PowerShell、Linux は Bash）で実行します。`conda activate` などの準備に使います。サーバー側の **Commands before each job** はその前に実行されます。
- 待つだけのスクリプト向けに、0 コア・0 メモリで予約できます。空きスロットを待つジョブは **QUEUED** と順番（`QUEUED (3 ahead)` など）を表示します。その他の待機中ジョブは `PENDING (3 ahead)` や `PENDING (next in line)` となることがあり、**Details** に **Queue position** 行が出ます（古いサーバーは順番を返しません）。依存関係で待つジョブは、理由付きの保留として表示します。
- **Hold**、**Release**、**Force Run Now**、**Set Priority...** が使えます。Hold には Job Server 0.13 以上が必要です。Force run と優先度の変更には管理者アカウントが必要です。保留中のジョブは **HELD** と表示します。
- **Change After Job...**（右クリックメニューと **Job** メニュー）で、待機中ジョブの先行ジョブ（`chain_any` を含む）を変更・解除できます。Job Server 1.13.0 以上が必要です。
- **Reload List** は、サーバーの Web ページや同じユーザーの別の PC から投入した、待機中・実行中のジョブも取り込みます。終了済みのジョブは取り込みません。
- ダウンロードした結果は、サーバーの SHA-256 で検証します。
- サーバーに接続できないときは理由を表示し、少なくとも 2 分ごとに再試行します（SSH ホストは最大 15 分）。**Refresh Now**（F5）ですぐ再試行できます。

### 共有ログインノード

ログインノードは多くの人で共有するので、アクセスは控えめにします。`Hosts... ▸ Monitoring` で次を設定できます。

- **Sample load and memory in the Host Monitor** のチェックを外すと、そのホストには一切問い合わせません（カードにはジョブが表示されます）。
- **Monitor every** でサンプリング間隔を長くします。
- **Poll jobs every** をゆったりした値（600 秒など）にします。そのホストだけ、全体のポーリング間隔を上書きします。

### ホスト設定の共有

**Hosts... ▸ Export...** と **Import...** で、ホスト設定（任意でプリセットも）を `.pmejhst` 形式の JSON ファイルとして共有できます。`key_path`、`equal_path`、`server_id`、`server_key_path`、`server_ca_file` は書き出しから除き、インポート時も無視します。項目に `{{ASK}}`、`{{ASK:ラベル}}`、`{{ASK:ラベル|既定値}}` を書くと、インポート時に1 つのダイアログでラベルごとに一度だけ尋ねます。空欄は空欄のままです。

共有ファイルで、インポート先の PC にコマンドを実行させることはできません。危険な ssh オプションと踏み台ホストは拒否します。ログインコマンドやローカル／WSL バックエンドを持つホストは、確認用に一覧表示し、オフの状態でインポートします。

-----

## 3. ジョブの投入

**New Job...** でホストと入力ファイルを選び、walltime、nodes、memory、modules を設定します。**Template...** には、ORCA、Gaussian、CP2K、GAMESS、MOPAC、NWChem、Psi4、PySCF、Quantum ESPRESSO、VASP、xTB の定番コマンドがあります。たとえば ORCA は MPI ワーカーの起動に絶対パスが必要で、`g16` は自分で `.log` を書き、VASP は入力ファイル名を取りません。**Script preview** で実際のラッパーを確認できます。有効なホストだけが一覧に出ます。前回のホストや Resubmit 元が無効の場合は、有効なホストが選ばれます。

walltime の既定は空欄（制限なし）です。**Do not start before** で開始を遅らせられます。Job Server ホストで、CPU かメモリの要求がサーバー全体の予算を超える場合は、ウィンドウに残るので調整してください。ラッパー、ログ、完了ファイルと重なる入力名は、アップロード前に拒否します。

**Note** 欄の自由記述はジョブと一緒に保存し、**Note** 列に表示します。**Job ▸ Edit Note...** で変更でき、**Details** で履歴を確認できます。

### プリセットと既定値

プリセット一覧の横の **Save** で入力内容を名前を付けて保存し、**Delete** で削除します。**★ Default** で、選んだプリセットがそのホストの既定になります。

**Settings ▸ Submit ▸ New submission starts from** で、新しい投入画面の初期内容を選びます。ホストの既定プリセット（星を付けたもの。なければ空のフォーム）、空のフォーム、そのホストで最後に使ったプリセットのいずれかです。Resubmit は常にそのジョブ自身の設定から始まります。同じ場所で、投入画面のチェック（結果の自動ダウンロード、すべての出力ファイルのダウンロード、入力からコア数とメモリを読む、結果を MoleditPy で開く）の初期状態も設定します。**Download results automatically** の初期状態はオフです。

### 入力からの資源指定

ORCA、Gaussian、Psi4、NWChem、Q-Chem の入力からは、メモリとコア数を読み取ります。手で入力した値は上書きしません。ORCA の `%maxcore` はコアあたりの値なので掛け合わせます。Psi4 の `KiB`、`MiB`、`GiB`、`TiB` も解釈します。GAMESS の入力は読みません。`MWORDS` は計算プロセスごとの値で、プロセス数は `rungms` のコマンドラインにあるためです。プリセットの値を使います。ドロップした入力の値は、プリセットのコア数とメモリを置き換えます。

入力のコア数は **Tasks** で分け合い、切り上げます。SLURM の ORCA では、1 CPU ずつの **Tasks**（`--ntasks=8`）になります。手で入力した **Tasks** は変えません。

### コマンドとプレースホルダ

| プレースホルダ | 意味 |
| :--- | :--- |
| `{input}` | 先頭の入力ファイル |
| `{stem}` | その拡張子なしの名前 |
| `{1}`、`{2}`、… | 一覧の順の入力ファイル |
| `{all}` | すべてのファイル（空白区切り） |

対象は波括弧だけなので、`${1}` はシェルのパラメータのままです。一覧より大きい番号は拒否します。`[input]` や `{basename}` という表記も拒否し、代わりの波括弧の表記をエラーに示します。バッチでは各ジョブに `{1}` だけがあります。Template の **Placeholder help...** で一覧を確認できます。ドロップした `.sh` ファイルの既定コマンドは `bash {input}` です。

保存したコマンドと拡張子ごとの既定は、ホスト専用にも全ホスト共通にもできます。そのホストでは専用のものが優先されます。ホストを切り替えると、自動で入ったコマンドは置き換わりますが、入力・選択したコマンドは変わりません。**Command Templates...**（Settings ▸ Submit または Hosts）で管理し、**Copy to host...** でコピーできます。ホストを削除すると、そのテンプレートも削除されます。

### Submit options

課金グループや PBS Pro の `select` など、投入コマンド自体の引数は **Submit options** に書きます（`qsub <options> moleditpy_run.sh`）。

- ホスト（`Hosts... ▸ Advanced`）: そのホストの全ジョブに必要なもの（例: `-W group_list=mygroup`）
- プリセット（**New Job... ▸ Resources**）: ある種類のジョブ用（例: `-l select=1:ncpus={cpus}:mem={memory}`）

ホストの指定が先に入ります。コマンドと同じプレースホルダが使えます。実際の投入行は **Script preview** で確認できます。各語はクォートされるので、`;` で別のコマンドを実行することはできません。キューのないホストでは無視されます。

ディレクティブを自分で書く場合は、メモリの単位に注意してください。PBS と SGE は数字だけをバイトと解釈し、SLURM と SGE は `8GB` を受け付けません。

### GPU

**GPUs** 欄で NVIDIA GPU を要求します。SLURM には `#SBATCH --gres=gpu:N`、PBS には nodes 行の `ngpus=N` が書かれます。[ヘルパーキュー](#4-ヘルパーキュー)と Job Server 1.10.0 以降は GPU を予約します（古いサーバーはアップロード前に拒否します）。ホストやサーバーの GPU 予算を超える要求は拒否します。CPU ジョブは 0 のままにしてください。

### 複数ファイルとドラッグ＆ドロップ

入力は **File**、**Folder**、**Status** の列に表示します。**Add files...**、ドラッグ＆ドロップ、パスの貼り付けで追加できます。**Move up / Move down** で順番を決めます。先頭のファイルがジョブ名と `{input}` になります。アップロード名が重複するファイルは、改名するか別々に投入してください。

- Job Monitor に複数ファイルをドロップすると、ファイルごとに投入ウィンドウが開きます（10 個を超えると確認します）。**Shift** を押すと、全ファイルを 1 つのジョブにします。
- 開いている投入ウィンドウにドロップしたファイルは、そのジョブに追加されます。
- **Submit each file as its own job** で、同じコマンドを多数のファイルに実行できます。入力ごとに資源指定を読み、ホストの予算を確認してから投入します。
- ドロップは常にコピーで、元のファイルは残ります。
- ファイルマネージャーからのドラッグ中に **Shift** を押しても、元のファイルは移動しません。

### すでにホストにある作業

**Work already on the host** にチェックを入れると、アップロードせずにディレクトリとコマンドを指定します。`~/runs/mol42` とコマンドだけで 1 つのジョブになります。入力ファイル名は任意で、**Check** で存在を確認できます。ディレクトリは作成しません。ラッパーが書くファイルにはジョブ ID が付くので、複数のジョブで共有できます。

### 別ジョブのファイルを再利用する

[ORCA Input Generator Pro](./Plugin-ORCA-Input-Generator-Pro-JP) と [Gaussian Input Generator Pro](./Plugin-Gaussian-Input-Generator-Pro-JP) の **Use Job Manager relay tag** は、ORCA の `* xyzfile` や Gaussian の `%oldchk` のファイル名の代わりに `[prevfile:.ext]` を書き込みます。投入時に元のジョブ（同じホストのみ）を選ぶと、ホスト上でファイルをコピーします。`[prevfile:.res/.xyz]` は 1 階層下のファイルを指します。2 つのタグに分けて書くと同じ意味にはなりません。

元のジョブは実行中でもかまいません。新しいジョブは元のジョブが成功してから開始し、開始の直前にコピーします。元のジョブを待てない場合は投入を拒否します。

### ジョブの連鎖

別のジョブの後に実行できます。スケジューラの依存機能（SLURM の `--dependency`、PBS の `#PBS -W depend`、SGE の `-hold_jid`）を使い、キューのないホストではラッパーが待ちます。各ジョブが待つ先行ジョブは 1 つです。分岐する依存関係は **Extra directives** に書きます。**Continue even if the earlier job fails** は `afterok` を `afterany` に変えます。SGE の `-hold_jid` は、先行ジョブの成否に関係なく解除されます。**Run after the job already queued on this host** は初期状態でオフです。

失敗したジョブの後ろで動けないジョブは `BLOCKED` と表示します。OpenPBS 23.06 はこうしたジョブを自動削除することがあり、その場合は `LOST` になります。先行ジョブのアップロード失敗やタイムアウトは通知し、依存関係を黙って外すことはありません。キャンセルしたときに後続の依存を解除するのはヘルパーキューだけです。

SLURM 21.08.5、OpenPBS 23.06.06、Grid Engine 8.1.9 で検証しています。お使いのクラスタでも動作を確認してください。

### すぐに開始する

キューシステムのないホストでは、**Force run: start now, ahead of the queue** で、ジョブ数の上限やコア・メモリの予算を超えて、届いた時点で開始します。短い確認用です。待機中のジョブは **Force Run Now** で同じように開始できます。強制実行のジョブは他と並んで動き、終わるまでヘルパーキューはそのコアを使用中として数えます。終わっていないジョブの後ろに連鎖したジョブは強制開始できません。**Wait for previous forced job** で、強制実行のジョブを 1 つずつ実行します。

-----

## 4. ヘルパーキュー

スケジューラのないホスト（このマシンを含む）では、ヘルパーキューがジョブ数ではなく**物理コア数とメモリ**に応じてジョブを開始します。インストールは不要で、MoleditPy を閉じても動き続け、空になれば終了します。番号付きのシェルスクリプトとして `ssh` 越しに読めます。何も動かし続けてはいけないホスト向けに、連鎖レーンモードもあります。

- **Priority**: −1000～1000（既定 0）。大きいほど先に実行し、同じ値は投入順です。**Set Priority...** か **Details** で変更します。
- **Hold** と **Release** で、待機中のジョブを保留・再開します。保留中と依存待ちのジョブは、理由付きの **HELD** と表示します。
- 収まらないジョブがあると、後ろのジョブも待ちます。
- **GPU**: `Hosts...` の **GPUs available** で設定するか、自動検出に任せます。GPU ジョブは空くまで待ち、`CUDA_VISIBLE_DEVICES` で固定します。GPU を要求しないジョブは固定しません。強制実行のジョブは使用中の GPU を共有します。
- **CPU 0** のジョブはコアを予約せず、全コアが使用中でも開始します（待つだけのジョブや GPU 専用の処理向け）。
- キューの実行スクリプトは `moleditpy_runner_v<version>.sh` / `.ps1` です。古いものはホストに残ります。

-----

## 5. 追跡と結果

ジョブ一覧には、番号（**No.**、投入順）、キュー ID、状態、待っているジョブ、経過時間、投入日時と更新日時を表示し、新しい順に並びます。見出しのクリックで並べ替え、入力で全列を絞り込めます。フィルタ欄の隣のメニューでは、All jobs、Running and waiting、Running、Waiting、Finished、Failed or cancelled を選べます。絞り込みと並び順は、Job Manager を終了するまで保持します。

ウィンドウを閉じたり MoleditPy を再起動したりしても、追跡は自動で再開します。プロジェクトを閉じても同じです。

| 状態 | 意味 |
| :--- | :--- |
| `SUBMITTED` / `PENDING` | キュー投入済み |
| `RUNNING` / `COMPLETING` | ノードで実行中 |
| `DONE` | 終了（終了コード 0） |
| `FAILED` | 終了（0 以外。コードを一覧に表示） |
| `CANCELLED` | キャンセル済み |
| `LOST` | 終了コードなしでキューから消えた |
| `QUEUED` | 未完了ジョブの後ろに連鎖中。Job Server では空きスロット待ちも含む |
| `BLOCKED` | 失敗したジョブの後ろで、依存条件を満たせない |

`FAILED (rc=143)` は、スケジューラがジョブを終了させたことを示します（walltime 超過、プリエンプション、ノードドレイン）。`LOST` は、終了コードを書かずにキューから消えた状態です（強制終了、メモリ不足、ノード障害）。**Download** と **Log** は使えます。ネットワークファイルシステムの遅れで、終了したジョブが `LOST` になることもあります。**Re-check State** でもう一度問い合わせ、結果が見つかればダウンロードします。

### ジョブを開く

表の下に **Log**、**Job Files**、**Download**、**Tail File...**、**Details** があり、その他は **Job Actions** にまとまっています。ダブルクリックは状態に応じて Details、Log、Job Files のどれかを実行し、対応するボタンが緑色になります。

- **Job Files** は手元とホストのファイルを一覧し、開くときにダウンロードします。**Download** は複数をまとめて取得し、保存先も選べます。フォルダーが先で、名前は自然順（`step2` が `step10` より前）です。主な出力は拡張子の順（`.out`、`.log`、…、`.xyz`）で選び、ジョブディレクトリに近いものを優先します。**Tail File...** と **Download** も同じ順です。取得済みのファイルは手元のファイルとして残り、再取得せずに開けます。見出しのクリックで名前・サイズ・種類・場所の順に並べ替えられます。
- 終了したジョブでは、Details の **Download when the job ends** は灰色になります。名前、取得パターン、結果フォルダーは編集できます。
- 実行中のジョブからのダウンロードはその時点の写しで、終了時には完成した結果を改めて取得します。取得に失敗しても、古いファイルを新しい結果として扱うことはありません。ダウンロードで入力ファイルが上書きされることもありません。

### 結果

**Download results automatically** がオンなら、出力は既定で入力ファイルの隣に保存します。**Open the results in MoleditPy when they arrive** にチェックがあれば、そのファイル形式を扱うプラグイン（[ORCA Result Analyzer](./Plugin-ORCA-Result-Analyzer-JP) など）で一度だけ開きます。先にエディタを消去し、未保存の作業は **File > New** と同じように確認します。

**Job ▸ Resubmit** は、ジョブのホスト・入力・資源を入れた投入画面を開きます。**Details** はジョブの記録を表示し、**Files and folders** と **Full record and script** のタブがあります。

### テキストビューア

`.txt` の結果、**Log**、**Open in Text Viewer**（どのファイルでも可）は、内蔵ビューアで表示します。**Ctrl+F** で検索し、Enter か F3 で次、Shift を併用すると前に移ります。ファイルはロックしません。

**File > Edit Mode**（Ctrl+E）をオンにするまでは読み取り専用です。オフの間の **Ctrl+S** は Save As なので、結果を誤って上書きしません。Edit Mode では **Ctrl+S** で上書きします。未保存の変更を破棄するときや、他で変更されたファイルを上書きするときは確認します。文字コード、BOM、改行コードは、**File** メニューで変えない限り維持します。5 MB を超えるファイルは末尾だけを表示し、編集できません。**Reopen with Encoding** で別の文字コードとして読み直せます。ほかに **New**、**Open**、**Print**、**Replace**、**Go to Line**、行番号、ズームがあります。

### File Browser と SSH Terminal

**File Browser**（ツールバーまたは **Tools**）は、ホストの Remote root 全体を開きます。キューがジョブの隣に残したファイルや、一覧にないジョブのファイルを確認できます。Job Server ホストでは、サーバーが許可した範囲を表示します。

- フォルダーは開いたときに読み込み、1 フォルダーに最大 50,000 行を表示します。**Refresh** で読み直します。隠しファイルは表示せず、フィルターは開いたフォルダーだけが対象です。
- ファイルは開くたびに取得し直します。100 MiB を超える場合は確認します。
- 編集を保存しても、変わるのは手元のコピーだけです。ホストのファイルは変わりません。
- **Open in Text Viewer** はブラウザーを開いたままにします。**Open in MoleditPy**（テキストビューアにもあります）は、ファイル全体をエディタに渡してウィンドウを閉じます。

**SSH Terminal** は、システムの端末をホストのホームディレクトリで開きます。ジョブの右クリックの **SSH Terminal Here** は、そのジョブのディレクトリで開きます。

### 複数ウィンドウ

2 つの MoleditPy ウィンドウは 1 つのジョブ一覧を共有します。**View ▸ Reload List**（`Ctrl+R`）で読み直し、他方の変更を知らせます。

-----

## 6. Host Monitor

`Extensions ▸ Job Manager ▸ Host Monitor` は、ウィンドウを開いている間、各ホストの CPU 負荷とメモリの履歴を表示します。閉じるとサンプリングは止まります。カードには瞬間の CPU と 1・5・15 分のロードアベレージを表示します（Windows は瞬間の負荷のみ）。Job Server のカードには、サーバーの CPU とメモリ、ジョブ数、CPU 予算の予約割合、キューの一時停止状態を表示します。カードの非表示・再表示は Web ページにも反映されます。

NVIDIA GPU があるホストには、GPU メーター（全 GPU の平均。ツールチップに個別の値）と履歴グラフが加わり、キューの行に予約済み GPU 数を表示します。値は `nvidia-smi` で取得し、`PATH` になくても見つけます（WSL と Windows の NVSMI フォルダー）。**View ▸ Show GPUs** は表示だけを消し、サンプリングは変わりません。

### Web Monitor: スマートフォンから確認する

**Settings...** の **Web Monitor** で **Serve the Host Monitor to a browser** にチェックを入れると、同じカードとジョブ一覧を Web ページで見られます（スマートフォンなど）。Host Monitor を閉じていても、トレイからでも配信します。

- ページは読み取り専用で、キャンセル・投入・ダウンロード・削除はできません。
- `127.0.0.1` だけで待ち受けます。誰かが見ている間だけホストに問い合わせ、最後のリクエストから 6 分で止まります。
- 外部からは [Tailscale](https://tailscale.com) を使います。**Links and Tailscale...** が `tailscale serve --bg --https=8770 8770` を実行してリンクを表示します。同じ PC の Job Server が使う 443 ではなく専用ポートです。**Unpublish** はこのポートだけを取り消します。tailnet で HTTPS を有効にしておく必要があります。
- テーマ（Auto、Light、Dark）と更新間隔を選べます。

-----

## 7. 設定・トレイ・通知

**Settings...**（**Tools** メニュー、トレイメニュー、`Extensions ▸ Job Manager`）に、ポーリング間隔、結果の保存先、投入の既定値、通知、タスクバーとトレイ、Web Monitor、ローカル API があります。同じメニューの `About...` でバージョンとライセンスを確認できます。

ジョブを追跡中は**トレイアイコン**が、実行中は緑、待機中は黄、未確認の失敗があれば赤になります。メニューから、モニターを開く、新規ジョブ、更新、実行中ジョブへの移動、Settings、MoleditPy の終了ができます。Windows ではタスクバーボタンに進捗を表示し、ジョブが終わると点滅します。ジョブがある間は MoleditPy のステータスバーに件数を表示し、クリックするとモニターが開きます。ジョブがなければポーリングしません。

**Keep the Job Manager running after MoleditPy closes**（Settings ▸ Desktop、既定はオフ）を有効にすると、MoleditPy を閉じた後もトレイで、ポーリング、ダウンロード、Web Monitor の配信を続けます。MoleditPy を開き直すとジョブを引き継ぎます。既定では、そのセッションで Job Manager を開いた場合だけ有効です。

デスクトップ通知（既定でオン）は、ジョブの完了・失敗・消失を知らせます。

### チャット通知

**Chat webhook...** に Webhook URL を設定すると、同じ内容を Slack、Discord、Teams など JSON POST を受け付けるサービスに投稿します。使えるのは `http` と `https` だけで、URL を設定するまで何も送りません。URL を保存するだけではオンになりません。**Post to a chat room** にチェックを入れるまでオフで、URL を設定する前はチェックを入れられません。投稿にはジョブ名とホスト名が含まれます。URL を消すと通知はオフになります。

-----

## 8. 他のプログラムからの投入

### 入力ジェネレータから

このプラグインがあると、[ORCA Input Generator Pro](./Plugin-ORCA-Input-Generator-Pro-JP)、[Gaussian Input Generator Pro](./Plugin-Gaussian-Input-Generator-Pro-JP)、[GAMESS Input Generator Pro](./Plugin-GAMESS-Input-Generator-Pro-JP)、MOPAC・NWChem・Psi4・PySCF・CP2K・Quantum ESPRESSO・VASP・Molpro・CFOUR の Input Generator の Save の隣に **Submit to Cluster...** が表示されます。入力を保存して、投入画面を開きます。**equal path**（手元のミラー）を設定したホストがあれば、そのホストが選ばれます。自分で選んだホストはそのまま使います。他のプラグインは `job_manager.submit_file(paths, name="")` を呼べます。

### スクリプトから（ローカル API）

スクリプトや他のアプリは、`127.0.0.1` の HTTP API でジョブの投入・監視・ダウンロードができます。`Extensions ▸ Job Manager ▸ Local API...`（スタンドアロンでは **Settings... ▸ Local API...**）で有効にするまではオフです。URL とトークンが表示され、オフにするまで起動のたびに開始します。複数の MoleditPy ウィンドウは 1 つの API を共有します。

```bash
python -m job_manager.api_client submit h2o.inp \
    --host mycluster \
    --command "/opt/orca/orca {input} > {stem}.out" --cpus 8 --memory 16GB

python -m job_manager.api_client wait <job id> --download
```

複数ファイルは指定した順番が保たれます（`JobManagerClient.submit` では `files=[...]`）。`GET /ping` の `files_order` と `command_placeholders` で確認できます。

```bash
python -m job_manager.api_client submit opt.inp guess.gbw \
    --host mycluster --command "prog {1} --restart {2}"
```

インストール方法に合った形で実行してください。

| インストール方法 | 実行するコマンド |
|---|---|
| レジストリからのプラグイン（MoleditPy 5.3 以上） | `moleditpy -r job_manager submit ...` |
| `pip install moleditpy-job-manager` | `moleditpy-job submit ...` |
| `job_manager` フォルダーのコピー | `python -m job_manager.api_client submit ...` |

コマンドは起動中の Job Manager に依頼するので、ジョブはモニターに表示されます。終了コードは、成功が 0、API エラーが 1、待っていたジョブが DONE 以外で終わると 2 です。`moleditpy -r job_manager --help` でコマンド一覧、`COMMAND --help` で各コマンドの説明を表示します。`moleditpy-job submit --help` には複数ファイルの例があります。コマンドを指定した場合はウィンドウを開きません。

Python からは次のように使います。

```python
from job_manager.api_client import JobManagerClient

client = JobManagerClient()          # 起動中の MoleditPy を自分で見つけます
job = client.submit(host="mycluster", files=["h2o.inp"],
                    command="/opt/orca/orca {input} > {stem}.out")
final = client.wait(job["id"])
```

クライアントは標準ライブラリだけを使うので、プログラムの隣にコピーして使えます。API では次のこともできます。

- ホストのヘルパーキューの一時停止・再開・制限変更（`POST /hosts/{id}/queue`）。`relay_source_dir` と `relay_filenames` でホスト上のファイルをコピー
- 負荷とキューの確認（`GET /hosts/{id}/status`。Job Server ホストも可で、`queue.kind` は `job_server`）
- ホスト上のファイルの一覧・確認・ダウンロード（`/hosts/{id}/files`、`/file`、`/download`）
- 強制実行（投入時の `"force_run": true`、または `POST /jobs/{id}/force`）、保留、解除、優先度変更（Job Server の強制実行と優先度変更は管理者のみ）、Job Server の依存関係の変更（`POST /api/v1/jobs/{id}/dependency` または `after <job_id> [after_job] [--chain-any]`）
- GPU の要求（`gpus` または `--gpus N`）、`submit_options` の指定（ホストの指定の後に適用）、`LOST` ジョブの再確認（`POST /jobs/{id}/recheck`）

```bash
python -m job_manager.api_client host-status mybox
python -m job_manager.api_client host-get mybox /scratch/me/run042/mol.out --into .
python -m job_manager.api_client force <job id>
```

MoleditPy 内のプラグインは、`job_manager.submit_job(request)` でウィンドウを開かずに投入できます。

ポートの既定は 8765 です。使用中なら空きポートを使い、その番号を記録します。全ルートは [`docs/API.md`](https://github.com/HiroYokoyama/moleditpy_job_manager/blob/main/docs/API.md) にあります。

**トークンが守るもの、守らないもの。** API は `127.0.0.1` だけで待ち受け、トークンが必要で、Web ページの `Origin` を持つリクエストは拒否します。ただし、あなたの権限で動くプログラムはトークンを読んでクラスタに投入できるため、サンドボックスではありません。**New token** で古いトークンは無効になります。

-----

## 9. スタンドアロンモード

Job Manager と Host Monitor は、MoleditPy なしでも起動できます。

```bash
pip install moleditpy-job-manager
moleditpy-job-manager                    # Job Monitor
moleditpy-job-manager --host-monitor     # Host Monitor
```

プラグインのフォルダーやリリースの zip からは `python -m job_manager` で起動します。ホスト、ジョブ一覧、ダウンロード、通知はプラグインと共通です。MoleditPy が必要なのは結果をエディタで開くときだけなので、**Open in MoleditPy** は表示しません。`ssh` と `job-server` の拡張は [Job Manager without MoleditPy](https://github.com/HiroYokoyama/moleditpy_job_manager/blob/main/docs/STANDALONE.md) を参照してください。

MoleditPy 5.3.0 以上では、`moleditpy -r job_manager` でインストール済みの Job Monitor、`moleditpy -r job_manager -m` で Host Monitor を起動できます。`moleditpy --list-plugins` で、この方法で起動できるプラグインを確認できます。

Windows では、`pythonw -m job_manager` を呼ぶ `.bat` でコンソールなしのショートカットを作れます。スタンドアロンは同時に 1 つだけ動き、もう 1 つ起動すると動いている方が前面に出ます。MoleditPy を起動すると、スタンドアロンのモニターを閉じて追跡を引き継ぎます。

-----

## 10. データの保存場所

すべて `~/.moleditpy/job_manager/` にあります。プラグインフォルダーの外なので、プラグインを更新しても消えません。

| ファイル | 内容 |
| :--- | :--- |
| `settings.json` | ホスト、プリセット、設定、コマンドテンプレート（パスワードは保存しません） |
| `jobs.pmejdb` | ジョブ一覧（SQLite） |
| `archived/jobs_<date>.pmejdb` | **File ▸ Clear List...** で保存した一覧 |
| `downloads/` | 取得した結果（ジョブごとのフォルダー） |
| `api_token` | ローカル API の秘密トークン。API を有効にした場合だけ作ります |
| `api.json` | ローカル API の待ち受け先（稼働中のみ） |
| `instances/<pid>.json` | 起動中のインスタンスを見つけるための情報 |

### ジョブ一覧ファイル

新しい一覧は `.pmejdb`（SQLite）です。**File ▸ Save As...** で `.pmejdb` か従来の JSON 形式 `.pmejbs` を保存でき、どちらも File Import とドラッグ＆ドロップで開けます。一覧に結果の内容や認証情報は含みません。保存時に他のウィンドウの変更は保たれます。**Export CSV...** は 1 ジョブ 1 行で書き出します。

従来の `.pmejbs` と `jobs.json` は、**File ▸ Convert to Job Database...** を選ぶまで JSON のままです。先に、その一覧を使う他のウィンドウを閉じ、転送を終わらせてください。元のファイルはアーカイブに保存し、既存の変換先は上書きしません。開くだけでは変換しません。

同期フォルダー上の一覧を、複数の PC で同時に使わないでください。共有するには **Save As** でコピーを作ります。アーカイブと再構築した一覧は読み取り専用です。

### 一覧の再構築

各ジョブは、ホスト上のディレクトリに記録 `.moleditpy_job.json`（名前、ホスト、コマンド、投入者、メモの履歴）を残し、ダウンロードにも含まれます。ディレクトリを共有するジョブは `.moleditpy_job_<id>.json` になります。Job Server は `.moleditpy_server_job.json` も書きます。

- **File ▸ Rebuild from Folder...**: 結果フォルダーから読み取り専用の一覧を作ります。出力のあるフォルダーごとに 1 件で、記録があれば利用します。この一覧のジョブは投入、キャンセル、ポーリングができません。
- **File ▸ Restore from Host...**: ホストのジョブルート以下（2 階層）の記録を読み、ジョブを現在の一覧に戻します。一覧を失ったり消したりしたときや、2 台目の PC で使います。終了済みのジョブは通知もダウンロードもせずに戻り、一覧にあるジョブは重複しません。Job Server ではサーバーのジョブ一覧を使います。
- **File ▸ Write Job Records...**: 3.20.0 より前に投入したジョブの記録を追加します。表示中のどの一覧からでも、結果フォルダー、ホストのディレクトリ、別のフォルダーに書き込めます。既存の記録には追記します。

-----

## 11. 関連項目

- [Official Plugins](./Official-Plugins-JP) — プラグインカタログ全体
- [Plugin: ORCA Input Generator Pro](./Plugin-ORCA-Input-Generator-Pro-JP) — このプラグインがあると **Submit to Cluster...** ボタンとリレータグのチェックボックスが現れます
- [Plugin: Gaussian Input Generator Pro](./Plugin-Gaussian-Input-Generator-Pro-JP) — 同様に `%oldchk` 向け
- [Plugin: ORCA Result Analyzer](./Plugin-ORCA-Result-Analyzer-JP) — 完了した ORCA ジョブの出力を自動的に開きます

-----

*このページは **Job Manager v3.24.8** を対象に、2026-12-26 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
