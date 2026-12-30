---
name: offload-to-hetzner
argument-hint: "<what to run off the Mac>"
description: >
  Offload heavy builds, Docker work, test suites and parallel experiments from the local Mac to short-lived
  Hetzner Cloud servers with the `offload` wrapper (create, push, exec --detach, wait, get, rm, clean). Use when a
  task would need several GB of RAM or most CPU cores (Docker, VMs, test matrices, big builds, indexing), when
  several agents compete for one machine, or when a suite should be sharded across machines. A Hetzner alternative
  to Vercel's offload-to-sandbox: every server gets its own SSH key, labels, an expiry and a watchdog, and a cx53
  (16 cores, 32 GB) costs about 0.05 EUR per hour.
metadata:
  version: "1.5.2"
  homepage: https://github.com/pipamann/offload-to-hetzner
---

# Offloading work to a Hetzner Cloud server

Heavy work goes to a server that exists only for the task: create it, push the code, run the job detached, fetch
the results, delete it. One wrapper does all of it: the file `offload` in this skill's folder (the folder this
SKILL.md is in; Claude Code shows it as the skill's base directory). Set it once per shell:

```bash
O=<this skill's folder>/offload
```

`$O --help` lists every subcommand. It needs macOS, Python 3.11+, the `hcloud` CLI (`brew install hcloud`) and a
Hetzner Cloud API token with read & write access. The token is found in this order: the variable `$HCLOUD_TOKEN`
(or the one named in `$OFFLOAD_TOKEN_VAR`), the same name in the dotenv files listed in `$OFFLOAD_SECRET_FILES`
(colon-separated), then hcloud's active context (`hcloud context create <name>`). It only ever travels as an
environment variable.

Before creating a server, propose it to the user in one line with type, expected time and cost, for example: "Test
matrix on a cx53 (16 cores, 32 GB), about 1 h, about 0.05 EUR." Servers cost money until they are deleted.

## When to offload, and what stays local

Offload: Docker builds and stacks, VMs, test matrices and full suites, long builds and anything that needs Linux,
indexing, anything that fills RAM or disk, and several independent tasks at once (one server each).

Keep local: editing, git, quick focused tests, lint and type checks, orchestration, macOS-only tools, anything
interactive, and secrets (next section).

## What may go to the server

Secrets and credentials stay local. Customer data may be uploaded to Hetzner Cloud when covered by a Data Processing
Agreement (AVV/DPA, default locations are EU: `fsn1`, `nbg1`, `hel1`); delete the server once the task is done.

Every upload (`push`, `put`, a `--setup` script) and every command line passes a scan first, and nothing is sent
when it finds something. Uploads are packed on the Mac from exactly the bytes the scan read, so a file another agent
changes in the meantime cannot slip through. The scan looks at contents, file and folder names, and link targets for:

- the values of all environment variables with secret-like names (`*TOKEN*`, `*KEY*`, `*SECRET*`, `*PASS*` ...,
  from 8 characters, numbers included), every assignment in the files of `$OFFLOAD_SECRET_FILES`, and the
  project's own `.env*` files (in the folder, the current folder, and up to three levels below the git root);
- common token formats (private key blocks, GitHub, GitLab, Slack, AWS, Stripe live, Google, `sk-` API keys);
- file names that suggest credentials (`.env.production`, `*.pem`, `*.key`, `id_ed25519`, `credentials.json`,
  `*.tfstate` ...).

The scan prints the file and the variable name, never the value. It scans plain files and `.gz`/`.tgz` streams; it
cannot see secrets that are neither known locally nor in a known format, or secrets inside other compressed binary
formats (such as custom-format `.dump` or `.zip`). Data and database files (`*.sql`, `*.db`, etc.) are no longer
blocked by extension.
For a false positive, check the file, then pass `--allow <path or glob>` (repeatable).

Commands, `--cwd` and remote paths are scanned too, because your shell expands `"$VAR"` before `offload` sees it.
Write remote commands in single quotes. `put` of a symlink and a `--setup` symlink are scanned and sent as their
target; inside `push` and folder `put`, links travel as links and their targets stay home.

## Encryption

Every server keeps its data folders (`/root`, `/home`, `/srv`, `/opt`, `/mnt`, `/data`, `/tmp` and `/var`, so Docker and
databases too) in an encrypted container on its disk. The random key exists only in the server's memory and is gone with
the server, so nothing readable is left on Hetzner's disks. `create` checks every folder and deletes the server if one is
not encrypted. There is nothing to switch on.

