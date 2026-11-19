---
name: cluster
description: Run computations on the KIT math cluster (pde nodes, pde-fs), on ianm-chil, or on uc3 (bwUniCluster, Slurm) without a hardware-key touch per command. Opens one long-lived SSH session per cluster that Joseph authenticates once, then runs commands, submits jobs and copies files through it. Use whenever asked to run, launch, submit, check, or fetch something "on the cluster", "on pde10" or any other pde node, "on ianm-chil", "on uc3" or "on the unicluster", or when a computation is too large for the laptop.
---

# Cluster

Joseph's SSH keys are hardware-backed and need a physical touch per authentication, so a plain `ssh pde10` or `ssh uc3` from an agent hangs. Never call `ssh`, `scp` or `rsync` against a cluster directly — go through `./cluster` (in this skill directory; not on `PATH`, invoke it by path).

It keeps one multiplexed SSH session per cluster; one touch covers everything on that cluster for the life of the session.

| | `pde` (math cluster) | `uc3` (bwUniCluster) |
|---|---|---|
| Session goes to | `pde-fs`, the file server | the uc3 login node |
| Compute | directly on a node `pdeNN` or on `ianm-chil`, reached through `pde-fs` | Slurm jobs submitted from the login node |
| Hosts for `run` | `pdeNN`, `ianm-chil`, `pde-fs` | `uc3` |
| Files and git | `pde-fs:` (or `pdeNN:`); `ianm-chil:` for ianm-chil | `uc3:` |

The two clusters share nothing — separate accounts, homes and software. `ianm-chil` is an institute machine outside the math cluster: it rides on the `pde` session, but has its own home directory, so files for it go to `ianm-chil:`, never via `pde-fs:`. If Joseph says "the cluster" without naming one and the context does not settle it, ask which.

## Opening a session

1. `./cluster status` — if the session for the cluster you need is open, use it and skip the rest.
2. Otherwise choose a duration from the task: `8h` by default, longer (up to `24h`) only when a job will need checking on over that span. The duration is an **idle** timeout — the session closes that long after its last use, and also dies if the laptop suspends or loses the network.
3. **Tell Joseph before running it**: which cluster, that the key is about to blink, and the duration chosen. The touch is his consent to that duration.
4. `./cluster up pde 8h` or `./cluster up uc3 8h` — blocks until he touches.

Both clusters need only the touch — no one-time password or PIN. `up uc3` prints `notify_start: exec(/usr/lib/ssh/ssh-askpass): No such file or directory`; that is ssh failing to pop up a touch reminder and is harmless.

If a later command reports `no session`, the session has expired: say so and repeat from step 2. Run `./cluster down` when Joseph asks, not on your own initiative at the end of a task — he may want the session for the next one.

## Running things

```bash
./cluster run pde10 'cd ~/proj && make -j16'      # one command string
./cluster run uc3 <<'EOF'                         # or a bash script on stdin
cd ~/proj
sbatch job.sh
EOF
```

Pass the command as **one** quoted string. A command lives only as long as its `run` call — anything that should outlive it goes through `launch` (pde) or `sbatch` (uc3). The remote shell is not a login shell: `~/bin` is not on its `PATH`, so look there (`ls ~/bin`) before concluding a tool is missing.

## Files, git and other tools

```bash
./cluster rsync -a ./ pde-fs:proj/                 # honours ./.gitignore
./cluster rsync -a pde-fs:proj/output/run1/ output/run1/
./cluster git push pde-fs:proj wip                 # any git command; remotes as HOST:PATH
./cluster ssh pde10 'nvidia-smi'                   # ssh's own calling convention
```

- `cluster ssh [SSH-OPTIONS] HOST [CMD]` is the transport everything else is built on: it reaches a bastion on its session and a node by one more ssh tunnelled through the pde-fs session. Hand `"/path/to/cluster ssh"` to any tool that takes an ssh command (`rsync -e`, `GIT_SSH_COMMAND`, `scp -S`); ssh options such as `-L` for a port forward to a node go before the host.
- `cluster rsync` leaves out `.git` and everything git ignores (`--exclude=.git --filter=':- .gitignore'`, so the `.gitignore` files of subdirectories and submodules count too) for every local directory argument `DIR` that has a `.gitignore`: a repository needs no second ignore file. Only the `.gitignore` files in the tree are read, not a global git ignore file or `.git/info/exclude`. A `DIR/.clusterignore`, if there is one, is used instead (`--exclude-from`), for a directory whose copy on the cluster should differ from what git tracks. Pulling a results directory back is not affected, since that directory has neither file.
- `cluster git` runs git with that transport. A working copy on the cluster that should take pushes into its checked-out branch needs `git config receive.denyCurrentBranch updateInstead` there; such a push is refused while that checkout has local changes, so do not edit tracked files on the cluster by hand.
- The home directory of the math cluster is shared, so `pde-fs:` is the usual address for files; `pdeNN:` is for a node's own disks. `ianm-chil` is not part of that share: address it as `ianm-chil:`.

