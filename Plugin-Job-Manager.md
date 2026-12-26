# Plugin: Job Manager

**Job Manager** submits calculations to a remote HPC cluster over SSH — or runs
them right on this machine, with no SSH at all — tracks their queue status, and
fetches the results back into MoleditPy. It is the piece between an input
generator writing a file and a result analyzer opening one: upload, submit,
watch, fetch, open.

| | |
| :--- | :--- |
| Repository | [`moleditpy_job_manager`](https://github.com/HiroYokoyama/moleditpy_job_manager) |
| Author | HiroYokoyama |
| Supported OS | Windows, macOS, Linux, WSL |
| Supported Python | `>=3.9` |
| Supported MoleditPy | `>=5.0.0, <6.0.0` |
| First-party plugin license | LGPL-3.0-or-later |
| Menu location | `Extensions ▸ Job Manager ▸ Job Monitor` / `▸ Host Monitor` / `▸ Submit Job...` / `▸ Settings...` / `▸ Local API...` |
| Extra dependencies | None — uses the system `ssh`/`scp`. `pip install paramiko` only if a host needs password auth |

See [Official Plugins](./Official-Plugins) for the full catalogue.

-----

## 1. Overview

The same submit window and job table work for SLURM, PBS/Torque, SGE/UGE, native Windows (PowerShell) and machines with no scheduler at all, including this one. A wrapper script runs your command and records its exit code and signals, so `FAILED`, `LOST` and walltime kills are told apart the same way on every backend.

-----

## 2. Hosts

`Hosts...` sets the hostname, user, scheduler and remote working directory. **Test Connection** checks them. The up and down arrows set the order used by every host picker; hosts you have not moved follow alphabetically. A host that is switched off cannot be picked for submission.

Backends:

| | OpenSSH (default) | paramiko (optional) | This machine | WSL |
| :--- | :--- | :--- | :--- | :--- |
| Install | nothing | `pip install paramiko` | nothing (bash, or the Windows scheduler) | nothing (a WSL distro with bash) |
| Auth | keys / ssh-agent | keys, agent and passwords | none needed | none needed |
| `~/.ssh/config` | inherited automatically | `HostName`/`User`/`Port`/`IdentityFile` | not applicable | not applicable |
| Job chaining | the queue's dependency flag | the queue's dependency flag | the wrapper waits | the wrapper waits |

On native Windows everything runs in PowerShell, including a helper queue for hosts with no scheduler. With WSL, the job directory and outputs stay on the Linux side, and input files are copied across. Native Windows needs nothing installed, and submitting returns at once while a job or the queue runs for hours. WSL runs the same bash script as a cluster and translates input paths with `wslpath`.

### SSH security

- OpenSSH runs in batch mode, so it never stops at a hidden password prompt.
- A password-only host needs paramiko with **Ask for a password when connecting**. Passwords are never written to disk; you are asked again after a restart.
- Unknown host keys are rejected. A host whose key differs from the stored one is refused with a warning, on both backends. Accepting a new key appends one line to `known_hosts`. paramiko reads `@cert-authority` lines and refuses `@revoked` keys.
- OpenSSH passes no password to the process table.

### Job Server hosts

Choosing **Job Server (HTTPS)** as the **Backend** connects to a [MoleditPy Job Server](https://github.com/HiroYokoyama/moleditpy_job_server) on another PC, without SSH.

1. Set **Server URL** to the address from **Server > Copy connection addresses** on the server PC, such as `https://192.168.1.20:8767`.
2. For the server's local HTTPS, choose **Trust local server CA...**. Compare the SHA-256 fingerprint shown with the one on the server PC, and choose **Yes** only if they match. A publicly trusted address, such as Tailscale Serve, skips this step.
3. Choose **Sign in to Job Server...**. Once signed in, **Sign out...** revokes this device and deletes its credential. A loading window shows while signing in or trusting the CA; **Cancel** stops waiting, but a device or CA the server already accepted is still saved.

The server PC's firewall must allow the port unless you use Tailscale. See the [setup guide](https://github.com/HiroYokoyama/moleditpy_job_server/blob/main/docs/LAN_SETUP.md). A direct LAN connection needs Job Server 0.6.0 or later.

- **Server URL** can be a `.local` name, such as `https://your-pc.local:8767`, once the server has it selected (Job Server 0.6.2 and Job Manager 3.9.2 or later). Selecting a name for the first time replaces the server's local CA, so trust it again on each PC. `.local` names are unreliable on Windows and some networks; a fixed address (DHCP reservation) is safer.
- **Advanced > Login commands** run at the start of each job on the server PC (PowerShell on Windows, Bash on Linux), for setup such as `conda activate`. The server's **Commands before each job** run before them.
- A job can reserve 0 cores and 0 memory, for a script that only waits. A job waiting for a free slot shows **QUEUED** with its place, such as `QUEUED (3 ahead)`. Other waiting jobs can read `PENDING (3 ahead)` or `PENDING (next in line)`, and **Details** has a **Queue position** row (older servers do not report it). A job waiting on a dependency shows as held, with the reason.
- **Hold**, **Release**, **Force Run Now** and **Set Priority...** work on these jobs. Hold needs Job Server 0.13 or later; force run and priority need an administrator account. A held job shows **HELD**.
- **Change After Job...** (in the context and **Job** menus) changes or clears the predecessor of a waiting job, including its `chain_any` flag. It needs Job Server 1.13.0 or later.
- **Reload List** also imports waiting and running jobs submitted from the server's web page or from another computer under the same user. Finished jobs are not imported.
- Downloaded results are checked against the server's SHA-256.
- If the server cannot be reached, the error says why, and Job Manager retries at least every 2 minutes (15 minutes for SSH hosts). **Refresh Now** (F5) retries at once.

### Shared login nodes

A login node is shared by many people, so keep probing light. Under `Hosts... ▸ Monitoring`:

- untick **Sample load and memory in the Host Monitor** to never probe the host (its card still lists your jobs);
- or sample less often with **Monitor every**;
- set **Poll jobs every** to something unhurried, such as 600 s. It overrides the global poll interval for that host only.

### Sharing host settings

**Hosts... ▸ Export...** and **Import...** share host profiles, optionally with presets, as `.pmejhst` JSON files. Local paths and authentication data are not exported. These fields are removed on export and ignored on import: `key_path`, `equal_path`, `server_id`, `server_key_path` and `server_ca_file`. A field can contain `{{ASK}}`, `{{ASK:Label}}` or `{{ASK:Label|default}}`, and the importer is asked once per label, in one dialog. Blank fields stay blank.

A shared file cannot run commands on the importing computer: unsafe ssh options and jump hosts are refused, and a host with login commands or a local or WSL backend is listed for confirmation and imported switched off.

-----

## 3. Submitting a job

**New Job...** picks the host and the input files, and sets walltime, nodes, memory and modules. **Template...** has a usual command for each program: ORCA, Gaussian, CP2K, GAMESS, MOPAC, NWChem, Psi4, PySCF, Quantum ESPRESSO, VASP and xTB. For example, ORCA needs its absolute path to start MPI workers, `g16` writes its own `.log`, and VASP takes no input file name. **Script preview** shows the exact wrapper. Only enabled hosts are listed; if the last or resubmitted host is switched off, another enabled host is chosen.

Walltime starts empty, which means no limit. **Do not start before** delays the start. On a Job Server host, a request over the server's total CPU or memory budget stays in the window so you can adjust it. Input names that clash with the wrapper, log or completion files are refused before upload.

The **Note** field keeps free text with the job. It appears in the **Note** column, can be changed with **Job ▸ Edit Note...**, and **Details** lists its history.

### Presets and defaults

**Save** beside the Preset list stores the form under a name, and **Delete** removes it. **★ Default** makes the selected preset the host's default.

**Settings ▸ Submit ▸ New submission starts from** chooses what a new form holds: the host's default preset (the starred one; an empty form if none), an empty form, or the last preset used on that host. Resubmit always starts from the job's own settings. The same group sets the starting state of the submit-window ticks (download results automatically, download every output file, take cores and memory from the input, open results in MoleditPy). **Download results automatically** starts off.

### Resources from the input

ORCA, Gaussian, Psi4, NWChem and Q-Chem inputs are read for memory and cores, without overwriting values you typed. ORCA's `%maxcore` is per core and is multiplied out. Psi4's `KiB`, `MiB`, `GiB` and `TiB` units are understood. GAMESS inputs are not read, because `MWORDS` is per compute process and the process count is on the `rungms` command line; the preset applies. A dropped input replaces the preset's cores and memory.

Input cores are shared among **Tasks**, rounded up. For ORCA on SLURM they become **Tasks** with one CPU each (`--ntasks=8`). A **Tasks** value you typed is kept.

### Commands and placeholders

| Placeholder | Meaning |
| :--- | :--- |
| `{input}` | the first input file |
| `{stem}` | its name without the extension |
| `{1}`, `{2}`, ... | the input files in list order |
| `{all}` | every file, separated by spaces |

Only braces count, so `${1}` stays a shell parameter. A number past the end of the list is refused. The spellings `[input]` and `{basename}` are refused too; the error names the brace spelling to use. In a batch each job has only `{1}`. **Placeholder help...** in the Template menu lists them all. A dropped `.sh` file defaults to `bash {input}`.

Saved commands and per-extension defaults can belong to one host or to all hosts; the host's own come first. Switching host replaces a command that was filled in automatically, never one you typed or picked. **Command Templates...** (Settings ▸ Submit, or Hosts) manages them and has **Copy to host...**. Removing a host removes its templates too.

### Submit options

Arguments for the submit command itself, such as a billing group or a PBS Pro `select`, go in **Submit options** (`qsub <options> moleditpy_run.sh`):

- on the host (`Hosts... ▸ Advanced`) for all its jobs, such as `-W group_list=mygroup`;
- on the preset (**New Job... ▸ Resources**) for one kind of job, such as `-l select=1:ncpus={cpus}:mem={memory}`.

The host's come first. The command placeholders work here. Each word is quoted, so `;` cannot start a second command. **Script preview** shows the exact submit line. Hosts with no queue ignore them.

If you write directives yourself, note that memory units differ: PBS and SGE read a bare number as bytes, and SLURM and SGE refuse `8GB`.

### GPUs

The **GPUs** field requests NVIDIA GPUs. SLURM gets `#SBATCH --gres=gpu:N`, PBS gets `ngpus=N` on its nodes line, and the [helper queue](#4-the-helper-queue) and Job Server 1.10.0 or later reserve them (older servers refuse the request before upload). A request over the host's or server's GPU budget is refused. Leave it at 0 for CPU jobs.

### Several files and drag-and-drop

Input paths are listed with **File**, **Folder** and **Status** columns. Add files with **Add files...**, by drag-and-drop or by pasting paths. **Move up / Move down** sets the order; the first file names the job and fills `{input}`. Duplicate upload names must be renamed or submitted separately.

- Dropping several files on the Job Monitor opens one submit window per file (more than ten asks first). Hold **Shift** to get one window and one job with all of them.
- Files dropped on an open submit window join that job.
- **Submit each file as its own job** runs the same command on many files. Each input's resources are read and checked against the host budget before anything is submitted.
- A drop always copies; the original file stays.
- **Shift** during a drag from the file manager does not move the original either.

### Work already on the host

Tick **Work already on the host** and give a directory and a command instead of uploading; `~/runs/mol42` and a command is a whole job. An input file named there is optional; **Check** confirms it exists. The directory is never created, and files the wrapper writes carry the job id, so several jobs can share it.

### Reusing another job's file

**Use Job Manager relay tag** in [ORCA Input Generator Pro](./Plugin-ORCA-Input-Generator-Pro) and [Gaussian Input Generator Pro](./Plugin-Gaussian-Input-Generator-Pro) writes `[prevfile:.ext]` in place of a file name, such as an ORCA `* xyzfile` or a Gaussian `%oldchk`. At submission you choose the source job (same host only), and the file is copied on the host. `[prevfile:.res/.xyz]` reaches a file one folder down; two separate tags do not do the same.

The source job may still be running. The new job then starts only after it succeeds, and copies the file just before it starts. If the source cannot be waited for, the submission is refused.

### Chaining jobs

Jobs can run after another using the scheduler's own dependency (SLURM `--dependency`, PBS `#PBS -W depend`, SGE `-hold_jid`), or a wrapper that waits where there is no queue. Each job waits for one predecessor; put branching dependencies in **Extra directives**. **Continue even if the earlier job fails** changes `afterok` to `afterany`. SGE's `-hold_jid` releases a job however the earlier one ended. **Run after the job already queued on this host** starts unticked.

A job stuck behind a failed job is shown as `BLOCKED`. OpenPBS 23.06 may delete such a job itself; it then shows `LOST`. A failed upload or timeout of a predecessor is reported, and the dependency is never silently dropped. Cancelling a job releases its dependents only in the helper queue.

Tested with SLURM 21.08.5, OpenPBS 23.06.06 and Grid Engine 8.1.9. Check the behaviour on your own cluster.

### Starting a job now

On a host with no queue system, **Force run: start now, ahead of the queue** starts the job as soon as it reaches the host, past the job limit and the core and memory budgets. Use it for quick checks. **Force Run Now** does the same for a waiting job. A forced job runs beside the others, and the helper queue counts its cores until it ends. A job chained behind an unfinished one cannot be forced. **Wait for previous forced job** runs forced jobs one at a time.

-----

## 4. The helper queue

On a host with no scheduler, including this machine, the helper queue starts jobs according to **physical cores and memory**, not a job count. It needs nothing installed, keeps running with MoleditPy closed, and exits when empty. It is readable over `ssh` as numbered shell scripts. A chained-lane mode is available for hosts where nothing may be left running unattended.

- **Priority**: −1000 to 1000 (default 0); higher runs first, equal values in submission order. Change it with **Set Priority...** or **Details**.
- **Hold** and **Release** pause and resume a waiting job. Held jobs and jobs waiting on another show **HELD** with the reason.
- A job that does not fit holds back the ones behind it.
- **GPUs**: set **GPUs available** under `Hosts...` or let it be detected. A GPU job waits until enough GPUs are free and is pinned with `CUDA_VISIBLE_DEVICES`. Jobs asking for none are not pinned. A forced job shares busy GPUs.
- **0 CPUs** reserves no cores, so the job starts even when all cores are busy (useful for waiting jobs and GPU-only work).
- The queue runner script is named `moleditpy_runner_v<version>.sh` / `.ps1`. Old copies are left on the host.

-----

## 5. Tracking and results

The job table shows the number (**No.**, in submission order), queue id, state, what the job waits for, elapsed time and the submitted and updated times. Newest comes first. Click a header to sort, type to filter all columns, or use the menu beside the filter: All jobs, Running and waiting, Running, Waiting, Finished, or Failed or cancelled. Filter and sort are kept until Job Manager quits.

Tracking resumes by itself after closing the window or restarting MoleditPy. It also resumes after closing the project.

| State | Means |
| :--- | :--- |
| `SUBMITTED` / `PENDING` | queued |
| `RUNNING` / `COMPLETING` | on a node |
| `DONE` | finished, exit code 0 |
| `FAILED` | finished, non-zero exit code (shown in the table) |
| `CANCELLED` | you cancelled it |
| `LOST` | gone from the queue with no exit code |
| `QUEUED` | chained behind an unfinished job; on a Job Server, also waiting for a free slot |
| `BLOCKED` | behind a failed job, under a dependency that can never be met |

`FAILED (rc=143)` means the scheduler killed the job (walltime, preemption or node drain). `LOST` means it left the queue without writing an exit code (hard kill, out of memory, node failure); **Download** and **Log** still work. A finished job can show `LOST` if a network file system was slow: **Re-check State** asks the host again and downloads the results if it finds them.

### Opening a job

**Log**, **Job Files**, **Download**, **Tail File...** and **Details** are below the table; **Job Actions** holds the rest. A double-click runs Details, Log or Job Files according to the state, and that button is tinted green.

- **Job Files** lists the job's files, both local and on the host, and downloads a file when you open it. **Download** fetches several at once and lets you choose the folder. Folders sort first and names naturally (`step2` before `step10`). The main output is picked by extension (`.out`, `.log`, ..., `.xyz`), preferring the file nearest the job directory; **Tail File...** and **Download** use the same order. Fetched files stay listed as local and reopen without another download. Click a header to sort by name, size, type or location.
- A finished job's **Download when the job ends** option is greyed out in Details; name, fetch patterns and results folder stay editable.
- Downloading from a running job takes a snapshot; the final results are still fetched when it ends. A failed fetch never returns an old copy as new, and downloads do not overwrite your input files.

### Results

With **Download results automatically** on, outputs are saved next to the input by default. With **Open the results in MoleditPy when they arrive** ticked, they open once in the plugin that handles the file type, such as the [ORCA Result Analyzer](./Plugin-ORCA-Result-Analyzer). The editor is cleared first, asking about unsaved work as **File > New** does.

**Job ▸ Resubmit** reopens the submit window filled with the job's host, inputs and resources. **Details** shows the job record, with **Files and folders** and **Full record and script** tabs.

### Text viewer

`.txt` results, **Log** and **Open in Text Viewer** (any file) use the built-in viewer. **Ctrl+F** searches; Enter or F3 finds the next match, with Shift the previous one. It does not lock the file.

The viewer is read only until **File > Edit Mode** (Ctrl+E) is on. Outside it, **Ctrl+S** is Save As, so a result is not overwritten by accident. In Edit Mode **Ctrl+S** overwrites the file. You are asked before discarding unsaved changes or overwriting a file that something else changed. Encoding, byte order mark and line endings are kept unless you change them in the **File** menu. Files over 5 MB show only their end and cannot be edited. **Reopen with Encoding** reads a file again in another encoding. The window also has **New**, **Open**, **Print**, **Replace**, **Go to Line**, line numbers and zoom.

### File Browser and SSH Terminal

**File Browser** (toolbar or **Tools**) browses a host's whole remote root, for files a queue left beside the jobs or jobs the list no longer knows. For a Job Server host it shows what the server allows.

- A folder is read when you open it, and shows at most 50,000 rows. **Refresh** reads again. Hidden names are not listed, and the filter covers opened folders only.
- A file is fetched again each time you open it. Files over 100 MiB ask first.
- Saving an edit changes only the local copy, not the file on the host.
- **Open in Text Viewer** keeps the browser open. **Open in MoleditPy** (also in the text viewer) passes the whole file to the editor and closes the window.

**SSH Terminal** opens the system terminal on a host's home directory. **SSH Terminal Here** in a job's context menu opens it in the job's directory.

### Job list windows

Two MoleditPy windows share one job list. **View ▸ Reload List** (`Ctrl+R`) re-reads it and reports what the other window changed.

-----

## 6. Host Monitor

`Extensions ▸ Job Manager ▸ Host Monitor` shows CPU load and memory history of the hosts while the window is open. Sampling stops when it closes. Cards show instantaneous CPU and the 1, 5 and 15 minute load averages (Windows shows instantaneous load only). A Job Server card shows the server's CPU, memory, jobs, reserved CPU budget and whether the queue is paused. Hiding or restoring a card also applies to the web page.

A host with an NVIDIA GPU also gets a GPU meter (mean of all GPUs; the tooltip lists each) and history graph, and the queue line counts reserved GPUs. GPUs are read with `nvidia-smi`, found even when it is not on `PATH` (WSL and Windows NVSMI folders). **View ▸ Show GPUs** hides the display without changing what is sampled.

### Web Monitor: checking from a phone

Tick **Serve the Host Monitor to a browser** under **Web Monitor** in **Settings...** to view the same cards and job lists as a web page, for example on a phone. It works with the Host Monitor window closed and from the tray.

- The page is read-only: nothing on it cancels, submits, downloads or deletes.
- It listens on `127.0.0.1` only. Hosts are sampled only while someone is looking, and stop six minutes after the last request.
- For access from elsewhere use [Tailscale](https://tailscale.com). **Links and Tailscale...** runs `tailscale serve --bg --https=8770 8770` (its own port, not 443, where a Job Server on the same PC is published), shows the link, and **Unpublish** withdraws only that port. HTTPS must be enabled on the tailnet.
- The page has Auto, Light and Dark themes and a selectable refresh interval.

-----

## 7. Settings, tray and notifications

**Settings...** (**Tools** menu, tray menu or `Extensions ▸ Job Manager`) holds the poll interval, results folder, submission defaults, notifications, task bar and tray, Web Monitor and local API. `About...` in the same menu shows the version and licence.

While jobs are tracked, a **tray icon** is green when running, amber when waiting and red for a failure you have not seen. Its menu opens the monitor, starts a job, refreshes, jumps to an active job, opens Settings and quits MoleditPy. On Windows the task bar button shows batch progress and flashes when a job ends. MoleditPy's status bar shows a counter while jobs are active; clicking it opens the monitor. With none, nothing is polled.

**Keep the Job Manager running after MoleditPy closes** (Settings ▸ Desktop, off by default) keeps it in the tray, polling, downloading and serving the Web Monitor. Reopening MoleditPy takes the jobs back. By default it applies only if Job Manager was opened in that session.

A desktop notification (on by default) reports jobs that finish, fail or vanish.

### Chat alerts

**Chat webhook...** takes a webhook URL and posts the same message to Slack, Discord, Teams or any service that accepts a JSON POST. Only `http` and `https` are accepted, and nothing is sent until you set a URL. Saving a URL does not switch it on: alerts stay off until you tick **Post to a chat room**, which cannot be ticked before a URL is set. Messages include the job and host names. Clearing the URL turns alerts off.

-----

## 8. Submitting from other programs

### From an input generator

With this plugin installed, [ORCA Input Generator Pro](./Plugin-ORCA-Input-Generator-Pro), [Gaussian Input Generator Pro](./Plugin-Gaussian-Input-Generator-Pro), [GAMESS Input Generator Pro](./Plugin-GAMESS-Input-Generator-Pro) and the MOPAC, NWChem, Psi4, PySCF, CP2K, Quantum ESPRESSO, VASP, Molpro and CFOUR input generators show **Submit to Cluster...** beside Save. It saves the input and opens the submit window with it. The window starts on a host with an **equal path** (local mirror) if you have one. A host you pick yourself stays picked. Other plugins can call `job_manager.submit_file(paths, name="")`.

### From a script (local API)

Scripts and other applications can submit, watch and download jobs through an HTTP API on `127.0.0.1`. It is off until you enable it under `Extensions ▸ Job Manager ▸ Local API...` (standalone: **Settings... ▸ Local API...**). The dialog shows the URL and token, and the API starts at every launch until you turn it off. Several MoleditPy windows share one API.

```bash
python -m job_manager.api_client submit h2o.inp \
    --host mycluster \
    --command "/opt/orca/orca {input} > {stem}.out" --cpus 8 --memory 16GB

python -m job_manager.api_client wait <job id> --download
```

Several files keep the listed order (`files=[...]` in `JobManagerClient.submit`); `GET /ping` reports this in `files_order` and `command_placeholders`:

```bash
python -m job_manager.api_client submit opt.inp guess.gbw \
    --host mycluster --command "prog {1} --restart {2}"
```

Use the form that matches your installation:

| Installed as | Run |
|---|---|
| Plugin from the registry, MoleditPy 5.3+ | `moleditpy -r job_manager submit ...` |
| `pip install moleditpy-job-manager` | `moleditpy-job submit ...` |
| A copy of the `job_manager` folder | `python -m job_manager.api_client submit ...` |

The command talks to the running Job Manager, so jobs appear in its monitor. Exit status: 0 success, 1 API error, 2 a waited-for job did not end DONE. `moleditpy -r job_manager --help` lists the commands, `COMMAND --help` describes one, and `moleditpy-job submit --help` shows a multi-file example. Given a command, no window is opened.

From Python:

```python
from job_manager.api_client import JobManagerClient

client = JobManagerClient()          # finds the running MoleditPy itself
job = client.submit(host="mycluster", files=["h2o.inp"],
                    command="/opt/orca/orca {input} > {stem}.out")
final = client.wait(job["id"])
```

The client uses only the standard library and can be copied next to your program. The API can also:

- pause, resume or change a host's helper queue (`POST /hosts/{id}/queue`), and copy files already on the host with `relay_source_dir` and `relay_filenames`;
- report load and queue (`GET /hosts/{id}/status`), also for Job Server hosts (`queue.kind` is `job_server`);
- list, check and download files on a host (`/hosts/{id}/files`, `/file`, `/download`);
- force run (`"force_run": true` on submit, or `POST /jobs/{id}/force`), hold, release and prioritise jobs (on a Job Server, force and priority need an administrator), and change a Job Server dependency (`POST /api/v1/jobs/{id}/dependency`, or `after <job_id> [after_job] [--chain-any]`);
- request GPUs (`gpus`, or `--gpus N`), add `submit_options` (applied after the host's own), and re-check `LOST` jobs (`POST /jobs/{id}/recheck`).

```bash
python -m job_manager.api_client host-status mybox
python -m job_manager.api_client host-get mybox /scratch/me/run042/mol.out --into .
python -m job_manager.api_client force <job id>
```

Inside MoleditPy, a plugin can call `job_manager.submit_job(request)` to submit without opening the window.

The port defaults to 8765; if it is taken, a free one is used and recorded. All routes are in [`docs/API.md`](https://github.com/HiroYokoyama/moleditpy_job_manager/blob/main/docs/API.md).

**What the token protects, and what it does not.** The API listens on `127.0.0.1` only, requires the token, and refuses requests carrying a web page's `Origin`. Any program running as you can read the token and submit to your clusters, so it is not a sandbox. **New token** invalidates the old one.

-----

## 9. Standalone mode

Job Manager and Host Monitor also run without MoleditPy:

```bash
pip install moleditpy-job-manager
moleditpy-job-manager                    # Job Monitor
moleditpy-job-manager --host-monitor     # Host Monitor
```

From the plugin folder or release zip, `python -m job_manager` does the same. Hosts, job list, downloads and notifications are shared with the plugin; only opening results in the editor needs MoleditPy, so **Open in MoleditPy** is hidden. See [Job Manager without MoleditPy](https://github.com/HiroYokoyama/moleditpy_job_manager/blob/main/docs/STANDALONE.md) for the `ssh` and `job-server` extras.

With MoleditPy 5.3.0 or later, `moleditpy -r job_manager` opens the installed Job Monitor and `moleditpy -r job_manager -m` the Host Monitor. `moleditpy --list-plugins` lists what can be started this way.

On Windows, a `.bat` running `pythonw -m job_manager` makes a desktop shortcut without a console. Only one standalone instance runs; starting another brings it forward. Starting MoleditPy closes a standalone monitor and takes over its tracking.

-----

## 10. Where your data lives

Everything is in `~/.moleditpy/job_manager/`, outside the plugin folder, so plugin updates do not touch it.

| File | Holds |
| :--- | :--- |
| `settings.json` | hosts, presets, preferences, command templates (never passwords) |
| `jobs.pmejdb` | the job list (SQLite) |
| `archived/jobs_<date>.pmejdb` | lists saved by **File ▸ Clear List...** |
| `downloads/` | fetched results, one folder per job |
| `api_token` | the local API secret, created only if you enable the API |
| `api.json` | where the local API is listening, while it runs |
| `instances/<pid>.json` | how a running instance is found |

### Job list files

`.pmejdb` (SQLite) is used for new lists. **File ▸ Save As...** writes `.pmejdb` or the old JSON `.pmejbs`, and both open by File Import and drag-and-drop. Lists hold no result contents or credentials, and another window's changes are preserved when saving. **Export CSV...** writes one row per job.

Old `.pmejbs` and `jobs.json` stay JSON until you choose **File ▸ Convert to Job Database...**. Close other windows using the list and finish transfers first. The original file is archived, and an existing target is never overwritten. Opening a file never converts it.

Do not use a synchronized folder as a live list shared between computers. Use **Save As** to share a copy. Archived and rebuilt lists are read only.

### Rebuilding a list

Each job leaves a record, `.moleditpy_job.json`, in its directory on the host (name, host, command, submitter, note history), and it comes back with downloads. Jobs sharing a directory get `.moleditpy_job_<id>.json`. A Job Server also writes `.moleditpy_server_job.json`.

- **File ▸ Rebuild from Folder...** builds a read-only list from result folders, one entry per folder with outputs, using these records where present. Nothing in it can be submitted, cancelled or polled.
- **File ▸ Restore from Host...** reads the records under the host's job root (two levels down) and takes the jobs back into the live list. Use it after losing or clearing a list, or on a second computer. Finished jobs return without a notification or download, and jobs already listed are not added twice. On a Job Server the server's job list is used.
- **File ▸ Write Job Records...** adds records for jobs submitted before 3.20.0, from any list shown, into the results folder, the host directory or another folder. An existing record is extended.

-----

## 11. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: ORCA Input Generator Pro](./Plugin-ORCA-Input-Generator-Pro) — gains a **Submit to Cluster...** button and a relay-tag checkbox with this plugin installed
- [Plugin: Gaussian Input Generator Pro](./Plugin-Gaussian-Input-Generator-Pro) — same, for `%oldchk`
- [Plugin: ORCA Result Analyzer](./Plugin-ORCA-Result-Analyzer) — opens a finished ORCA job's output automatically

-----

*This page documents **Job Manager v3.24.8**, and was last updated on 2026-12-26. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
