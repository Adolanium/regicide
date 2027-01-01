# UCI Protocol, Build Guide & CLI Reference

---

## 1. Building Regicide

### Prerequisites
- **Blood `0.0.30`** (pinned in [`workspace.blood`](../workspace.blood)). A newer Blood may refuse the older pin; if it does, set `BLOOD_TOOLCHAIN=0.0.30`.
- Standard platform C linker (Xcode Command Line Tools with Apple Clang 17+ on macOS; MSVC/LLVM on Windows; Clang on Linux, 18+ on ARM64 and 16+ on x86-64)

### Standard Release Build

```sh
# macOS Apple Silicon (M4 tuned)
BLOOD_CPU=apple-m4 blood build regicide.main -o ./regicide --opt=3 --lto=full
BLOOD_CPU=apple-m4 blood build harness.main -o ./regicide_match --opt=3 --lto=full

# Portable native build (macOS / Windows x86_64 / Linux)
blood build regicide.main -o ./regicide --opt=3 --lto=full
blood build harness.main -o ./regicide_match --opt=3 --lto=full
```

> **Cross-platform note:** Regicide contains **zero** `extern`, `unsafe`, inline assembly, or OS-specific calls across the Blood sources. On Windows and Linux, `std.simd` automatically targets native AVX2/SSE/NEON instructions via Blood's LLVM backend, and `data/regicide.rnue` is a little-endian binary loaded identically across all platforms.

### Profile-Guided Optimization (PGO) Build

PGO makes the current engine about **3% faster** on Apple M4 (earlier versions gained 12–35%). Always pass `--eval-file data/regicide.rnue` during profile collection so the SIMD NNUE path is profiled.

```sh
mkdir -p /tmp/regicide_pgo
BLOOD_CPU=apple-m4 blood build regicide.main -o /tmp/regicide_pgo/gen --opt=3 --lto=full --pgo=generate=/tmp/regicide_pgo
/tmp/regicide_pgo/gen --eval-file data/regicide.rnue --bench 13 1 > /dev/null
xcrun llvm-profdata merge -output=/tmp/regicide_pgo/merged.profdata /tmp/regicide_pgo/*.profraw
BLOOD_CPU=apple-m4 blood build regicide.main -o ./regicide --opt=3 --lto=full --pgo=use=/tmp/regicide_pgo/merged.profdata
rm -rf /tmp/regicide_pgo
```

### Verification Suite

```sh
blood check && blood lint
blood test --release
blood test --tsan --release
./regicide_match selftest
```

---

## 2. Connecting to a Chess GUI

Point any UCI-compliant GUI (**En Croissant**, **BanksiaGUI**, **Nibbler**, **Cute Chess**, **Arena**, **ChessBase**) directly at the compiled `./regicide` executable.

- When launched interactively with no CLI flags, `regicide` automatically loads `data/regicide.rnue` relative to the working directory (if present) and falls back cleanly to its tapered classical evaluator otherwise.
- To lock an explicit network path from any working directory, configure the UCI `EvalFile` option in your GUI or launch with `./regicide --eval-file /absolute/path/to/regicide.rnue`.
- Regicide runs 100% offline with zero runtime libraries or network calls.

---

## 3. UCI Protocol Reference

### Supported Commands

| Command | Description |
|---|---|
| `uci` | Prints engine identity (`id name Regicide 0.2.0`, `id author Adolanium`), all supported options, and `uciok`. |
| `isready` | Synchronization barrier; responds immediately with `readyok` even while searching. |
| `setoption name <N> [value <V>]` | Updates an engine option (case-insensitive matching on option names). |
| `ucinewgame` | Resets the internal board to startpos, clears the transposition table, and resets all search heuristic tables. |
| `position [startpos \| fen <6 fields>] [moves <m1> ...]` | Sets the current board state. Malformed FENs or moves are rejected cleanly without corrupting the existing board. |
| `go [subcommands...]` | Starts an asynchronous search on the worker thread; emits UCI `info` lines and exactly one `bestmove`. |
| `stop` | Requests immediate stop of an active search and waits for `bestmove`. |
| `quit` | Cleanly stops any active search, shuts down SMP workers, and exits with code `0`. |

### Supported `go` Subcommands

