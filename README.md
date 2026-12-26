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

# Build native Apple M4 release executable
BLOOD_CPU=apple-m4 blood build regicide.main -o ./regicide --opt 3 --lto full

# Run M4 hardware primitive probe, sliding-attack benchmark, and perft
./regicide --probe
./regicide --bench-sliding
./regicide --perft startpos 6
./regicide --perft kiwipete 5
./regicide --divide startpos 3
```

## Current Status & Measured Results

- **Stage:** M2 (Playable UCI engine + material/PST evaluator + iterative-deepening alpha-beta & quiescence complete; 100% Blood UCI match runner & stats next).
- **Host:** Apple M4 (4P + 6E cores), 32 GiB RAM, macOS 27.3.1 (arm64).
- **Toolchain:** `blood 0.0.24 (store vintage #e480e909)` pinned in `workspace.blood`.
- **Perft Throughput (1T, M4, `BLOOD_CPU=apple-m4 --opt 3 --lto full`):**
  - Startpos d6 (`119,060,324` nodes): `312 ms` (`380.7 MNPS`)
  - Kiwipete d5 (`193,690,690` nodes): `352 ms` (`548.7 MNPS`, ARM64 `rbit`/`rev` Hyperbola Quintessence; beats 841 KiB Plain Magic at `533.7 MNPS` with `0.15 ms` vs `121.2 ms` init)
- **Baseline Search Throughput (1T, M4, M2 alpha-beta + qsearch):**
  - Startpos depth 6: `1,375,296` nodes in `106 ms` (`12.97 MNPS`)
  - Kiwipete depth 5: `480,625` nodes in `29 ms` (`16.57 MNPS`)
- **Stockfish 19 Baseline:** `sf_19` (`stockfish-macos-universal`, SHA-256 `8eed6112...`, `nn-1a298aa575a0.nnue`, bench 16 MiB / 1T / d13: `1,245,220 nps`).
- **Playing Strength:** Pending M3 Blood match runner & first diagnostic match.

## Supported UCI Options

- `Move Overhead` (`spin`, default `15`, min `0`, max `5000`): Safety reserve in milliseconds subtracted from remaining clock per move.

## Connecting to a UCI GUI

Point any standard UCI chess GUI (e.g., En Croissant, BanksiaGUI, Nibbler, Cute Chess) directly at the native executable `./regicide` (built with `BLOOD_CPU=apple-m4 blood build regicide.main -o ./regicide --opt 3 --lto full`). It runs completely offline with zero external dependencies.
