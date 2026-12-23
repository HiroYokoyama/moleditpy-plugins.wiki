# Plugin: Job Manager

> [!WARNING]
> **Upgrade to v3.24.6 if you used v3.24.5 or earlier.** A result with the same name as an input (an optimized `mol.xyz`, for example) was not downloaded, and the input was counted as the result. It is saved as `mol.result.xyz` now: download such jobs again and redo work that used the old file. An input edited right after **Submit** could be uploaded in its edited form. On SGE, `h_vmem` was requested once per slot, so jobs with `-pe` asked for several times the memory.
>
> **Upgrade to v3.24.5 if you used an earlier version.** After the same file name was run twice, **Job Files** of the first job showed and opened the output of the second one as its own: redo comparisons made that way. Resource requests could also be wrong: a preset with 8 tasks and an input with 8 cores asked for 64.
>
> **Upgrade to v3.22.5 if you used an earlier version** and either of the following applies; both gave wrong results without any error message. With a chain or slot limit in force, a job relayed from a source job that was still running could start before the source finished and read its files half written, because only the chain predecessor was waited for; rerun relayed jobs whose source was still running when they started. And a GAMESS input with `MWORDS` was booked as the memory of the whole job, though `MWORDS` is per compute process, so a multi-process run asked the scheduler for a fraction of what it used; check the memory of GAMESS jobs submitted without a preset memory figure.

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

Job Manager is a queue-agnostic front end: the same submit wizard and job
table work whether the target is SLURM, PBS/Torque, SGE/UGE, native Windows
(PowerShell), or a machine with no scheduler at all — including this one, with
nothing installed. A generated wrapper script installs exit-code and signal
traps around your command before it runs, which is how the plugin tells
`FAILED` from `LOST` from a walltime kill identically across every backend,
without depending on `sacct` or site-specific `qstat -f` parsing.

-----

## 2. Adding a host

`Hosts…` opens a dialog for hostname, user, scheduler, and a remote working
directory; **Test Connection** checks it before you rely on it. From 3.14.2
the up and down arrows beside the host list set the order every host picker
uses, so a cluster used daily need not sit below rarely used ones; hosts not
yet moved follow alphabetically. Four backends are available:

| | OpenSSH (default) | paramiko (optional) | This machine | WSL |
| :--- | :--- | :--- | :--- | :--- |
| Install | nothing | `pip install paramiko` | nothing (bash, or the Windows scheduler) | nothing (a WSL distro with bash) |
| Auth | keys / ssh-agent | keys, agent **and passwords** | none needed | none needed |
| `~/.ssh/config` | inherited automatically | `HostName`/`User`/`Port`/`IdentityFile` | not applicable | not applicable |
| Job chaining | the queue's own dependency flag | the queue's own dependency flag | the wrapper waits for the process | the wrapper waits for the process |

The OpenSSH backend runs `ssh` in batch mode, so a background thread never
blocks on an invisible password prompt and no password ever reaches the
process table. A host that only accepts passwords needs the paramiko backend
with *Ask for a password when connecting* ticked. Passwords are never written
to disk — held in memory for the session, asked for again after a restart.
Unknown host keys are rejected, not silently trusted. From 3.11.1 a host whose key differs from the one on file is refused with a warning and nothing to accept, on both backends. Accepting a new key appends one line to `known_hosts` and leaves the rest of the file untouched. The paramiko backend reads `@cert-authority` lines and refuses `@revoked` keys.

Running on **Windows natively** needs nothing installed: the wrapper, the
status checks and the plugin's own commands are all PowerShell, which ships
with the OS, including a PowerShell-flavoured helper queue for hosts with no
scheduler. Running **inside WSL** from Windows keeps the job directory, the
wrapper and the outputs on the Linux side — the same bash script a cluster
would run — with input files translated and copied across via `wslpath`.

### Job Server hosts

