---
name: cluster
description: Run computations on the KIT math cluster (pde nodes, pde-fs) or on uc3 (bwUniCluster, Slurm) without a hardware-key touch per command. Opens one long-lived SSH session per cluster that Joseph authenticates once, then runs commands, submits jobs and copies files through it. Use whenever asked to run, launch, submit, check, or fetch something "on the cluster", "on pde10" or any other pde node, "on uc3" or "on the unicluster", or when a computation is too large for the laptop.
---

# Cluster

Joseph's SSH keys are hardware-backed and need a physical touch per authentication, so a plain `ssh pde10` or `ssh uc3` from an agent hangs. Never call `ssh`, `scp` or `rsync` against a cluster directly — go through `./cluster` (in this skill directory; not on `PATH`, invoke it by path).

It keeps one multiplexed SSH session per cluster; one touch covers everything on that cluster for the life of the session.

| | `pde` (math cluster) | `uc3` (bwUniCluster) |
|---|---|---|
| Session goes to | `pde-fs`, the file server | the uc3 login node |
| Compute | directly on a node `pdeNN`, reached by a hop from `pde-fs` | Slurm jobs submitted from the login node |
| Hosts for `run` | `pdeNN`, `pde-fs` | `uc3` |
| Files | `pde-fs:` | `uc3:` |

The two clusters share nothing — separate accounts, homes and software. If Joseph says "the cluster" without naming one and the context does not settle it, ask which.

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
./cluster rsync -a results/ pde-fs:proj/results/  # files: via pde-fs: or uc3:
```

Pass the command as **one** quoted string; the script handles the quoting for the hop. A command lives only as long as its `run` call.

## pde: pick a node, run on it

- `cluster-load` (on `PATH`, runs locally, needs no session) lists the compute nodes freest first; `cluster-load --all` adds the legacy Opterons and `pde-fs`. Take the top node unless Joseph named one, and say which one you picked and its load.
- The nodes are shared with other people and there is no scheduler: re-check before launching something heavy, do not take a node that is already busy, and never compute on `pde-fs`.
- The home directory is shared across all nodes and `pde-fs`, so a file copied to `pde-fs:` is on every node, and output written on one node can be read from any other.
- Start anything long detached — `nohup … > run.log 2>&1 &` or `tmux new -d` if the node has it — note the node and PID, and poll the log with later `run` calls.

## uc3: submit to Slurm

- `uc3` is a login node: edit, compile small things, submit and monitor there, but never run the computation itself on it. Compute goes through `sbatch`; do not use `srun`/`salloc` interactively, since they die with the `run` call.
- Before writing a job script, look at what is there: `sinfo -s` for partitions, and Joseph's existing job scripts for the account, partition and module lines he uses. If the resources (partition, cores, memory, wall time) are neither stated nor evident from an existing script, ask rather than guess — they cost allocation and queue time.
- After `sbatch`, report the job ID. Check on it with `squeue -u "$USER"` and `sacct -j ID`, and read its output file with later `run` calls. Cancel jobs (`scancel`) only when Joseph asks or they are ones you submitted in this conversation and clearly broken.

## One-time setup (pde)

Already done by hand: the hop key is `~/.ssh/id_ed25519` on the math cluster, listed in the shared `authorized_keys` with `from="<pde-fs address>"`. `./cluster setup` recreates that (key if missing, `authorized_keys` line if missing) and tests a hop. If a `run` on a pde node fails with `Permission denied`, the key or its line is gone: ask Joseph before running setup, since it changes who can log in as him. uc3 needs no setup.
