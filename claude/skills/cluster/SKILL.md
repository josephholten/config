---
name: cluster
description: Run computations on the KIT math cluster (pde nodes, pde-fs) without a Yubikey touch per command. Opens one long-lived SSH session that Joseph authenticates once, picks a free node with cluster-load, and runs commands on any node through that session. Use whenever asked to run, launch, check, or fetch something "on the cluster", "on pde10" or any other pde node, or when a computation is too large for the laptop.
---

# Cluster

Joseph's SSH key is on a Yubikey and needs a physical touch per authentication, so a plain `ssh pde10` from an agent hangs. Never call `ssh`, `scp` or `rsync` against the cluster directly — go through `./cluster` (in this skill directory; not on `PATH`, invoke it by path).

It keeps one multiplexed SSH session to `pde-fs` and hops from there to the nodes with a key that lives only on the cluster. One touch covers every node for the life of the session.

## Opening the session

1. `./cluster status` — if a session is open, use it and skip the rest.
2. Otherwise choose a duration from the task: `8h` by default, longer (up to `24h`) only when a job will need checking on over that span. The duration is an **idle** timeout — the session closes that long after its last use, and also dies if the laptop suspends or loses the network.
3. **Tell Joseph before running it**: that the Yubikey is about to blink, and the duration chosen. The touch is his consent to that duration.
4. `./cluster up 8h` — blocks until he touches.

If a later command reports `no session`, the session has expired: say so and repeat from step 2. Run `./cluster down` when Joseph asks, not on your own initiative at the end of a task — he may want the session for the next one.

## Choosing a node

`cluster-load` (on `PATH`, runs locally, needs no session) lists the compute nodes freest first; `cluster-load --all` adds the legacy Opterons and `pde-fs`. Take the top node unless Joseph named one, and say which one you picked and its load. The nodes are shared with other people: re-check before launching something heavy, do not take a node that is already busy, and never compute on `pde-fs` — it is the file server.

## Running things

```bash
./cluster run pde10 'cd ~/proj && make -j16'      # one command string
./cluster run pde10 <<'EOF'                       # or a bash script on stdin
cd ~/proj
python sweep.py --n 200
EOF
./cluster rsync -a results/ pde-fs:proj/results/  # files: always via pde-fs
```

- The home directory is shared across all nodes and `pde-fs`, so a file copied to `pde-fs:` is on every node, and output written on one node can be read from any other.
- A command lives only as long as its `run` call. Start anything long detached — `nohup … > run.log 2>&1 &` or `tmux new -d` if the node has it — note the node and PID, and poll the log with later `run` calls.
- Pass the command as **one** quoted string; the script handles the quoting for the second hop.

## One-time setup

Already done by hand: the hop key is `~/.ssh/id_ed25519` on the cluster, listed in the shared `authorized_keys` with `from="<pde-fs address>"`. `./cluster setup` recreates that (key if missing, `authorized_keys` line if missing) and tests a hop. If `run` fails with `Permission denied`, the key or its line is gone: ask Joseph before running setup, since it changes who can log in as him.