A fifth backend, **Job Server (HTTPS)**, connects to a [MoleditPy Job Server](https://github.com/HiroYokoyama/moleditpy_job_server)
on another PC, with no SSH involved. The host form shows only the rows the chosen
**Backend** uses, and the Job Server rows follow the order of setup:

1. Set **Server URL** to the address from **Server > Copy connection addresses** on the
   server PC, such as `https://192.168.1.20:8767`.
2. For the server's local HTTPS, choose **Trust local server CA...**. Job Manager shows the
   CA's SHA-256 fingerprint. Compare it with the server PC and choose **Yes** only if they
   match. A publicly trusted address, such as Tailscale Serve, skips this step.
3. Choose **Sign in to Job Server...**.

The server PC's firewall must allow the port unless you use Tailscale. See the
[setup guide](https://github.com/HiroYokoyama/moleditpy_job_server/blob/main/docs/LAN_SETUP.md), which also covers trusting the CA in a browser for the
Web UI. Job Server 0.6.0 or later is needed for a direct LAN connection.

When a Job Server cannot be reached, polling backs off but retries at least
every 2 minutes (an SSH host waits up to 15), so a brief drop recovers by
itself; **Refresh Now** (F5) retries at once. From 3.20.0 the error says why
in plain words: the name did not resolve, the connection was refused, or the
server did not answer in time. A `myserver.local` name depends on mDNS, which
is unreliable on Windows and on networks that block it; give the server PC a
fixed address (a DHCP reservation) and use that in **Server URL**.

**Advanced > Login commands** run on the server PC at the start of each job, in its shell
(PowerShell on Windows, Bash on Linux), for setup such as `conda activate`. The server's own
**Commands before each job** run before them, for every user.

**Server URL** can also be a `.local` name, such as `https://your-pc.local:8767`, once the
server has it selected. This needs Job Server 0.6.2 and Job Manager 3.9.2 or later. Selecting
a name for the first time replaces the server's local CA, so choose **Trust local server CA...**
again on each PC.

A job's file list, **Job Files** (called File Browser before 3.18.0), needs no download or mirror: with nothing local, it lists the job's
directory on the host, and opening a file there downloads it first. Double-clicking a finished
job opens it too. **Download** remains the way to fetch several files at once or choose a folder. From 3.10.0 the browser also lists the host's files after some have been downloaded: local rows appear at once and the host listing is merged in when it arrives.

From 3.18.0 the file lists sort by a click on a header (name, size, type, location), folders
first and names in natural order (`step2` before `step10`); sizes sort by bytes. Folders start
closed, and the folder holding the main output is opened. The main output is chosen by
extension first (`.out`, `.log`, ..., `.xyz`); between files of the same extension the one
nearest the job directory wins, so a step's copy in a sub-folder does not replace the job's
own result. **Tail File** and **Download** list files in the same order: Tail File opens the
folder of the file it picks, Download opens every folder with a ticked file, and a filter in
Tail File opens every folder with a match.

**Log** (called Tail Log before 3.18.2) leads the row of buttons below the job table. A
double-click on a job runs Details, Log or Job Files depending on the job's state; the button
it would press is tinted light green while the job is selected. Once a job has ended,
**Download when the job ends** in Details is greyed out; the name, fetch patterns and results
folder stay editable for a later Download.

From 3.11.0 a job waiting on a Job Server shows its place in the queue: **State** reads `PENDING (3 ahead)` or `PENDING (next in line)`, and **Details** has a **Queue position** row. An older server does not report it. From 3.10.1 **Sign in to Job Server...** and **Trust server CA...** show a loading window while they wait; **Cancel** stops waiting, and a device or CA the server already accepted is still saved.

From 3.13.0 **Hold**, **Release**, **Force Run Now** and **Set Priority...** work on Job Server jobs too. Hold needs Job Server 0.13 or later, and a held job shows **HELD**; force run and priority need an administrator account on the server. A Job Server job may reserve 0 cores and 0 memory, for a script that only waits. Once signed in, the host form shows **Sign out** instead of a second sign-in button: it revokes this device on the server and deletes its saved credential, after which **Sign in to Job Server...** returns. (3.12.0 first let a host sign in again without being deleted.)

From 3.13.3 a Job Server job that is waiting only for a free slot shows the server's own word, **QUEUED**, with its place in the queue as before (`QUEUED (3 ahead)`). A job waiting on a dependency still shows as held, with the reason. Double-clicking a QUEUED Job Server job, or opening its details, treats it as not yet started.

From 3.15.0 **Reload List** also asks each Job Server host for its jobs and adds the waiting or running ones the list lacks — a job submitted from the server's web page, or from another computer signed in as the same user. From then on they are polled, tailed, cancelled and downloaded like any other. Finished jobs are not imported.

From 3.14.0 a result fetched from a Job Server is checked against the SHA-256 the server sends with that download, instead of first asking the server to hash every file in the job folder. A large job that had just finished, or one still running, could take longer to hash than the 30-second timeout, and the fetch failed; that no longer happens.

### Host Monitor

`Extensions ▸ Job Manager ▸ Host Monitor` shows live CPU load and memory history for all configured hosts in real time while the window is open. Sampling stops immediately when the window closes to avoid touching login nodes unnecessarily. Each host card displays an instantaneous CPU meter alongside the kernel's three load averages (1, 5, and 15 minutes, parsed directly from `/proc/loadavg` or `uptime`). On Windows hosts where run-queue averages do not exist, only the instantaneous load is shown rather than misrepresenting CPU usage as a queue average. A Job Server host's card (from 3.10.0) shows the server PC's CPU and memory, its running and waiting jobs, the reserved share of the CPU budget and whether the queue is paused. Hiding or restoring a card applies to the browser page too.

From 3.21.0 a host with an NVIDIA GPU also gets a purple GPU meter (the mean use of every GPU; the tooltip lists each one) and a GPU history graph, and the queue line counts reserved GPUs beside cores and memory. GPUs are read with `nvidia-smi`, found even when it is not on `PATH` (WSL's `/usr/lib/wsl/lib`, Windows' NVSMI folder). **View ▸ Show GPUs** hides the GPU display; it changes only what is shown, not what is sampled.

**Checking on it from a phone.** Tick **Serve the Host Monitor to a browser** under **Web Monitor** in **Settings…** and the same cards, meters and job lists are served as a web page — with or without the Host Monitor window open, and from the tray process too once MoleditPy has closed. Hosts are sampled only while someone is looking, and sampling stops six minutes after the last request. The page is **read-only** — nothing on it cancels, submits, downloads or deletes — and the socket binds `127.0.0.1` and nothing else; reaching it from elsewhere is [Tailscale](https://tailscale.com)'s job (`tailscale serve --bg --https=8770 8770`, which **Links and Tailscale…** can run for you and then hand you the real tailnet link, with **Unpublish** to withdraw it). The theme button cycles **Auto → Light → Dark**; Auto (the default) follows the device's own light/dark setting, including a switch made while the tab is open. You can also choose how often the page polls. From 3.21.0 its bars use the desktop window's colours — CPU green, memory blue, GPU purple — instead of turning amber and red with the value, and it shows the GPU bar under the same **Show GPUs** setting. Serving over the tailnet needs HTTPS enabled on that tailnet; serving on `127.0.0.1` needs nothing. From 3.22.5 the page is published on its own tailnet HTTPS port — the same number as its local port, 8770 by default — rather than on 443, where a Job Server on the same machine is published; **Unpublish** withdraws only that port, and whether it is published is read from Tailscale when the dialog opens.

### Shared login nodes

A supercomputer's login node is shared by hundreds of people. Its load is theirs, not yours, and a probe every few seconds is traffic its admins ask users not to make. Three per-host settings in `Hosts… ▸ Monitoring` keep the plugin polite:

- untick **Sample load and memory in the Host Monitor** — the host's card stays and still lists your jobs, but the host is never probed;
- or keep sampling less often with **Monitor every**;
- and set **Poll jobs every** to something unhurried (say 600 s). It overrides the global job-poll interval for that host only, so a busy cluster can be asked every ten minutes while your workstation is still checked every thirty seconds.

### About

`Extensions ▸ Job Manager ▸ About` shows the plugin's version, repository and licence.

-----

## 3. Submitting a job

`New Job…` picks the host, takes an input file (or several), and fills in
walltime / nodes / memory / modules, with a **Template…** dropdown carrying a
conventional invocation for every program MoleditPy writes input for — ORCA,
Gaussian, CP2K, GAMESS, MOPAC, NWChem, Psi4, PySCF, Quantum ESPRESSO, VASP and
xTB — with the caveats that matter (ORCA needs its own absolute path to start
MPI workers; `g16` writes its own `.log`; VASP takes no input filename at
all). A **Script preview** tab shows the exact wrapper before you submit, and
the whole form saves as a named preset with **Save** beside the Preset list;
**Delete** removes one after asking. **★ Default** makes the selected preset
the host's default. The star is used only when **New submission starts from**
(below) is set to the host's default preset; from 3.18.4 its tooltip says
whether that setting is on, and starring a preset while it is off tells you
what to change.

What a new submission fills in is set under **Settings ▸ Submit ▸ New
submission starts from**: the host's default preset (the default from 3.22.3; a host
with no starred preset still opens an empty form), an empty form, or the
preset last used on that host. Resubmit always starts from the job's
own settings. The ticks in the submit window — download results
automatically, download every output file, take cores and memory from the
input, open the results in MoleditPy — apply to that one job; their starting
state is set in the same Settings group (from 3.16.0). From 3.20.0 *Download
results automatically* starts **off**: results stay on the host until you ask
for them, unless you turn it on in Settings or for the job.

From 3.19.0 the submit window has a **Note** field: free text kept with the
job, shown in the list's **Note** column (full text in the tooltip) and
changed later with **Job ▸ Edit Note...**; **Details** lists every change in
the note history. A note sent to a Job Server is stored there too, read back
from the server and kept on Resubmit. From 3.19.1 an input dropped on the
window replaces a preset's cores and memory with the ones the input asks
for.

From 3.18.4 the submit window lists only enabled hosts. A host switched off in
the Hosts dialog cannot be picked, and a remembered last host, a Resubmit or a
mirror match that names one falls back to an enabled host. With every host
switched off, the window says so instead of asking for a new host profile.

ORCA, Gaussian, Psi4, NWChem and Q-Chem inputs are read for their own
memory and core requests, so the wizard fills those fields in on its own —
ORCA's `%maxcore` is *per core* and gets multiplied out — without overwriting
anything already typed by hand. GAMESS inputs are not read: `MWORDS` is per
compute process and the process count is on the `rungms` command line rather
than in the input, so the preset's figure applies (from 3.22.5; before, `MWORDS`
was booked as the memory of the whole job). From 3.22.5 Psi4's `KiB`, `MiB`,
`GiB` and `TiB` units are understood too.

From 3.24.5 the cores of the input are shared among the **Tasks** instead of being multiplied by them, rounded up where they do not divide evenly. For ORCA on SLURM they go into **Tasks** with one CPU each (`--ntasks=8`), because ORCA's MPI takes its slots from the task count; a **Tasks** value typed by hand is kept.

### Commands, templates and placeholders

`{input}` is the first input file and `{stem}` its name without the
extension. From 3.14.3 `{1}`, `{2}`, ... name the files in the input list in
order (the list shows those numbers), and `{all}` is every file, separated by
spaces. Only braces count, so `${1}` stays the shell's positional parameter.
A number past the end of the list is refused at submit. In a batch each job
has only its own file, `{1}`. **Placeholder help...** in the Template
dropdown shows the full list. The `[input]` spelling and `{basename}` are
retired: a saved preset or API call still using one is refused with the
brace spelling to use instead.

The same program often lives at a different path on each machine. From 3.16.0
saved commands and per-extension defaults can belong to one host or to every
host, and a host's own is used first there: the Template dropdown offers
both (*Save current command for <host>...* and *...for every host...*).
Switching host replaces a command that was filled in automatically, never one
you typed or picked. **Command Templates...** (Settings ▸ Submit, or Hosts)
has a Host filter and **Copy to host...**; removing a host says it removes
that host's own templates and defaults too.

### Submit options

Some sites need arguments on the submit command itself rather than as `#PBS` / `#SBATCH` lines in the script — a billing group, a resource group, a PBS Pro `select`. **Submit options** go between the verb and the script (`qsub <these> moleditpy_run.sh`):

- on the **host** (`Hosts… ▸ Advanced`) for what every job there needs, such as `-W group_list=mygroup`;
- on the **preset** (`New Job… ▸ Resources`) for one kind of job, such as `-l select=1:ncpus={cpus}:mem={memory}` — the same placeholders as the command work here.

The host's come first. They are split the way a shell would split them and every word is quoted, so a `;` is an argument and never a second command. The **Script preview** tab shows the exact submit line. Hosts with no queue ignore submit options.

The scheduler scripts follow each queue's own conventions: PBS runs the script under `bash` whatever the account's login shell, honours the task count for MPI jobs, and accepts molecule names such as `2-butanol` as job names; memory is written in the form each queue accepts (a bare number means bytes to PBS and SGE, and SLURM and SGE refuse `8GB`); Torque's kept-finished `C` entries are resolved from the job's own exit code rather than left at `COMPLETING`.

### GPUs

From 3.21.0 a preset has a **GPUs** field for NVIDIA GPUs. SLURM gets `#SBATCH --gres=gpu:N`, PBS gets `ngpus=N` on its nodes line, the helper queue reserves them (see [the helper queue](#4-the-helper-queue)), and a Job Server 1.10.0 or later reserves them on the server; an older server refuses the request before anything is uploaded. The submit window refuses a request larger than the host's or the server's GPU budget. Leave it at 0 for a CPU-only job. From 3.21.1 a script can ask for GPUs too, with `gpus` in the local API or `moleditpy-job submit --gpus N`, and a Job Server host's status reports its GPU budget and how many are reserved.

### Reusing another job's file

A checkbox — **Use Job Manager relay tag**, exposed in
[ORCA Input Generator Pro](./Plugin-ORCA-Input-Generator-Pro) and
[Gaussian Input Generator Pro](./Plugin-Gaussian-Input-Generator-Pro) directly
— writes a `[prevfile:.ext]` tag into the input in place of a filename: an
ORCA `* xyzfile`, a Gaussian `%oldchk`, anything a program reads by way of a
path. At submit time, Job Manager resolves the tag to the real filename from
whichever job you pick as the source (same host only) and copies the file
across on the host itself — nothing is downloaded here and re-uploaded.
`[prevfile:.res/.xyz]` reaches one directory down, for a result kept inside a
folder of its own (the extension before the slash names the folder, the one
after names the file inside it — `[prevfile:.res]/[prevfile:.xyz]` written as
two separate tags does **not** do the same thing, since each tag then
resolves to its own flat, top-level file rather than a folder and the file
inside it).

The source job need not have finished yet: picking an active job chains the
new submission to start only once it succeeds, and the copy is written
directly into the generated wrapper script — run after whatever already
gates the job's start — so it is only ever attempted once the file actually
exists. From 3.22.5, with a chain or slot limit in force, the new job also waits for the source itself — it joins the source's lane or waits on it directly — and the submission is refused when it can do neither, so a relayed job never reads a file the source is still writing.

### Work that is already on the host

Tick **Work already on the host** and give a directory instead of uploading
anything — `~/runs/mol42` and a command is a whole job. An input file named
in that directory is optional; **Check** confirms it is there before you
commit. The directory is *checked*, never created, and everything the
wrapper writes into it carries the job id, so several jobs can share one
prepared directory without overwriting each other's results.

### Chaining jobs

"Run this after that one" uses each scheduler's own mechanism
(`--dependency=afterok`, `-W depend`, `-hold_jid`), or — where there is no
queue at all — a wrapper that waits for the previous process. Ask for
`afterany` when the jobs are independent of each other's success. From 3.14.3
the "Run after the job already queued on this host" box starts unticked, so
a new job is never silently held behind the last one. A job
stranded behind a failure under a dependency the queue can never satisfy is
shown as `BLOCKED`, not a permanently misleading `PENDING`.

OpenPBS 23.06 can instead automatically delete a dependent whose `afterok`
condition becomes impossible. Its wrapper never starts or writes an exit code,
so Job Manager reports `LOST`; it does not report a successful calculation.

### Starting a small job now

On a host with no queue system, **Force run: start now, ahead of the queue**
in the wizard starts the job the moment it reaches the host — past the job
limit, the core and memory budgets, and every job waiting there. It is for a
quick check that should not sit behind hours of work. A job already waiting
can be started the same way with **Force Run Now** in the job table's
right-click menu. It runs beside what is already running, and the helper
queue counts its cores until it ends. A job chained behind one that has not
finished cannot be forced. On a cluster the scheduler decides the order, so
the option is not offered there.

### Batch drag-and-drop

Drop several input files on the Job Monitor and each opens its own submit
window, so each can have its own command and settings. More than ten files asks
first. Hold **Shift** while dropping to get one window and one job with every
file uploaded to it, for a command that wants more than one input. The likeliest
input goes first, because the first file names the job and fills `{input}`;
**Move up / Move down** changes that. Files dropped on an open submit window join
that job. From 3.23.0 a job being submitted is numbered last in the job list while its files upload, rather than No. 1. To run the same command on many files, add them with **Add files...**
and tick **Submit each file as its own job**.

A drop always copies: the original file stays where it is, even when **Shift** is
held during a drag from the file manager.

Walltime starts empty, which means no time limit. On a Job Server host, Submit
checks the server's total CPU and memory budgets first; a request over either
budget stays in the window with its inputs intact, so it can be adjusted.

-----

## 4. The helper queue

Helper **Priority** ranges from −1000 to 1000 (default 0): higher values run first, with submission order preserved for equal values. Change it with **Set Priority...** or **Details**. **Hold** manually pauses an individual waiting job; **Release** removes that hold while preserving After conditions and priority. Manual holds and After waits display **HELD** with their reasons.

**Wait for previous forced job** serializes Force run jobs. Double-click a waiting job for details; use **Tail File** to follow another output file. Each Host Monitor card lists all running jobs.

A host with no scheduler at all — including this machine — still needs jobs
serialised sensibly. The helper queue dispatches by **physical cores and
memory**, not by a job count: eight single-core jobs run together on an
eight-core box, two 90 GB jobs never share 120 GB, and the rest wait. It
needs nothing installed, holds the queue in plain numbered shell scripts
readable over `ssh`, keeps moving with MoleditPy closed, and exits by itself
once the queue is empty. A slot is released the moment a job writes its exit code, not when its process is finally reaped, so the next job starts at once even in a container whose init never reaps. A chained-lane mode is available too, for hosts
where nothing at all may be left running unattended.

From 3.21.0 NVIDIA GPUs are a third budget beside cores and memory. Set the
host's **GPUs available** under `Hosts…`, or let it be detected. A job that
asks for GPUs waits until that many are free and is pinned to them through
`CUDA_VISIBLE_DEVICES`; a job that asks for none is not pinned at all, and a
forced job shares busy ones. Dispatch stays in priority and submission order:
a job that does not fit — for GPUs as for cores or memory — holds the ones
behind it.

From 3.21.2 a job that asks for **0 CPUs** reserves no cores, as on a Job
Server: it starts even while a calculation holds every core. That suits a job
that only waits, and a GPU job whose work is on the device (0 CPUs, 1 GPU still
waits for its GPU). Before 3.21.2 the helper counted 0 as one core.

On a native Windows host, submitting returns at once even while the queue —
or the job itself — runs for hours. (Before 2.4.0 a Windows submission
waited for the helper's queue, or for the job, to finish.)

The helper's own runner script is named after the plugin's own version
(`moleditpy_runner_v<version>.sh` / `.ps1`), not a content hash — a stale
copy is superseded by uploading a new one under a new name the next time a
job is submitted from a newer plugin version. Old copies are left on the
host rather than deleted: a script that ran a job is worth keeping, and the
queue is readable over plain `ssh` precisely so that is possible.

-----

## 5. Tracking and results

The job table shows queue id, state, what a job is queued behind, elapsed
time, and when it was submitted and last updated — newest submission first by
default, an order that does not shuffle as jobs are polled. A double click
opens the log while a job runs and the result once it has finished. Whether
a job's results open in MoleditPy when they arrive is a tick in the submit
window, kept with the job (from 3.14.4; it was a global setting before), and
they open once, after the download that runs by itself when the job ends.
Downloading a running job's outputs, to look at a log part way through, is a
snapshot: from 3.16.1 it no longer counts as the job's results, so the
finished outputs are still fetched when the job ends. Status survives closing the window, closing the project, and
restarting MoleditPy — tracking resumes by itself at launch. Click a column
header to sort (by the real elapsed seconds and real timestamp, not the
formatted text) and type to filter across every column at once. From 3.13.2 the drop-down
beside the filter box narrows the list by state: All jobs (the default), Running and
waiting, Running, Waiting, Finished, or Failed or cancelled. It uses the state shown in
the State column, so a held job counts as waiting. From 3.24.1 the chosen state filter and
table sort column/order stay intact across closing and reopening the Job Monitor window,
plugin reloads, and process handoffs between MoleditPy and the tray/standalone process
(with no file written to disk), resetting to the defaults when the Job Manager quits
completely. From 3.24.2, taking over a tray process that had the Job Monitor window open
automatically reopens it in MoleditPy, and the Local API port is released before the
instance beacon drops so MoleditPy binds it immediately without waiting.

From 3.24.0, waiting Job Server jobs can change or clear their `After job` dependency
(including `chain_any`) after submission via **Change After Job...** in the context and
**Job** menus, the local API (`POST /api/v1/jobs/{id}/dependency`), or the CLI
(`after <job_id> [after_job] [--chain-any]`). Requires Job Server 1.13.0 or later.

| State | Means |
| :--- | :--- |
| `SUBMITTED` / `PENDING` | queued |
| `RUNNING` / `COMPLETING` | on a node |
| `DONE` | wrapper finished, exit code 0 |
| `FAILED` | wrapper finished, non-zero — the code is shown in the table |
| `CANCELLED` | you cancelled it |
| `LOST` | gone from the queue with no exit code recorded |
| `QUEUED` | chained behind another job that has not finished yet; on a Job Server host, also waiting for a free slot |
| `BLOCKED` | behind a job that failed, under a dependency the queue can never satisfy |

`FAILED (rc=143)` is the signature of a job the scheduler itself killed — 143
is `128 + SIGTERM`, i.e. walltime exceeded, preemption, or a node drain.
`LOST` means the job left the queue without the wrapper writing its exit code
at all — a hard kill, an OOM, a node falling over — and the remote directory
is still listed in the tooltip, with **Download** and **Log** both still
working.

A job can also read `LOST` when it *did* finish: its exit-code file was not
visible yet when the poll looked, which a networked filesystem can do for a
moment. **Re-check State** in the right-click menu asks the host again — the
queue, the exit-code file, and on a helper queue the exit code the helper
recorded itself — and corrects a job found finished, downloading its results
as usual. On a helper queue the routine poll already does that second read
before calling a job `LOST`.

Two MoleditPy windows share one job list, and each keeps its own view of it
in memory. **View ▸ Reload List** (`Ctrl+R`) re-reads the file and says what the other instance
changed — jobs added, removed, or moved on — rather than leaving one window
quietly showing a list that stopped being true. A job that arrives that way is
picked up by the poller immediately, since nothing here had been asking its
host about it.

### Settings, the tray and the task bar

Every standing preference — the poll interval, where results go, the defaults
for new submissions, notifications and chat alerts, the task bar and the tray, the web
monitor, the local API — is in one **Settings…** window, reached from the
monitor's **Tools** menu, the tray menu, or `Extensions ▸ Job Manager`.

While anything is tracked, a **tray icon** shows the list's state at a glance:
green while jobs run, amber while they wait, red for a failure you have not
looked at yet. Its right-click menu opens the monitor, starts a new job,
refreshes, lists the active jobs (pick one to jump to it), opens Settings and
quits MoleditPy. On Windows the monitor's task bar button carries a progress
bar for the current batch, and the button flashes when a job ends.

**Keep the Job Manager running after MoleditPy closes** (Settings ▸ Desktop,
off by default) lets MoleditPy quit for real while the Job Manager carries on
alone in the tray — polling, notifying, downloading and serving the web monitor.
Opening MoleditPy again takes the jobs back. By default this applies only when
the Job Manager was opened in that session; taking it back from the tray
counts as opening it, and from 3.16.2 that survives updating the plugin from
the Plugin Installer during the session.

### Notifications

A counter appears in MoleditPy's own status bar while anything is running,
queued or blocked, and opens the monitor when clicked; nothing is shown, and
nothing is polled, when there are no jobs. Each host can override the poll interval (see *Shared login nodes* above). A desktop notification names the
job and host when one finishes, fails, or vanishes from the queue — on by
default, one checkbox away from off.

### Chat alerts

A desktop notification reaches whoever is sitting at this machine, and an
overnight calculation ends when nobody is. **Chat alerts...** takes a webhook
URL and posts the same sentence to Slack, Discord, Teams, or anything else
that accepts a JSON POST — which is what puts it on a phone.

Nothing is installed for it (it uses `urllib`), and nothing leaves the machine
until you paste a URL in. The payload key is chosen from the URL, because the
services disagree and are unforgiving: Discord reads `content` and rejects a
body carrying fields it does not know, while Slack and Teams read `text`. Only
`http` and `https` are accepted, so a pasted file path cannot make the plugin
read a local file.

Chat alerts have their own checkbox beside the desktop one, so you can pause
room messages for a week without deleting a URL you would then have to dig out
of your workspace again. Two deliberate asymmetries:

- The tick **cannot be set before a room is configured** — a tick with nothing
  behind it would claim messages are going out when none are, and only a job
  ending would disprove it.
- **Saving a URL does not switch it on.** Sending a job's name and host off
  this machine is a decision to take deliberately. Clearing the URL *does*
  switch it off, there being nothing left to post to.

When a job ends with *Download results automatically* on, outputs are fetched
by themselves — next to the input file by default — and handed to whichever plugin already claims that file type: a
finished ORCA run opens straight in the
[ORCA Result Analyzer](./Plugin-ORCA-Result-Analyzer) with no extra
configuration. Opening a result clears the editor first, so the molecule you
submitted does not stay on the 2D canvas beside a 3D view of what came back;
you are asked about unsaved work exactly as **File > New** would ask.
**Job ▸ Resubmit** opens the submit wizard with the job's host, inputs and
resources already filled in.

A `.txt` result opens in the plugin's own text window instead of MoleditPy,
and **Open in Text Viewer** in the result chooser shows *any* file as text,
whether or not MoleditPy can load it. **Ctrl+F** searches it — Enter or F3 for
the next match, Shift for the one before. The file is read once and closed, so
the window never holds it locked. **Log** uses the text viewer.
**Details** opens the job record, files and folders, and queue settings.

A file's Text Viewer is read only until **File > Edit Mode** (Ctrl+E) is on, and
outside it **Ctrl+S** is Save As, so a stray key press cannot overwrite a result.
In Edit Mode **Ctrl+S** overwrites the file and the bottom row shows **Save**,
**Save As** and **Close**. Closing, reloading or leaving Edit Mode with unsaved
changes asks first, and so does overwriting a file something else has changed. A
file keeps its encoding, byte order mark and line endings unless you choose others
in the **File** menu, and **Reopen with Encoding** reads it again as another. A file
over 5 MB shows only its end and cannot be edited. The window also has **New**,
**Open**, **Print**, **Replace**, **Go to Line**, line numbers and zoom.

-----

## 6. Submitting from other programs

### From an input generator

[ORCA Input Generator Pro](./Plugin-ORCA-Input-Generator-Pro),
[Gaussian Input Generator Pro](./Plugin-Gaussian-Input-Generator-Pro) and the
MOPAC, NWChem, Psi4, PySCF, CP2K, Quantum ESPRESSO and VASP input generators
show a **Submit to Cluster...** button beside Save once this plugin is
installed — without it, the button does not appear at all. It saves the
input and hands it here, prefilled, with no file picker and no retyping the
job name. Work arriving that way has no host in mind — the file was saved
wherever you pointed the save dialog — so the wizard opens on a host that has
an **equal path** configured where you have one, that being the machine whose
results need no downloading. Pick a host yourself and it stays picked. Any
other plugin can do the same through
`job_manager.submit_file(paths, name="")`, a public API found via the host's
plugin list.

### From a script, over the local API

A program that is not a MoleditPy plugin — a script, a pipeline, another
application — can submit jobs, watch them and collect results through a small
HTTP API the plugin serves on `127.0.0.1`.

It is **off until you switch it on**, under `Extensions ▸ Job Manager ▸ Local
API...`. Nothing listens, and no token is even written to disk, on a machine
where the plugin is merely installed. Ticking the box shows the URL and the
token a client needs, and starts the API again at every launch until you
untick it. In the standalone Job Manager the switch is under
**Settings... ▸ Local API...**; from 3.4.0 the standalone app and its tray
process resume the API at launch just as the plugin does.

With several MoleditPy windows open, they share one API: if another running
instance is already serving it, this one does not start a second listener and
the dialog says so. Reloading the plugins closes the API the previous load was
serving before the new one starts. A file left behind by a crashed instance is ignored.

```bash
python -m job_manager.api_client submit h2o.inp \
    --host mycluster \
    --command "/opt/orca/orca {input} > {stem}.out" --cpus 8 --memory 16GB

python -m job_manager.api_client wait <job id> --download
```

Several files can go up with one job, and they keep the order they are listed in: `{1}`, `{2}`, ... name them in that order, `{input}` is the first and `{all}` is every one of them, on SSH, helper and Job Server hosts alike (`files=[...]` in `JobManagerClient.submit`). From 3.23.0 `GET /ping` states this in `files_order` and `command_placeholders`, and `moleditpy-job submit --help` shows a multi-file example:

```bash
python -m job_manager.api_client submit opt.inp guess.gbw \
    --host mycluster --command "prog {1} --restart {2}"
```

From 3.17.0 the same commands run however Job Manager was installed:

| Installed as | Run |
|---|---|
| Plugin from the registry, MoleditPy 5.3+ | `moleditpy -r job_manager submit ...` |
| `pip install moleditpy-job-manager` | `moleditpy-job submit ...` |
| A copy of the `job_manager` folder | `python -m job_manager.api_client submit ...` |

The plugin installed from the registry has no `moleditpy-job` launcher, so
`moleditpy -r job_manager` now takes the commands itself. Given a command
(`submit`, `wait`, `download`, `hosts`, ...) it opens no window and does not
bring a running one to the front; without one it opens the Job Monitor as
before. The command asks the Job Manager that is already running, so a
submission appears in its Job Monitor straight away, exactly as one made from
**Submit Job...**. Exit status: 0 on success, 1 for an API error, 2 when a
waited-for job ends other than DONE. `moleditpy -r job_manager --help` lists the
commands, and `COMMAND --help` describes one.

```python
from job_manager.api_client import JobManagerClient

client = JobManagerClient()          # finds the running MoleditPy itself
job = client.submit(host="mycluster", files=["h2o.inp"],
                    command="/opt/orca/orca {input} > {stem}.out")
final = client.wait(job["id"])
```

A submission arriving this way is not a second submission path: it builds the
same preset the wizard builds and hands it to the same code, so it is polled,
chained, downloaded and announced exactly like one you typed in — and it
appears in the job table beside the others. The client is standard library
only and imports nothing else from the plugin, so it can be copied next to
whatever program needs it. Routes cover submitting, listing, cancelling,
downloading, tailing a log and listing a job's remote files, and also:

- **a host's helper queue** — pause, resume or change its limits with
  `POST /hosts/{id}/queue`. Submissions can also copy named files from a directory
  on the same host with `relay_source_dir` and `relay_filenames`;
- **how busy a host is** — cores, load and memory, and on a helper queue what
  is running, what is waiting in the order it will start, and how many jobs are
  ahead of each (`GET /hosts/{id}/status`). From 3.13.1 a Job Server host answers too,
  with the server's CPU, memory and queue (`queue.kind` is `job_server`);
- **files anywhere on the host** — list a directory, a file's size and sha256,
  and download files by path (`/hosts/{id}/files`, `/file`, `/download`);
- **force run** — `"force_run": true` on submit, or `POST /jobs/{id}/force`
  for one already waiting. Hold, release, force and priority also reach Job Server jobs;
  force and priority there need an administrator;
- **re-check** a `LOST` job (`POST /jobs/{id}/recheck`), with what was found.

```bash
python -m job_manager.api_client host-status mybox
python -m job_manager.api_client host-get mybox /scratch/me/run042/mol.out --into .
python -m job_manager.api_client force <job id>
```

A plugin running *inside* MoleditPy should not go out over a socket to reach
the process it is already in: `job_manager.submit_job(request)` is the same
handler, taking the same fields. It submits without opening the wizard, which
is the difference from `submit_file()` above — use that one when a person is
there to choose a host, and this one when nobody is.

**What the token protects, and what it does not.** The socket binds
`127.0.0.1` only and that is not configurable; every request must carry the
token; and a request carrying a web page's `Origin` is refused, so a site
cannot make your browser submit a job on your behalf. But any program running
as you can read the token and then submit to your clusters exactly as you
could — this is a convenience for programs you run, not a sandbox around
them. *New token* invalidates every client using the old one.

The port defaults to 8765, which does not collide with the MCP Server
plugin's 7891; a port already in use by something else is not an error, since the API takes a free one and records it where
clients look. A request may carry `submit_options` (see above), which are applied after the host's own. Every route, every field and the full security model are in
[`docs/API.md`](https://github.com/HiroYokoyama/moleditpy_job_manager/blob/main/docs/API.md).

-----

## 7. Standalone mode

Job Manager and its Host Monitor both run without MoleditPy at all. From 3.3.4
Job Manager is also published on PyPI, so it can be installed without MoleditPy:

```bash
pip install moleditpy-job-manager
moleditpy-job-manager                    # Job Monitor
moleditpy-job-manager --host-monitor     # Host Monitor
```

From the plugin folder or the release zip, `python -m job_manager` (with
`--host-monitor` for the Host Monitor) does the same. The package also installs
`moleditpy-job`, the local-API command-line client under a shorter name.
Standalone uses the same hosts, job list, downloads and notifications as the
plugin; only opening a result in the molecular editor needs MoleditPy. See
[Job Manager without MoleditPy](https://github.com/HiroYokoyama/moleditpy_job_manager/blob/main/docs/STANDALONE.md)
for the optional `ssh` and `job-server` extras.

From 3.14.1, with MoleditPy 5.3.0 or later, the installed plugin also starts
without opening the editor: `moleditpy -r job_manager` opens the Job Monitor,
and `moleditpy -r job_manager -m` the Host Monitor. `moleditpy --list-plugins`
shows which installed plugins can be started this way. `--help` (or `-h`) now
prints the options and exits, instead of opening or raising a window.

A `.bat` wrapping `pythonw -m job_manager` (so no console window stays open)
makes either one a double-click desktop shortcut on Windows. Only one
standalone Job Manager runs at a time: starting another brings the running
one's monitor forward instead. From 3.11.1 this also holds when two start at the same moment: the running process holds an operating-system lock, which is released if it crashes. **Open in MoleditPy** buttons are hidden in the standalone app. From 3.22.4, starting MoleditPy while a standalone monitor is running closes the standalone one, takes over tracking and reopens the monitor inside MoleditPy, as it already did for the background tray process; before, both tracked the same jobs and fought over the local API (8765) and web monitor (8770) ports.

From 3.3.1, instance liveness uses a stdlib loopback responder with a random
per-start token. The registration is written once and removed on exit; there
are no periodic heartbeat writes. Window/stop requests write only when requested.
After upgrading from 3.3.0 or earlier, close all existing Job Manager monitors
and tray processes before restarting. The old file-heartbeat detection has
been removed.

-----

## 8. Where your data lives

`~/.moleditpy/job_manager/` — deliberately outside the plugin folder, since
the Plugin Installer replaces that folder wholesale on update and jobs can
run for days.

| File | Holds |
| :--- | :--- |
| `instances/<pid>.json` | discovery information written once per process; liveness is checked in memory through a loopback socket |
| `settings.json` | host profiles, submit presets, preferences, saved command templates — no password is ever written here |
| `jobs.pmejdb` | new tracked job lists, SQLite; existing legacy lists stay JSON until explicitly converted |
| `archived/jobs_<date>.pmejdb` | lists written by **File ▸ Clear List...** — clearing never deletes |
| `downloads/` | fetched results, one directory per job |
| `api_token` | the local API's shared secret — written on first use only if you switched that API on, and readable only by you |
| `api.json` | where the local API is listening, written while it runs and deleted when it stops; this is how a client finds it |

### SQLite lists, Save As and Convert

Version 3.3.0 uses **`.pmejdb` (SQLite)** for new internal lists and portable
saved/shared lists. **File ▸ Save As...** offers both `.pmejdb` and legacy JSON
`.pmejbs`; both extensions support File Import and drag-and-drop. Settings remain
in `settings.json`. Result contents and host credentials are not embedded in lists.

Existing `.pmejbs` and `jobs.json` remain JSON until **File ▸ Convert to Job
Database...** is chosen. Convert is enabled only for a legacy live list. Close
other windows using that list and finish uploads/downloads first. It verifies the
new DB, archives the original bytes, then switches tracking; an existing target
is never overwritten. Converted default lists remain the default after restart.
Opening/reloading alone never saves or converts a file.

SQLite transactions preserve other local windows' additions, updates and removals.
Use **Reload List** to display another window's changes, and Save As for a shared
snapshot. Completed exports use rollback journaling without WAL sidecars; do not
use synchronization folders as a multi-host live database service.

A folder of results nobody tracked — fetched by hand, copied off a cluster,
or run before this plugin existed — can be rebuilt into a read-only job
record with **File ▸ Rebuild from Folder...**: one entry per directory that holds
outputs, saved beside them. Nothing in a rebuilt list can be submitted,
cancelled or polled, since there is no host behind any of it.

From 3.20.0 every job leaves a record of itself, `.moleditpy_job.json`, in its
directory on the host beside the exit-code sentinel: name, host, queue id,
preset, the command it ran, who submitted it from which machine and folder,
and its note with the note history. It comes back with every download, so a
results folder carries its own history. A Job Server also writes
`.moleditpy_server_job.json` from its database. Several jobs sharing one
directory each get their own record (`.moleditpy_job_<id>.json`).

- **Rebuild from Folder...** reads those records, so a job with one comes back
  whole (name, host, note, outcome) instead of inferred from file names.
- **File ▸ Restore from Host...** asks a host for every record under its job
  root (two levels down) and takes those jobs back into the live list, as
  ordinary jobs that are polled and fetched again: for a lost or cleared list,
  or a second computer. A finished job comes back finished without a
  notification or a download; a job already in the list is not added twice.
  On a Job Server the server's own job list is asked instead.
- **File ▸ Write Job Records...** writes records for jobs submitted before
  3.20.0, from any list shown (the live list, an opened file or an archive),
  into each job's results folder, its directory on the host, or another folder
  the results were moved to. A record already there is extended, not
  replaced.

-----

## 9. Queue and connection scope

Each chained job waits for one predecessor. Specify branching scheduler dependencies in *Extra directives*. The helper queue uses FIFO with core, memory and (from 3.21.0) GPU budgets and supports **Force run**. The local API uses the same machine’s loopback address.

Real-daemon validation passed for SLURM 21.08.5, OpenPBS 23.06.06 and Grid Engine 8.1.9. Verify site-specific behavior on your target cluster and report issues with the scheduler name, version and error text.

-----

### File Browser, SSH Terminal and job numbering

**File Browser** is a built-in modeless window. Double-clicking a non-binary file or choosing **Open in Text Viewer** shows text while keeping the browser open. **Open in MoleditPy** hands the file to the application and closes the browser. Its buttons occupy one row in a wider window. A file Text Viewer also has **Open in MoleditPy**. An accepted handoff passes the original full file to the editor and closes the viewer and its originating File Browser. Cancellation/refusal leaves both windows open. Unsupported extensions are rejected before clearing the editor; plain `.txt` files retain their existing OpenBabel import protection.

Job Server hosts reuse bounded, expiring authentication state in process memory across monitor and file operations, so each poll no longer creates a new session/authentication event. Credentials and TLS trust remain checked, device revocation remains enforced, and bearer tokens are not saved to disk.

**File Browser** beside **SSH Terminal** on the toolbar, and under **Tools**, opens the same window on a host's whole remote root, for what a queue left beside the jobs or a job the list no longer knows. For a Job Server host (from 3.9.4) it shows the folders the server lets you see, read page by page, and downloads selected files or folders without a shell. A folder is read from the host only when you open it, so a root holding many files does not slow the window, and one folder shows at most 50,000 rows. **Refresh** reads the root and the open folders again. Hidden names are not listed. The filter covers the folders opened so far. A small loading window appears when a folder or a file takes more than a moment, and **Cancel** stops waiting. Each open fetches the file again, since it may still be being written, and a file over 100 MiB asks first. Saving an edit made here changes only the local copy, not the file on the host.

The toolbar **SSH Terminal** chooses a host and remembers the last selection. It starts OpenSSH in the system terminal at the normal login home directory. A job's context-menu **SSH Terminal Here** starts at that job's directory. The interactive terminal supports TUI programs without an additional Python terminal library.

**No.** numbers jobs in Submitted order. The default sort is No. descending, with newest submissions first. Both `.pmejdb` and legacy `.pmejbs` store each job's `number`. Legacy JSON records gain v2 numbering when explicitly saved, but remain JSON until Convert is chosen. Reading alone never converts or rewrites a file. The default command for dropped `.sh` files is `bash {input}`.

## Usage notes

Dependent submissions wait for the predecessor to reach the queue. A failed
upload or timeout is reported instead of silently dropping an after-success
dependency. Cancelling one job releases dependents only in the built-in helper
queue; native scheduler dependency conditions remain in effect.

Downloads keep running jobs monitored and preserve status changes that arrive
during a transfer. A failed remote fetch does not return an older cache file as
a fresh result. Reserved wrapper/log/completion filenames are checked before
uploading. Large CPU requests are preserved within Qt's supported integer range;
out-of-range requests are explained before submission. Failed completion reads
and host-usage probes report communication failures, and unrepresentable job
timestamps display a placeholder.

Input paths appear in **File**, **Folder** and **Status** columns. Select rows to view/copy full paths; add files by picker, drag-and-drop or pasted lines. **Move up/down** sets which file supplies the first `{input}`. Rename duplicate upload filenames or submit them separately. Job Details provides **Files and folders** and **Full record and script** tabs.

-----

## 10. See also

- [Official Plugins](./Official-Plugins) — the full plugin catalogue
- [Plugin: ORCA Input Generator Pro](./Plugin-ORCA-Input-Generator-Pro) — gains a **Submit to Cluster...** button and a relay-tag checkbox with this plugin installed
- [Plugin: Gaussian Input Generator Pro](./Plugin-Gaussian-Input-Generator-Pro) — same, for `%oldchk`
- [Plugin: ORCA Result Analyzer](./Plugin-ORCA-Result-Analyzer) — opens a finished ORCA job's output automatically

Additional downloads retain earlier downloaded-file records. Files fetched from the host become local rows in the File Browser and can be reopened as text without downloading again. Refreshing the list keeps the active filter and distinguishes same-named files in different folders. Result downloads also protect the original input files when using Job Server.

Batch resource scanning reads each input separately and checks every job against the host budget before submission. Helper queues reserve tasks × CPUs per task and preserve job state when a queue query fails. Results from an earlier host selection or replaced job list are ignored. Archived/reconstructed details are read-only, and cancelling or failing to open a result keeps the File Browser open. OpenSSH transfers distinguish legacy SCP quoting from the SFTP default in OpenSSH 9+, while Paramiko drains both output streams and resolves Windows home paths through SFTP. Web job states refresh without requiring host usage sampling, and Tailscale name lookup runs in the background.

-----

Version 3.2.0 fixes legacy SCP downloads from directories containing spaces and formats PBS/SGE scheduled starts on the submission host, including target-date timezone rules. A separate [real-scheduler validation workflow](https://github.com/HiroYokoyama/moleditpy_job_manager/blob/main/tests/real_schedulers/README.md) exercises disposable SLURM, OpenPBS and Grid Engine daemons over real SSH with synthetic jobs. It is **manual only**, with a retained dispatch script; routine push, PR and release events do not start it. Single-node results do not certify every Torque/commercial UGE version, MPI/GPU setup or site policy.

From 3.22.0, **Hosts... → Export...** and **Import...** share host profiles (and optional bundled presets) as `.pmejhst` JSON files. Local-only paths and auth material (`key_path`, `equal_path`, `server_id`, `server_key_path`, `server_ca_file`) are stripped on export and ignored on import. Any string field can include `{{ASK}}`, `{{ASK:Label}}`, or `{{ASK:Label|default}}` placeholders so the importer is prompted once per label in a single dialog, while blank fields stay blank without prompting. From 3.22.5 a shared host file cannot run commands on the importing computer: ssh options that run or load something locally, and a jump host starting with `-`, are refused, and a host with login commands or a local or WSL backend is listed for confirmation and imported switched off.

*This page documents **Job Manager v3.24.6**, and was last updated on 2026-12-24. See [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) for the current version.*
