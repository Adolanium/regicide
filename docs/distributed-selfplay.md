# Distributed CPU self-play (experimental)

Generate one dataset across trusted machines, or simulate the cluster on one Mac. The harness plays games and writes positions. No cluster command starts training, modifies the network, or rents infrastructure.

Build [the harness](uci.md#1-building-regicide) from the same commit on every host. Use the same network file. Each worker process searches one game at a time on one CPU thread. Run as many processes as your CPU and memory budget allow.

**Upgrading to 0.2.0** — Plans are version-specific. Finish and merge any 0.1.0 campaign with its original harness. Create a new plan for 0.2.0 and upgrade all workers together. Existing merged datasets and neural weights remain compatible. A plan file starts with `RSP2`. Older `RSP1` plans are refused, because their workers would play different games for the same ID.

## Three workers on one machine

From the repository root, create a new, private directory and start a coordinator. The example uses nine games, 800 nodes per move and seed 46. The low search budget is for testing the workflow.

```sh
./regicide_match cluster plan artifacts-demo 9 800 46 data/regicide.rnue
./regicide_match cluster coordinator artifacts-demo 9400 60
```

Run the next command in three other terminals, once per terminal. The coordinator assigns game IDs on demand.

```sh
./regicide_match cluster worker artifacts-demo data/regicide.rnue 9400
```

When the coordinator reports 9/9, merge the completed games into a new file.

```sh
./regicide_match cluster merge artifacts-demo artifacts-demo/combined.rdata
```

The result uses the existing RDAT0001 format accepted by the trainer. Keep the plan and job files until the merge succeeds.

## Separate machines

The TCP listener binds only to 127.0.0.1. On each trusted worker host, securely copy the original `plan` file into a private directory, then forward a local port to the coordinator over SSH. For example, with the plan in `artifacts-demo/` on both hosts, run this on the worker and leave the tunnel open.

```sh
ssh -N -o ExitOnForwardFailure=yes -L 127.0.0.1:19400:127.0.0.1:9400 user@coordinator-host
```

In a second worker terminal run the worker command with port 19400. Jobs return over the tunnel. No shared filesystem is required.

**Keep the plan private.** It contains a random shared credential. Requests, replies and saved jobs use HMAC-SHA256. Transport relies on SSH for confidentiality. Anyone with the plan can submit data. Only invite trusted workers. The protocol does not prove a worker actually played a game or used the requested search settings. Keep campaign files out of source control.

## Offline alternative

Copy the same plan to each host and use distinct one-based indices with the same worker count. For example, run one line per host.

```sh
./regicide_match cluster offline artifacts-demo data/regicide.rnue 1 3
./regicide_match cluster offline artifacts-demo data/regicide.rnue 2 3
./regicide_match cluster offline artifacts-demo data/regicide.rnue 3 3
```

Worker 1 gets games 1, 4, 7 and so on. Collect the numbered `.job` files alongside the original plan, avoiding overwrites, then merge as above. Rerunning an assignment validates and skips its saved games. Avoid concurrent writers for the same ID, including mixing online and offline work in a live directory.

## Recovery and limits

- Plan arguments are `NEW_DIR GAMES NODES_PER_MOVE SEED NETWORK`. The parent must exist. Allowed ranges are 1–1,000,000 games, 1–10,000,000 nodes, and an unsigned 64-bit seed. The plan pins the engine version and network SHA-256. Use identical builds where practical. Cross-platform identity hasn't been measured.
- Each game starts with a fresh search state and transposition table. The seed and game ID are hashed together to pick eight or nine random opening moves from the standard starting position, redrawn until a shallow search scores the position within 250 centipawns. Use distinct seeds for independent campaigns.
- Coordinator arguments are `DIR PORT LEASE_SECONDS`. Choose 1–86,400 seconds, comfortably longer than a game on the slowest machine. A lost worker's lease expires and another polling worker can take the game. Late identical submissions are harmless. Conflicting submissions are rejected. There is no mid-game checkpoint.
- Restart a stopped coordinator with the original command. It checks saved jobs, then reissues unfinished work. Workers retry transient errors 20 times at 250 ms intervals. Restart any workers that exit. After completion the coordinator serves final replies for 1.5 seconds and exits.
- Merge requires all expected IDs, validates each job and keeps the first sample per Zobrist hash in ascending game order. It streams records and holds the unique hash set in RAM. Budget for one file per game and memory proportional to unique positions. Split large workloads into smaller plans. The trainer still loads data into memory.
- On a missing or invalid job, inspect the reported path. Move a damaged file aside and rerun its offline assignment or restart the coordinator and workers. If a merge was killed, use a fresh output path or move the abandoned `.partial` file aside first.
