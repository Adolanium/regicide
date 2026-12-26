# Regicide

**Regicide** is an original, standalone chess engine written in **100% Blood**, targeting native macOS arm64 (Apple M4) with the competitive goal of challenging and beating the official **Stockfish 19** (`sf_19`) release in reproducible equal-resource matches.

## Design Guarantees

- **100% Blood executable code:** Engine, unit/property/perft tests, benchmarks, UCI match runner, statistical analysis, and neural evaluation/training tools are written exclusively in Blood.
- **Static capability isolation:** The Blood package manifests enforce capability ceilings (`package.blood`). `regicide` declares `caps: [.Fs, .Env, .Stdio, .Clock, .Scheduler]` — statically excluding `.Process` and `.Net`, so the shipped engine cannot invoke external engines or access the network.
- **Independent original design:** Algorithms, bitboard tables, evaluation, and search are derived independently from public chess specifications.

## Workspace Layout

- [`workspace.blood`](workspace.blood) — Root Blood workspace (`core`, `engine`, `harness`).
- `core/` — Pure chess library, probe kernels, board/movegen/eval/search/NNUE modules.
- `engine/` — Standalone `regicide` UCI executable (no `.Process`, no `.Net`).
- `harness/` — Standalone Blood match runner, statistical SPRT/CI analyzer, and training/benchmark CLI.
- `docs/` — [Baseline & Toolchain Probe](docs/baseline.md), [Architecture](docs/architecture.md), [NNUE Specification & Provenance](docs/nnue.md), [Experiment Ledger](docs/experiments.md).
- `data/` — Development opening suite (`openings_dev.epd`) and default trained 100%-Blood NNUE weights (`regicide.rnue`, `RNUE0001`, SHA-256 `ee3594df9667...`).

## Quickstart (macOS arm64)

Requires pinned Blood `0.0.24` (pinned in `workspace.blood`) and Xcode Command Line Tools (Clang 16+).

```sh
# Type-check and lint the workspace
blood check && blood lint

# Run all tests in release mode (probe + perft + 10,200-position differential oracle)
blood test --release

# Build native Apple M4 release executables
BLOOD_CPU=apple-m4 blood build regicide.main -o ./regicide --opt 3 --lto full
BLOOD_CPU=apple-m4 blood build harness.main -o ./regicide_match --opt 3 --lto full

# Run M4 hardware primitive probe, NNUE micro-bench, multi-phase search bench, sliding-attack bench, and perft
./regicide --probe
./regicide --bench-nnue
./regicide --bench 10 3
./regicide --eval-file data/regicide.rnue --bench 10 3
./regicide --bench-sliding
./regicide --perft startpos 6
./regicide --perft kiwipete 5
./regicide --divide startpos 3

# Generate self-play data and train an original .rnue network in 100% Blood
./regicide_match datagen --games 2000 --nodes 6000 --threads 8 --openings data/openings_dev.epd --out /tmp/regicide.rdata
./regicide_match train --data /tmp/regicide.rdata --epochs 20 --batch 8192 --lambda 0.06 --threads 8 --out /tmp/regicide.rnue

# Run fault-injection & sequential/concurrent resumability selftest for the Blood match runner
./regicide_match selftest

# Run a paired color-reversed timed match (use --concurrency 4 for fast dev SPRT; --confirm forces concurrency=1)
./regicide_match match --a ./regicide --b ./regicide --openings data/openings_dev.epd --pairs 8 --tc 500+15 --seed 19 --concurrency 4 --out /tmp/regicide_match
```

## Current Status & Measured Results

- **Stage:** M6 (Original 100% Blood NNUE — `RNUE0001` `HalfKA_hm 6144->256->8` SCReLU with M4 NEON `28 ns` forward pass, lazy 128-ply incremental accumulators, bit-exact scalar oracle, and 100% Blood self-play datagen + virtual-factorized `f32x4` FMA AdamW trainer — shipping default `data/regicide.rnue` trained on `4.04M` positions; M7 Apple M4 profiling + Lockless Atomic TT + Lazy SMP next).
- **Host:** Apple M4 (4P + 6E cores), 32 GiB RAM, macOS 27.3.1 (arm64).
- **Toolchain:** `blood 0.0.24 (store vintage #e480e909)` pinned in `workspace.blood`.
- **Perft Throughput (1T, M4, `BLOOD_CPU=apple-m4 --opt 3 --lto full`):**
  - Startpos d6 (`119,060,324` nodes): `312 ms` (`380.7 MNPS`)
  - Kiwipete d5 (`193,690,690` nodes): `352 ms` (`548.7 MNPS`, ARM64 `rbit`/`rev` Hyperbola Quintessence; beats 841 KiB Plain Magic at `533.7 MNPS` with `0.15 ms` vs `121.2 ms` init)
- **NNUE Micro-Benchmark (`./regicide --bench-nnue`, Kiwipete, M4 NEON, bit-exact with scalar oracle):**
  - `simd_forward_only_ns = 28 ns` (**2.1× faster than `eval_classical` at `59 ns`**, `ipc = 6.67`, zero inner-loop bounds traps), `inc_make_eval_unmake_ns = 93 ns`, `cold_refresh_both_ns = 339 ns`, `scalar_full_oracle_ns = 1,527 ns`.