`depth <N>` · `nodes <N>` · `movetime <ms>` · `wtime <ms>` · `btime <ms>` · `winc <ms>` · `binc <ms>` · `movestogo <N>` · `infinite` · `searchmoves <m1> <m2> ...`

### Supported UCI Options

| Option Name | Type | Default | Range / Values | Behavior |
|---|---|---:|---|---|
| `Hash` | `spin` | `16` | `1` – `2048` | Lockless 4-way 64-byte atomic transposition table size in MiB. |
| `Clear Hash` | `button` | — | — | Immediately clears TT entries, killer/history/CorrHist tables, and SMP helper heuristics. |
| `Threads` | `spin` | `1` | `1` – `16` | Lazy SMP worker thread count (`1` = deterministic reference search; `2..16` share lockless TT & zero-copy NNUE weights). |
| `MultiPV` | `spin` | `1` | `1` – `10` | At each completed depth, report up to this many distinct legal root moves, limited by `searchmoves` when specified. |
| `Move Overhead` | `spin` | `15` | `0` – `5000` | Safety reserve in milliseconds subtracted from remaining clock per move. |
| `EvalFile` | `string` | `<empty>` | Path or `<empty>` | Path to a checksummed `.rnue` weights file. Validates magic, header, weight bounds, and FNV-1a checksum on load. |
| `UseNNUE` | `check` | `false`* | `true` / `false` | Enables or disables neural evaluation (auto-enabled when `EvalFile` or `data/regicide.rnue` loads successfully). |

For example, send `setoption name MultiPV value 3` before `go depth 12` to compare three lines. With `MultiPV` above 1, each `info` line includes `multipv 1`, `multipv 2`, etc., in descending score order. A stopped search keeps the last complete group if available. The main thread selects `bestmove` from rank one rather than taking a helper vote. More lines generally cost more search time. The default retains single-line output without a rank.

---

## 4. Engine CLI (`./regicide`)

| Command | Purpose |
|---|---|
| `./regicide` | Start interactive UCI mode (auto-loads `data/regicide.rnue` if present). |
| `./regicide --eval-file PATH` | Start UCI mode with strict loud startup validation of `PATH`. |
| `./regicide --eval-file PATH --bench [DEPTH] [SAMPLES]` | Run the 16-position multi-phase 1T search benchmark (defaults: `depth=10`, `samples=3`, `Hash=16`). |
| `./regicide --eval-file PATH --bench-smp [DEPTH] [THREADS] [SAMPLES]` | Run the 16-position multi-threaded SMP search benchmark (`Hash=64`). |
| `./regicide --bench [DEPTH] [SAMPLES]` | Run the 16-position benchmark using classical evaluation. |
| `./regicide --bench-nnue` | Benchmark `RNUE0002` SIMD forward pass, incremental updates, Finny refresh, scalar oracle bit-exactness, and classical eval on Kiwipete. |
| `./regicide --bench-sliding` | Compare Hyperbola Quintessence vs Plain Magic bitboard init time and Kiwipete d5 perft speed. |
| `./regicide --perft <startpos\|kiwipete\|FEN> <DEPTH>` | Run fast legal move generation perft with timing and NPS. |
| `./regicide --divide <startpos\|kiwipete\|FEN> <DEPTH>` | Print per-root-move perft node counts. |
| `./regicide --probe` | Run hardware primitive verification (bitops, `alloc_delta=0`, atomics, `i16x8`/`i8x16.sdot` SIMD parity). |
| `./regicide --version` | Print engine version (`regicide 0.2.0`). |

---

## 5. Match, Datagen & Trainer CLI (`./regicide_match`)

The `harness` package compiles into a standalone 100% Blood executable (`./regicide_match`) covering matches, self-play data generation, NNUE training, and statistical power analysis.

### Paired UCI Matches (`match`)