- **Put data only into these folders.** `/usr`, `/etc` and other top-level folders such as `/workspace` are on the plain
  part of the disk. `put` prints a warning for them; `exec` cannot.
- **A reboot loses all data**, because the key is gone. The server comes back with empty folders; delete it and create a
  new one. Do not run jobs that reboot the server.
- It protects the disk, not the running server: whoever is root there reads everything.
- Hetzner volumes you attach yourself are not encrypted, and neither are base snapshots. Put toolchains into a base,
  never data. What a base holds in these folders (Docker images, say) is copied into the container at boot and needs the
  space twice.
- 10 GB of the disk stay outside the container for packages: a cx23 has 25 GB for data, a cx43 131 GB. Bigger toolchains
  belong under `/opt`; once the plain part is full, writes to the data folders fail with I/O errors.
- Speed compared with the plain disk of the same server (cx23, cx43, cax11): large files are written 20 to 40 % and read
  40 to 60 % slower (still 280 to 930 MB/s), unpacking 31,000 small files takes the same time, reading them back uncached
  1.5 to 1.7 times as long, compiling Redis the same time. Table in the README.

## Typical session

Once per Mac: `$O sweeper install` (see "Lifetime, safety net and cleanup").

```bash
$O create parser-tests --type cx53 --setup docker   # ~1 min plain, ~3 min with Docker; prints IP, price, expiry
$O push parser-tests .                              # -> /root/work/<folder name>
$O exec parser-tests --detach suite --cwd /root/work/myrepo -- 'mkdir -p /root/results && make test > /root/results/test.txt'
$O wait parser-tests suite                          # in Claude Code: run_in_background, don't poll
$O get parser-tests /root/results ./offload-results
$O rm parser-tests                                  # deletes server and key, checks both lists, prints the cost
```

Task names are 1-40 lowercase letters, digits and dashes; the server is called `offload-<task>`. Name tasks by
owner and purpose so parallel agents never collide, and never use another agent's server.

## Sizing and prices

Hetzner bills every started hour, even for a five-minute server, and keeps billing a server that is powered off
until it is deleted. `$O types` prints the live price of every type on sale at its cheapest EU location. Prices on
2026-11-11, without VAT (Helsinki has been 15 % cheaper for the ccx and cpx lines since 2026-11-10):

| Type | Cores | RAM | EUR/h | Use |
|---|---|---|---|---|
| cx23 | 2 shared | 4 GB | 0.0088 | smoke tests, tiny jobs |
| cx33 | 4 shared | 8 GB | 0.0136 | one container stack |
| cx43 | 8 shared | 16 GB | 0.0256 | mid-size builds |
| cx53 | 16 shared | 32 GB | 0.0473 | **default**: most cores per euro, for builds, suites and Docker |
| ccx33 | 8 dedicated | 32 GB | 0.1883 in hel1 (0.2219 in fsn1/nbg1) | steady timing (benchmarks, timing-sensitive tests) |
| ccx43 | 16 dedicated | 64 GB | 0.3758 in hel1 (0.4423 in fsn1/nbg1) | steady timing with lots of RAM |
| cax41 | 16 Arm | 32 GB | 0.0657 | only for Arm builds |

- Shared cores can be slowed by neighbours; dedicated cores are not. For throughput, cx53 beats ccx33 at a fifth of
  the price. Pick ccx33 only when timings must be comparable between runs, and compare timings on the same server.
- Hetzner limits (shared vCPUs, dedicated vCPUs, primary IPs, servers) are per customer account and count across all
  its projects. New accounts start low, for example 8 dedicated vCPUs. When Hetzner refuses a server because of a
  limit, `create` says so; ask the user to request more in the Hetzner Console (Limits, "Request limit increase").
- Offload servers get an IPv4 address only (`--without-ipv6`), so each one uses one primary IP instead of two. SSH,
  apt, GitHub, Docker Hub, PyPI and npm all work over IPv4.
- Without `--location`, `create` takes the cheapest of fsn1, nbg1 and hel1 for the type (equal prices in that order;
  `OFFLOAD_LOCATIONS` changes the list), and tries the next one when the type is sold out. Helsinki adds about 20 ms
  to SSH round trips from Central Europe, which does not matter for builds.
- Memory: a build killed with exit status 137 was usually killed by the out-of-memory killer. Take a type with
  more RAM or lower the build's parallelism instead of retrying.