## Long jobs: launch, then wait

```bash
./cluster launch pde10 'cd ~/proj && ./solve --n 4000'   # or a script on stdin
# → pde10 2987863 /home2/…/.cluster-jobs/pde10-2987863.log
./cluster wait pde10 2987863          # blocks until that PID is gone
./cluster wait uc3 31415926 2h        # Slurm job ID; give up after 2h
```

- `launch` (pde nodes and `ianm-chil` only) starts the command detached and returns at once with the handle `HOST PID LOG`. Report it to Joseph. Stdout and stderr go to `LOG`, the exit status to the `.exit` file next to it; both are in the shared home, readable from any node (on `ianm-chil`, in its own home). The job starts in `~`, so `cd` first.
- `wait` blocks until the job ends, so call it with `run_in_background: true` and carry on — the notification arrives when the job does. On pde it prints `exited N` and exits with the job's status; on uc3 it prints the `sacct` line (exit 0 whatever the job's state — read `State`). With a `TIMEOUT` (`30m`, `2h`) it exits 124 if the job is still going.
- If `wait` ends with neither an `exited`/`gone` line nor `sacct` output, the session dropped (suspend, network) and the job is probably still running: reopen the session and `wait` again.
- `wait` takes any PID on a node, not just launched ones; for those it can only say the process is gone, not how it exited.
- Peek at progress with `./cluster run pde10 'tail -n 20 LOG'`. `PID` is also the process group: `./cluster run pde10 'kill -- -PID'` stops the job and its children.
- Logs accumulate in `~/.cluster-jobs`; remove the ones you created once their results are reported.

## pde: pick a node, run on it

- `cluster-load` (on `PATH`, runs locally, needs no session) lists the compute nodes freest first; `cluster-load --all` adds the legacy Opterons and `pde-fs`. Take the top node unless Joseph named one, and say which one you picked and its load.
- The nodes are shared with other people and there is no scheduler: re-check before launching something heavy, do not take a node that is already busy, and never compute on `pde-fs`.
- The home directory is shared across all nodes and `pde-fs`, so a file copied to `pde-fs:` is on every node, and output written on one node can be read from any other.
- Start anything long with `./cluster launch`, not a hand-rolled `nohup … &`, and follow it with `./cluster wait` (see above).

## ianm-chil

- Reached exactly like a pde node (`run`, `launch`, `wait`, `ssh`, `rsync`, `git`), through the `pde` session — `./cluster up pde` covers it.
- Its home is its own: copy inputs to `ianm-chil:` and fetch results from there.
- `cluster-load` does not cover it. It is shared like the nodes, so look before launching something heavy (`./cluster run ianm-chil 'uptime; nproc; free -g'`).

## uc3: submit to Slurm

- `uc3` is a login node: edit, compile small things, submit and monitor there, but never run the computation itself on it. Compute goes through `sbatch`; do not use `srun`/`salloc` interactively, since they die with the `run` call.
- Before writing a job script, look at what is there: `sinfo -s` for partitions, and Joseph's existing job scripts for the account, partition and module lines he uses. If the resources (partition, cores, memory, wall time) are neither stated nor evident from an existing script, ask rather than guess — they cost allocation and queue time.
- After `sbatch`, report the job ID. Wait for it with `./cluster wait uc3 ID` in the background, or check on it with `squeue -u "$USER"` and `sacct -j ID`, and read its output file with later `run` calls. Cancel jobs (`scancel`) only when Joseph asks or they are ones you submitted in this conversation and clearly broken.

## One-time setup (pde)

Already done: the hop key is `~/.ssh/id_ed25519_pde_hop` on the laptop — a plain file key under a name ssh never tries by itself, and only this script names it — and its public half is in the cluster's `authorized_keys` with `from="<pde-fs address>"`. A node therefore accepts it only for a connection that arrives through `pde-fs`, which takes a session, which takes Joseph's touch. Keep the key out of ssh-agent, or it would be offered to other hosts. `./cluster setup` recreates this (key if missing, `authorized_keys` line if missing) and tests a hop.

`ianm-chil` does not share that home, so it has its own `authorized_keys` line for the same key. `./cluster setup ianm-chil` writes it over a connection routed through the `pde-fs` session but authenticated with Joseph's own key, so it costs one touch. It takes the `from=` address from `SSH_CONNECTION` as ianm-chil sees it. That is pde-fs's IPv6 address (`2a00:1398:4:a0b:da5e:d3ff:fe02:ac17`), not the IPv4 `129.13.172.139` the nodes see, because pde-fs resolves ianm-chil's AAAA record first. Its line carries both.

If a `run` on a pde node or on `ianm-chil` fails with `Permission denied`, the key or its line is gone: ask Joseph before running setup, since it changes who can log in as him. uc3 needs no setup.