- **Search Benchmarks (1T, M4, `Hash=16`, `--bench 10 3`, 16 multi-phase positions):**
  - **M6 NNUE (`data/regicide.rnue`):** `928,343` deterministic nodes in `284 ms` (**`3.26 MNPS`**; 16% fewer nodes to depth 10 than classical)
  - M5.2 Classical: `1,104,639` deterministic nodes in `223–239 ms` (**`4.61–4.94 MNPS`**)
- **Measured Strength Ladder (1T, paired color-reversed openings, `0` incidents):**
  - **`Regicide-M6-Gen1-4M` (`data/regicide.rnue`) vs `Stockfish 19`** (`5+0.1`, 3 pairs / 6 games, 1T, `Hash=256`, `--confirm`): **`0/1/5`** (`8.33%` `[95% CI: 0.00%, 44.19%]`, `penta=[2,1,0,0,0]`, `-416.56 Elo` `[-inf, -40.56]`, `0` incidents; held Stockfish 19 to an 89-move draw down to bare kings in Game 1.1)
  - **`Regicide-M6-Gen1-4M` vs `Regicide-M6-Gen0-25M`** (`1.5+0.04`, 24 pairs / 48 games, `Hash=16`): **`21/21/6`** (`65.63%`, `penta=[0,2,9,9,4]`, **`+112.33 Elo` `[95% CI: +44.60, +189.61]`**)
  - **`Regicide-M6-Gen0-25M` vs `Regicide-M5.2-Classical`** (`1.5+0.04`, 20 pairs / 40 games, `Hash=16`): **`26/9/5`** (`76.25%`, `penta=[0,1,6,4,9]`, **`+202.63 Elo` `[95% CI: +104.23, +345.05]`**)
  - `Regicide-M5.2-Tuned` vs `Regicide-M5-Classical` (`1.5+0.04`, 24 pairs / 48 games): **`21/22/5`** (`66.67%`, `penta=[0,4,6,8,6]`, **`+120.41 Elo` `[95% CI: +38.99, +217.31]`**)
  - `Regicide-M5-Classical` vs `Regicide-M4.3-Selective` (`1+0.03`, 10 pairs / 20 games): **`17/0/3`** (`85.00%`, `penta=[0,0,3,0,7]`, **`+301.33 Elo` `[95% CI: +128.73, +inf]`**)
  - `Regicide-M4.3-Selective` vs `Regicide-M4.2-PVS-SEE` (`1+0.03`, 10 pairs / 20 games): **`20/0/0`** (`100.00%`, `penta=[0,0,0,0,10]`, conservative 95% lower bound `>= 69.15%` / **`>= +140.22 Elo`**)
  - `Regicide-M4.2-PVS-SEE` vs `Regicide-M4.1-TT` (`1+0.03`, 10 pairs / 20 games): `9/8/3` (`65.00%`, `penta=[0,0,5,4,1]`, **`+107.54 Elo` `[95% CI: +17.35, +214.90]`**)
  - `Regicide-M4.1-TT` vs `Regicide-M2` (`1+0.03`, 10 pairs / 20 games): `13/4/3` (`75.00%`, `penta=[0,1,2,3,4]`, **`+190.85 Elo` `[95% CI: +42.94, +473.47]`**)
  - `Regicide-M5-Classical` vs `Stockfish 19` (`5+0.1`, 2 pairs / 4 games, 1T, 256 MiB hash each): `0/0/4` (`0.00%`, `0` incidents)
  - `Regicide-M2` vs `Stockfish 19` (`5+0.1`, 2 pairs / 4 games, 1T, 256 MiB SF hash): `0/0/4` (`0.00%`, `0` incidents)
- **Stockfish 19 Baseline:** `sf_19` (`stockfish-macos-universal`, SHA-256 `8eed6112...`, `nn-1a298aa575a0.nnue`, bench 16 MiB / 1T / d13: `1,245,220 nps`).

## Supported UCI Options

- `Hash` (`spin`, default `16`, min `1`, max `2048`): Transposition table size in MiB (2-way XOR-verified 16-byte slots).
- `Clear Hash` (`button`): Clears the transposition table immediately.
- `Move Overhead` (`spin`, default `15`, min `0`, max `5000`): Safety reserve in milliseconds subtracted from remaining clock per move.
- `EvalFile` (`string`): Path to a checksummed `.rnue` neural network file (`data/regicide.rnue` auto-loaded on interactive startup when present; `--eval-file PATH` enforces strict loud startup validation).
- `UseNNUE` (`check`): Toggle neural evaluation on/off (falls back cleanly to tapered classical evaluation when `false`).

## Connecting to a UCI GUI

Point any standard UCI chess GUI (e.g., En Croissant, BanksiaGUI, Nibbler, Cute Chess) directly at the native executable `./regicide` (built with `BLOOD_CPU=apple-m4 blood build regicide.main -o ./regicide --opt 3 --lto full`). It runs completely offline with zero external dependencies.