## Moving files

- `push <task> [<local-dir>] [<remote-dir>]` sends what `git ls-files --cached --others --exclude-standard` lists,
  so ignored files such as `.env`, `node_modules` and build output stay home. A staged file is enough; no commit is
  needed. On the server, the new tree replaces the old one and keeps `node_modules` and `.venv` folders from it (up
  to four levels deep; change the list with `OFFLOAD_KEEP`), so dependencies are not reinstalled after every push.
  **Everything else in the old tree is deleted**, including results written there: write results outside the pushed
  folder (for example `/root/results`), or `get` them before the next push. The remote folder must sit below
  `/root`, `/srv`, `/opt`, `/tmp`, `/mnt` or `/home/<user>`, with no symlink on the way; the default is
  `/root/work/<local folder name>` (spaces and other characters become dashes). Submodules are not pushed. Push
  after each change; it takes seconds. If a push fails midway, push again.
- `put <task> <local-file> <remote-file>` copies one file and keeps its mode; `put <task> <local-dir> <remote-dir>`
  copies a folder's files (ignored ones included) into the remote folder.
- `get <task> <remote-path> <local-path>`: a remote folder fills the local folder when that is new or empty;
  when it already holds files, the result goes into a subfolder of the remote name (like `cp -r`), and if that
  exists too, `get` refuses. A remote file goes to the local path, or into it when that is a folder, and never
  replaces an existing file. `--merge` merges into an existing folder and replaces same-named files; use it only
  for a results folder. `get` never writes into the home folder itself, the folders above it, or a `Library` or
  `Applications` folder. The server ran foreign code, so `get` treats everything it sends as untrusted: only plain files and folders below the
  requested name come back, never links or device files; it never writes through a symlink at or below the local
  path; it refuses `.git` in any spelling, git's control files (`.gitattributes`, `.gitmodules`, `.lfsconfig`,
  `HEAD`, `commondir`, `gitdir`) and anything that would plant or complete a git repository; it refuses other
  hidden files unless you pass `--hidden`; it removes execute bits; and it stops above 20 GB
  (`OFFLOAD_GET_MAX_GB`) or 200,000 entries. Without `--merge`, the result is copied beside the destination and
  put in place in one step, so a failed or parallel `get` never leaves a half-filled folder. Have the job write compact results (a summary, a JSON report, the failing test names)
  and fetch those, not gigabytes of logs.
- Build platform-specific artifacts on the server; never copy macOS binaries there.

## Running commands

- `exec <task> [--cwd <dir>] -- '<command>'` runs now and exits with the remote exit status. Everything after
  `--` is the command; pass it as one single-quoted string so your local shell expands nothing (zsh, for one,
  fails on globs that match no local file). If `--cwd` does not exist, nothing runs. Exit 255 usually means SSH
  failed, in which case the command may or may not have run; a command that itself exits 255 looks the same.
- For anything longer than a few minutes: `exec <task> --detach <job> [--cwd <dir>] -- '<command>'`. The job runs
  under `setsid` on the server and keeps going when SSH drops or the Mac sleeps. Output goes to
  `/root/offload-jobs/<job>.log`, the exit status to `<job>.exit`.
- `wait <task> <job> [--timeout 3h]` polls every 15 seconds, survives dropped connections, prints a progress line
  every 5 minutes and the last 30 log lines at the end, and exits with the job's status. It stops before the server
  expires (15 minutes before, or a quarter of a short lifetime; exit 124), so `get` still has time. In Claude Code,
  run it with `run_in_background: true`.
- `logs <task> <job> [-n 40] [-f]` shows the log; `-f` follows it until the job ends.
- Multi-line work is easier as a script: write it locally, `put` it, and run it. Easier to quote, review and rerun.
- `ssh-args <task>` prints the SSH command line for the task's server as a JSON array (strict host key, the task's
  own key, root), for a tool that drives the server itself, such as one streaming files or stdin over SSH. What
  goes through it skips the upload and command-line scan, so that tool decides what may leave the Mac. It needs no
  cloud token, and it does not hold the task while that tool works: do not `rm` or `clean` the task meanwhile.

## Base snapshot (optional)

`create --setup docker` installs Docker, compose, buildx, git, build-essential, python3 and jq on a fresh Ubuntu
24.04 (about 2 minutes). `--setup <file>` runs your own script instead (it is scanned first; start it with
`set -e`). When many servers need the same toolchain, install it once into a snapshot:

```bash
$O base create docker                            # builder on cx23, default setup "docker", then snapshot, builder deleted
$O base create node22 --setup ./setup-node22.sh  # your own toolchain
$O create shard-1 --type cx53 --from node22      # starts in ~1 min with everything installed
$O base ls                                       # size and monthly cost
$O base rm node22
```

- Snapshots are billed while they exist: 0.0143 EUR per GB and month on the compressed size. The default Docker
  base measured 1.2 GB (about 0.02 EUR a month); `base create` took 2 minutes and a server from it was ready in
  45 seconds. A new `base create` with the same name deletes the older snapshots of that name.
- A snapshot carries the packages of the day it was made, without later security updates. Rebuild it when the
  toolchain changes and at least monthly, and delete bases nobody uses.
- A snapshot only fits types with the same architecture and at least its disk size: a base built on cx23 (x86,
  40 GB) fits every x86 type except cpx02.

## Lifetime, safety net and cleanup

Hetzner has no automatic expiry, so `offload` brings its own, in three layers:

- `--ttl` (default `4h`, between `10m` and `24h`) is the server's lifetime. Set it for the whole task: at expiry the
  watchdog deletes server and key, running jobs included. It is also written into the `offload-expires` label.
- **Watchdog:** a process on this Mac, started before anything is created at Hetzner (`create` refuses to go on if
  it did not start). It checks the wall clock every 30 seconds, so a Mac that slept past the expiry deletes within
  a minute of waking, keeps retrying until both lists are empty (for up to 48 hours after the expiry), and holds a
  `caffeinate -i` assertion so the Mac does not idle-sleep while a server bills (closing the lid on battery still
  sleeps it). Log: `<state>/<task>/watchdog.log`; `<state>` is `~/.local/state/offload-to-hetzner` unless
  `OFFLOAD_STATE_DIR` says otherwise.
- **Sweeper:** a reboot (an overnight macOS update, say) or a crash kills the watchdog. The sweeper covers that: a
  launchd job that runs `offload sweep` at login and at :00, :15, :30 and :45. It deletes servers more than 2
  minutes past their expiry, orphaned keys and stale local state, so a server whose watchdog died is gone at most
  about 17 minutes after its expiry. A tick missed while the Mac slept runs right after waking. `offload sweeper
  install` writes the job for this Mac (its Python, its `hcloud`, the names of `OFFLOAD_TOKEN_VAR` and
  `OFFLOAD_SECRET_FILES`, never the token), copies the script to `<state>/bin/offload` so plugin updates cannot
  break it, waits for the first run and fails loudly if that run fails. launchd does not see your shell's
  variables, so the token must be in a file of `OFFLOAD_SECRET_FILES` or in an hcloud context. It logs one line per
  run to `<state>/sweeper.log` and shows a macOS notification when it had to delete a server or keeps failing.
  `offload sweeper status|uninstall` checks or removes it; `create` warns when it is missing. A reinstall that fails
  keeps the previous job running. When the token comes from an hcloud context, the job keeps that context, so
  switching contexts later does not move it to another project; an expired server in a project it cannot reach is
  reported as a failure (with a notification), never as "nothing to do". The job uses the Python that installed it,
  or any Python 3.11+ on its PATH, and refreshes its copy of the script whenever a newer version runs.
- **Remaining gap:** while the Mac sleeps, is shut down or is offline, nothing deletes anything, so a forgotten
  server bills until the Mac is back (a ccx33 costs about 5 EUR a day). `rm` at the end of every task stays
  mandatory.
- If `create` or its setup fails, server and key are deleted right away. If Hetzner did not answer the create call
  in time, the server may exist anyway: then the watchdog stays and deletes it at the expiry.
- `rm <task>...` deletes server and key, checks that neither is listed any more, and only then stops the watchdog;
  if deleting fails, the watchdog stays as the fallback, the other tasks are still removed, and `rm` exits 1. A
  task whose server the current token cannot see because it lives in another project is refused rather than
  forgotten; `rm --forget <task>` drops its local key, state and watchdog without asking Hetzner, for a server you
  know is gone.