```sh
# Fast concurrent development SPRT match
./regicide_match match \
  --a ./regicide --name-a Candidate --opt-a "Hash=16" --opt-a "EvalFile=data/regicide.rnue" \
  --b ./baseline --name-b Baseline  --opt-b "Hash=16" --opt-b "EvalFile=data/regicide.rnue" \
  --openings data/openings_dev.epd --pairs 64 --tc 1500+40 --seed 42 \
  --concurrency 2 --sprt 0:10 --out /tmp/match_out

# Strict single-game confirmation match (--confirm forces concurrency=1 and disables early SPRT stop)
./regicide_match match \
  --a ./regicide --name-a Regicide --opt-a "Threads=4" --opt-a "Hash=256" --opt-a "EvalFile=data/regicide.rnue" \
  --b /path/to/stockfish --name-b Stockfish19 --opt-b "Threads=4" --opt-b "Hash=256" \
  --openings data/openings_dev.epd --pairs 4 --tc 5000+100 --seed 1414 \
  --confirm --out /tmp/sf19_confirm
```

- Matches are **resumable**: re-running with the same `--out` directory skips completed games recorded in `results.tsv` and writes full PGNs to `games.pgn`.
- Reports W/D/L, pentanomial counts `[0, 0.5, 1, 1.5, 2]`, score with 95% CI, Elo delta with 95% CI, pair variance, time losses, protocol incidents, and SPRT LLR/verdict.

#### Splitting a match over machines

Give every machine the same command, with the same openings, `--seed` and `--pairs`, plus its own `--part`. Part `3/25` plays every 25th pair, starting with the third. Copy the `results.tsv` files to one machine and add them up:

```sh
# On machine 3 of 25
./regicide_match match --a ./regicide --b ./baseline --openings data/openings_dev.epd \
  --pairs 5000 --tc 1500+40 --seed 42 --concurrency 4 --part 3/25 --out part-3

# Anywhere, at any time
./regicide_match combine --sprt 0:5 --name-a Candidate --name-b Baseline part-*
```

- `combine` takes match directories or `results.tsv` files, finished or not. A pair counts once both its games are in, and a game found twice counts once.
- `--part` refuses `--sprt` and `--confirm`, because a part can't see the others. Run `combine --sprt` every few minutes and stop the machines when it gives a verdict.
- Use machines of one kind for a match. A slower processor makes the same time control a weaker test.

### Self-Play Data Generation (`datagen`)

For multiple processes or hosts, see [distributed self-play](distributed-selfplay.md) and the `regicide_match cluster` commands.

```sh
./regicide_match datagen \
  --games 20000 --nodes 16000 --random-plies 8 --threads 10 --hash 8 --seed 100 \
  --openings data/openings_dev.epd --eval-file data/regicide.rnue \
  --out /tmp/selfplay.rdata
```

- `--random-plies N` plays `N` or `N + 1` random opening moves (default 8), so either side can move first. `0` keeps the supplied openings as they are.

### 100% Blood NNUE Training (`train`)

```sh
# Train RNUE0002 (L1=384) with newest-first shard deduplication, 10-core parallel reduction, and tail-30% SWA
./regicide_match train \
  --data shard_newest.rdata --data shard_older.rdata \
  --epochs 56 --batch 4096 --lr-start 0.0015 --lr-end 0.0001 \
  --lambda 0.05 --wd 0.00025 --threads 10 --seed 42 \
  --out /tmp/regicide.rnue
```

- Flags: `--data` (repeatable, `.rdata` or merged `.games` files; newest-first retains freshest teacher label on Zobrist hash collisions), `--init` (fine-tuning checkpoint), `--epochs`, `--batch`, `--lr-start`, `--lr-end`, `--lambda` (WDL outcome vs search eval blend), `--wd`, `--no-swa`, `--threads`, `--seed`, `--part-games`, `--out`.
- `--threads` only changes the speed. The same data, seed and settings give the same network on any number of threads.
- Each epoch prints a line to stderr with its losses and the elapsed time, and every new best network is written to `--out` right away. The averaged network replaces it at the end if it scores better.
- Up to `--part-games` games (default 500,000, about 38 million positions) are unpacked once and shuffled whole every epoch. Larger sets stay in memory as stored and are trained on in parts, each a fresh random draw of games, with a progress line, a learning rate step and a held-out check per part. Repeated positions are removed within a part, and positions from held-out games are never trained on. One billion positions take about 9 GB of memory.

### Self-Test & Statistical Power (`selftest`, `power`)

```sh
# Fault-injection verification (illegal move, crash, hang, overrun for both colors + sequential/concurrent resume)
./regicide_match selftest

# Compute pairs required for 90% statistical power given observed pair_var and target Elo
./regicide_match power 0.08 15
```
