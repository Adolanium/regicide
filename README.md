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
- `docs/` — [Baseline & Toolchain Probe](docs/baseline.md), [Architecture](docs/architecture.md), [Experiment Ledger](docs/experiments.md).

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

# Run M4 hardware primitive probe, sliding-attack benchmark, and perft
./regicide --probe
./regicide --bench-sliding
./regicide --perft startpos 6
./regicide --perft kiwipete 5
./regicide --divide startpos 3

# Run fault-injection & resumability selftest for the Blood match runner
./regicide_match selftest

# Run a paired color-reversed timed match (resumes automatically if re-run on same --out dir)
./regicide_match match --a ./regicide --b ./regicide --openings data/openings_dev.epd --pairs 4 --tc 2000+50 --seed 1 --out /tmp/regicide_match
```

## Current Status & Measured Results

- **Stage:** M4.3 (Full selective search — guarded NMP, logarithmic LMR, RFP, razoring, futility/LMP/SEE pruning, capped check extensions, stability-aware time management — merged; M5 tapered classical evaluation next).
- **Host:** Apple M4 (4P + 6E cores), 32 GiB RAM, macOS 27.3.1 (arm64).
- **Toolchain:** `blood 0.0.24 (store vintage #e480e909)` pinned in `workspace.blood`.
- **Perft Throughput (1T, M4, `BLOOD_CPU=apple-m4 --opt 3 --lto full`):**
  - Startpos d6 (`119,060,324` nodes): `312 ms` (`380.7 MNPS`)
  - Kiwipete d5 (`193,690,690` nodes): `352 ms` (`548.7 MNPS`, ARM64 `rbit`/`rev` Hyperbola Quintessence; beats 841 KiB Plain Magic at `533.7 MNPS` with `0.15 ms` vs `121.2 ms` init)
- **Search Benchmarks (1T, M4, `Hash=16`, M4.3 Selective PVS):**
  - Startpos depth 8: `6,509` nodes in `3 ms` (`103x` fewer nodes than M4.2); depth 13: `323,370` nodes in `89 ms` (`3.63 MNPS`)
  - Kiwipete depth 11: `414,481` nodes in `57 ms` (`7.27 MNPS`)
- **Measured Strength Ladder (1T, paired color-reversed openings, `0` incidents):**
  - `Regicide-M4.3-Selective` vs `Regicide-M4.2-PVS-SEE` (`1+0.03`, 10 pairs / 20 games): **`20/0/0`** (`100.00%`, `penta=[0,0,0,0,10]`, conservative 95% lower bound `>= 69.15%` / **`>= +140.22 Elo`**)
  - `Regicide-M4.2-PVS-SEE` vs `Regicide-M4.1-TT` (`1+0.03`, 10 pairs / 20 games): `9/8/3` (`65.00%`, `penta=[0,0,5,4,1]`, **`+107.54 Elo` `[95% CI: +17.35, +214.90]`**)
  - `Regicide-M4.1-TT` vs `Regicide-M2` (`1+0.03`, 10 pairs / 20 games): `13/4/3` (`75.00%`, `penta=[0,1,2,3,4]`, **`+190.85 Elo` `[95% CI: +42.94, +473.47]`**)
  - `Regicide-M2` vs `Stockfish 19` (`5+0.1`, 2 pairs / 4 games, 1T, 256 MiB SF hash): `0/0/4` (`0.00%`, `0` incidents)
- **Stockfish 19 Baseline:** `sf_19` (`stockfish-macos-universal`, SHA-256 `8eed6112...`, `nn-1a298aa575a0.nnue`, bench 16 MiB / 1T / d13: `1,245,220 nps`).

## Supported UCI Options

- `Hash` (`spin`, default `16`, min `1`, max `2048`): Transposition table size in MiB (2-way XOR-verified 16-byte slots).
- `Clear Hash` (`button`): Clears the transposition table immediately.
- `Move Overhead` (`spin`, default `15`, min `0`, max `5000`): Safety reserve in milliseconds subtracted from remaining clock per move.

## Connecting to a UCI GUI

Point any standard UCI chess GUI (e.g., En Croissant, BanksiaGUI, Nibbler, Cute Chess) directly at the native executable `./regicide` (built with `BLOOD_CPU=apple-m4 blood build regicide.main -o ./regicide --opt 3 --lto full`). It runs completely offline with zero external dependencies.