- `ls` shows every offload server in the project with owner, expiry, cost so far, and whether its key is here.
- `costs` shows how many servers this Mac deleted in the last 30 days, what they cost (IPv4 included, without VAT), the
  share of types with 8 or more cores, and the price of Hetzner's cheapest dedicated server with at least 8 cores and
  64 GB RAM, read live from hetzner.com. Every deletion adds a line to `<state>/costs.jsonl`, whether `rm`, the
  watchdog or the sweeper did it. When the 30 days cost more than that server, `rm` adds a line saying so: pass it on
  to the user.
- `clean` removes servers past their expiry, keys without a server, and local state of vanished servers; it skips
  tasks another command is working on (push, put, get, exec, wait and logs hold their task while they run, so `rm`
  and `clean` never pull a server out from under them; stop a background `wait` before `rm`), so it is safe at any
  time. `clean --mine` removes every server of this
  session (owner `cc-<session id>` in Claude Code, else `$OFFLOAD_OWNER`, else your login name), `clean --owner
  <owner>` those of another owner, `clean --all` every offload server; use `--all` only when no other agent is
  working.
- `clean`, `rm` and the safety net delete only servers labelled `managed-by=offload-to-hetzner`, never other
  servers in the same project. Snapshots are never removed by `clean`.
- **Servers made without offload** (a test instance that must outlive 24 h, needs open ports or other access) are
  outside offload's lifetime, so ask the user before creating one (purpose, server type, cost per day, last day
  needed) and again before moving its date. Create them with the label `delete-after=YYYY-MM-DD`, the last day
  they are needed (`hcloud server create ... --label delete-after=2026-12-18`; to extend:
  `hcloud server add-label --overwrite <name>
  delete-after=<date>`). From the day after, the sweeper shows a macOS notification naming each such server (at once,
  then at most every 6 hours) and `create` prints a warning, until the server is deleted or the label moved. Neither
  deletes it: ask the user. A server without the label gets no reminder. The sweeper checks its own token's project;
  `OFFLOAD_REMIND_PROJECTS` lists further projects it checks too, read only, each as an hcloud context or the name of
  a token variable defined in a file of `OFFLOAD_SECRET_FILES`. Run `offload sweeper install` again after changing it.
- Confirm at the end that `hcloud server list` and `hcloud ssh-key list` show no `offload-` entries.

## Parallel work

One server per task or shard: `$O create shard-1 ...`, `$O create shard-2 ...`, each with its own push, detached job
and `wait` (in the background), then `get` and `rm` each. Budget and the account limits, not the API, set the
number: every server bills at least one hour.

To separate your failures from existing ones, rerun the failing tests against an untouched checkout of the main
branch on the same server.

## Network and access

- Each server has its own ed25519 key in `<state>/<task>/`, deleted with the server. Only the Mac that ran `create`
  can reach it; other agents on the same Mac can use the same task name.
- The shared firewall `offload-ssh-only` (free, kept between runs) lets in only SSH and ping, so ports published
  by Docker are not reachable from the internet. Outbound traffic is open. `create` checks that an existing
  firewall of that name carries offload's label and exactly these rules, and refuses otherwise.
- The server's SSH host key is made on the Mac and installed by cloud-init, so SSH checks it strictly from the
  first connection on (no trust-on-first-use window). SSH ignores `~/.ssh/config` (`-F /dev/null`) and keeps a
  known_hosts file per server. The host key is part of the server's user-data at Hetzner for the server's lifetime;
  it protects only that throwaway server.

## Settings

| Variable | Default | Meaning |
|---|---|---|
| `OFFLOAD_TOKEN_VAR` | `HCLOUD_TOKEN` | name of the variable that holds the Hetzner token |
| `OFFLOAD_SECRET_FILES` | (none) | colon-separated dotenv files: their values are blocked from uploads, and the token is looked up there |
| `OFFLOAD_REMIND_PROJECTS` | (none) | further projects (hcloud contexts or token variable names) the sweeper checks for servers past their `delete-after` date |
| `OFFLOAD_STATE_DIR` | `~/.local/state/offload-to-hetzner` | keys, logs, costs, watchdog and sweeper state |
| `OFFLOAD_TYPE` | `cx53` | default server type for `create` |
| `OFFLOAD_LOCATIONS` | `fsn1 nbg1 hel1` | locations `create` may use, cheapest first |
| `OFFLOAD_KEEP` | `node_modules .venv` | folders `push` keeps on the server |
| `OFFLOAD_GET_MAX_GB` | `20` | size limit for `get` |
| `OFFLOAD_OWNER` | session or login name | owner label, used by `clean --mine` |
