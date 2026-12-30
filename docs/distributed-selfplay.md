# Distributed CPU self-play (experimental)

Generate one dataset across trusted machines, or simulate the cluster on one Mac. The harness plays games and writes positions. No cluster command starts training, modifies the network, or rents infrastructure.

Build [the harness](uci.md#1-building-regicide) from the same commit on every host. Use the same network file. Each worker process searches one game at a time on one CPU thread. Run as many processes as your CPU and memory budget allow.

**Upgrading to 0.2.0** — Plans are version-specific. Finish and merge any 0.1.0 campaign with its original harness. Create a new plan for 0.2.0 and upgrade all workers together. Existing merged datasets and neural weights remain compatible. A plan file starts with `RSP3`. Older `RSP1` and `RSP2` plans are refused, because their workers play different games or save them differently.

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
./regicide_match cluster merge artifacts-demo artifacts-demo/combined.games
./regicide_match cluster stats artifacts-demo/combined.games
```

`stats` replays the file and reports distinct games, distinct positions and bytes per position. Pass the merged file to the trainer with `train --data`, like any older `.rdata` file. Keep the plan and shard files until the merge succeeds.

## Separate machines

The TCP listener binds only to 127.0.0.1. On each trusted worker host, securely copy the original `plan` file into a private directory, then forward a local port to the coordinator over SSH. For example, with the plan in `artifacts-demo/` on both hosts, run this on the worker and leave the tunnel open.

```sh
ssh -N -o ExitOnForwardFailure=yes -L 127.0.0.1:19400:127.0.0.1:9400 user@coordinator-host
```

In a second worker terminal run the worker command with port 19400. Jobs return over the tunnel. No shared filesystem is required.

**Keep the plan private.** It contains a random shared credential. Requests, replies and saved games use HMAC-SHA256. Transport relies on SSH for confidentiality. Anyone with the plan can submit data. Only invite trusted workers. The protocol does not prove a worker actually played a game or used the requested search settings. Keep campaign files out of source control.

## Offline alternative

Copy the same plan to each host and use distinct one-based indices with the same worker count. For example, run one line per host.

```sh
./regicide_match cluster offline artifacts-demo data/regicide.rnue 1 3
./regicide_match cluster offline artifacts-demo data/regicide.rnue 2 3
./regicide_match cluster offline artifacts-demo data/regicide.rnue 3 3
```

Worker 1 gets games 1, 4, 7 and so on, and appends them to `offline-1-of-3.shard`. Collect the `.shard` files alongside the original plan, then merge as above. A restarted worker reads every shard in the directory and plays only its missing games, so the worker count can change between runs. If two workers do play the same game, the merge keeps one copy.

## Recovery and limits

- Plan arguments are `NEW_DIR GAMES NODES_PER_MOVE SEED NETWORK`. The parent must exist. Allowed ranges are 1–100,000,000 games, 1–10,000,000 nodes, and an unsigned 64-bit seed. The plan pins the engine version and network SHA-256. Use identical builds where practical. Cross-platform identity hasn't been measured.
- Each game starts with a fresh search state and transposition table. The seed and game ID are hashed together to pick eight or nine random opening moves from the standard starting position, redrawn until a shallow search scores the position within 250 centipawns. Use distinct seeds for independent campaigns.
- Coordinator arguments are `DIR PORT LEASE_SECONDS`. Choose 1–86,400 seconds, comfortably longer than a game on the slowest machine. A lost worker's lease expires and another polling worker can take the game. A second result for a finished game is ignored. There is no mid-game checkpoint.
- Restart a stopped coordinator with the original command. It reads the saved games, then reissues unfinished work. Workers retry transient errors 20 times at 250 ms intervals. Restart any workers that exit. After completion the coordinator serves final replies for 1.5 seconds and exits.
- Finished games are appended to a shard, one per offline worker or a single `coordinator.shard`, and flushed to disk about every five seconds. A killed process loses the game in progress. A machine that loses power can also lose the last few seconds.
- Damaged or half-written bytes in a shard are skipped and counted. Every intact game around them is kept, and the lost ones are played again on the next run.
- Merge requires every game. Add `partial` after the output name to merge the finished part of a campaign. Games are written in ID order, so the result doesn't depend on how many workers played them. The output must not exist. If a merge was killed, move the abandoned `.partial` file aside or choose another name.
- Workers and merges use about 8 bytes of memory per planned game while reading shards. The merge doesn't remove duplicate positions. The trainer does that, and it keeps the games in memory as stored, about 3 bytes per position. `stats` also holds a hash of every distinct position.

## File format

Games are stored as moves instead of positions, and the trainer rebuilds the positions by replaying them. All numbers are little-endian.

A `.games` file has a 32-byte header with `RGAM0001`, the game count, the nodes per move and the seed. Each game follows, behind a 16-bit length. The last 32 bytes are the SHA-256 of everything before them.

| Part of a game | Size |
|---|---|
| Result: 0 Black won, 1 draw, 2 White won | 1 byte |
| Start FEN length and text, length 0 for the standard start | 1 byte or more |
| Opening move count, then the opening moves | 1 byte plus 1 per move |
| Each later ply: move, then change in score | usually 2 or 3 bytes |

A move is stored as its rank among the legal moves, sorted by the engine's 16-bit move code (from square, then the to square from bit 6 and the flags from bit 12). A score is in centipawns for White, limited to 10,000 either way, and stored as a zigzag variable-length difference from the previous one. Every ply is stored, including those the trainer skips, so the position filter can change without playing the games again.

A `.shard` file is a run of records. Each is a 32-bit length, the 64-bit game ID, the game as above and an HMAC-SHA256 of the ID and game.
