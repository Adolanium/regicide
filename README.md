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

Requires pinned Blood `0.0.19` (`blood --version`) and Xcode Command Line Tools (Clang 16+).

```sh
# Type-check and lint the workspace
blood check && blood lint

# Run tests in release mode
blood test --release

# Build native release executable
blood build regicide.main -o ./regicide --opt 3 --lto thin

# Run the M4 hardware primitive probe offline
./regicide --probe
```

## Current Status & Measured Results

- **Stage:** M0 (Baseline probe & workspace scaffold complete; board/movegen next).
- **Host:** Apple M4 (4P + 6E cores), 32 GiB RAM, macOS 27.3.1 (arm64).
- **Toolchain:** `blood 0.0.19 (#54f5e63e, store vintage #c0ae8ad1)`.
- **Stockfish 19 Baseline:** `sf_19` (`stockfish-macos-universal`, SHA-256 `8eed6112...`, `nn-1a298aa575a0.nnue`, bench 16 MiB / 1T / d13: `1,245,220 nps`).
- **Playing Strength:** Pending M2/M3 playable build and first diagnostic match.

## Supported UCI Options

Not yet wired (scheduled for M2). Only implemented options are advertised.
