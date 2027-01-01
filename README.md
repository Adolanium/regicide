<div align="center">

# ♔ REGICIDE

### A standalone, 3100+ Elo UCI chess engine & neural training suite written from scratch in 100% pure Blood.

[![Language](https://img.shields.io/badge/Language-100%25%20Blood%200.0.30-8B1E24?style=for-the-badge)](workspace.blood)
[![Version](https://img.shields.io/badge/Release-v0.2.0-1C1C1E?style=for-the-badge)](core/src/lib.blood)
[![NNUE](https://img.shields.io/badge/NNUE-RNUE0002%20(L1%3D384)-B8860B?style=for-the-badge)](docs/nnue.md)
[![Foreign Code](https://img.shields.io/badge/Foreign%20Code-0%20Lines-2E7D32?style=for-the-badge)](docs/architecture.md)
[![Platforms](https://img.shields.io/badge/Platforms-macOS%20arm64%20%C2%B7%20Windows%20%C2%B7%20Linux-3A3A3C?style=for-the-badge)](docs/uci.md)

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Adolanium/regicide/blob/main/notebooks/Regicide.ipynb)

[By the Numbers](#by-the-numbers) · [Why Regicide](#why-regicide) · [Quickstart](#quickstart) · [Ecosystem](#ecosystem) · [Documentation](#documentation)

</div>

---

**Regicide** is a UCI chess engine written from scratch in **pure Blood**. Play against it in your favorite chess GUI, analyze positions, or train your own neural evaluator with the included tools.

**New in 0.2.0 · [Distributed CPU self-play](docs/distributed-selfplay.md)** (experimental)

Generate a dataset with several workers on one Mac or split the games across trusted machines. Workers can connect through SSH or run offline. If a worker stops, another can replay its unfinished game. Merge the results into a single dataset with duplicate positions removed.

---

## By the Numbers

| **3100+ Elo** | **41 ns** | **548M / sec** | **0 Lines** |
| :---: | :---: | :---: | :---: |
| Superhuman chess strength, trained from zero on CPU | Quantized SIMD NNUE eval — faster than classical | Single-core legal move generation on Apple M4 | Foreign code, `unsafe`, assembly, or external deps |

*Measured with Regicide 0.1.0 and its original network on Apple M4 (`macOS arm64`, Blood `0.0.24`, LTO + PGO). Full Stockfish 19 match results, multi-core SMP curves, micro-benchmarks, and the M2 → M14 Elo ladder live in [**docs/benchmarks.md**](docs/benchmarks.md).*

---

## Why Regicide

| | |
|---|---|
| **100% Pure Blood, Zero Foreign Code** | Every line of executable code — bitboard movegen, selective search, Lazy SMP, SIMD NNUE inference, 10-core AdamW+SWA training, and the SPRT match runner — is written exclusively in Blood `0.0.30`. Zero external libraries, zero FFI, zero runtime dependencies. |
| **Compile-Time Capability Isolation** | Blood's [`engine/package.blood`](engine/package.blood) enforces `caps: [.Fs, .Env, .Stdio, .Clock, .Scheduler]`. Both `.Process` and `.Net` are statically absent: the compiler guarantees the engine cannot invoke external binaries or touch the network. |
| **Original `RNUE0002` Neural Evaluation** | `HalfKA_hm (6,144 → 384 SCReLU → 8)` (`4.51 MiB`, `2.36M` params) trained entirely from scratch on 1 billion self-play positions in pure Blood. Evaluates in **`41 ns`** on Apple M4 NEON (faster than classical eval) with bit-exact `i64` scalar oracle parity. |
| **Elite Selective Search & Lazy SMP** | 4-way 64-byte lockless atomic transposition table, 4-stage lazy move ordering, 4-term residual-gravity CorrHist, 4-ply ContHist, singular/double extensions, ProbCut, and race-free Lazy SMP scaling up to 16 threads (`51/51` TSan verified). |
| **Battle-Tested Against Stockfish 19** | Calibrated past **3100+ Elo** against Stockfish 19 with zero protocol incidents or time forfeits across hundreds of verified games, and holds unrestricted 4-thread Stockfish 19 to draws on equal hardware. |
| **Portable Native Speed** | Tuned with LTO + PGO on Apple Silicon (M4) while containing **zero** OS- or architecture-specific tokens — compiles natively to Apple Silicon, Windows `x86_64`, and Linux using portable `std.simd` and `std.sync`. |

---

## Quickstart

### Try Regicide in Google Colab

[Open the CPU notebook](https://colab.research.google.com/github/Adolanium/regicide/blob/main/notebooks/Regicide.ipynb) to build Regicide in your browser. The default run checks the engine and bundled network. You can then import self-play data or generate your own, fine-tune a copy of the network, save it to Google Drive and play paired matches against the original.

Training requires explicit confirmation. The [notebook](notebooks/Regicide.ipynb) uses Python to launch the Blood tools. Choose a CPU runtime. Switching to a GPU or TPU won’t accelerate this trainer.

### Build locally

Requires **Blood `0.0.30`** (pinned in [`workspace.blood`](workspace.blood)) and a standard platform C linker (Apple Clang 17+ on macOS). A newer Blood may refuse the older pin; if it does, set `BLOOD_TOOLCHAIN=0.0.30`.

### 1. Build

```sh
# Apple Silicon (M4 tuned)
BLOOD_CPU=apple-m4 blood build regicide.main -o ./regicide --opt=3 --lto=full

# Portable native build (macOS / Windows x86_64 / Linux)
blood build regicide.main -o ./regicide --opt=3 --lto=full
```

> Want peak speed (about 3% more NPS on Apple M4)? See the 4-line [Profile-Guided Optimization (PGO) build guide](docs/uci.md#profile-guided-optimization-pgo-build).

### 2. Play in Any Chess GUI

Point **En Croissant**, **BanksiaGUI**, **Nibbler**, **Cute Chess**, or **Arena** directly at `./regicide`. On interactive startup, Regicide automatically loads [`data/regicide.rnue`](data/regicide.rnue) and runs completely offline.

### 3. Verify Locally

```sh
./regicide --version
./regicide --bench-nnue
./regicide --eval-file data/regicide.rnue --bench 12 3
```

---

## Ecosystem

Regicide ships as a three-member Blood workspace ([`workspace.blood`](workspace.blood)):

| Member | Binary / Role | Capabilities | Description |
|---|---|---|---|
| [**`core/`**](core/package.blood) | Library | `.Fs` `.Clock` `.Scheduler` | Bitboards, Hyperbola Quintessence movegen, SEE, classical & `RNUE0002` NNUE eval, 4-way atomic TT, PVS search, Lazy SMP. |
| [**`engine/`**](engine/package.blood) | `./regicide` | `.Fs` `.Env` `.Stdio` `.Clock` `.Scheduler` | Standalone UCI chess engine and benchmark CLI. Statically isolated from `.Process` and `.Net`. |
| [**`harness/`**](harness/package.blood) | `./regicide_match` | `.Fs` `.Env` `.Stdio` `.Clock` `.Process` `.Random` `.Net` `.Scheduler` | Resumable paired UCI match runner, pentanomial SPRT/CI statistics, distributed self-play, and 10-core SWA NNUE trainer. |

---

## Documentation

All deep technical specifications, benchmarks, match logs, and CLI references are organized in [`docs/`](docs/):

- [**Distributed CPU Self-Play**](docs/distributed-selfplay.md) — Generate datasets with local or remote workers, recover interrupted work, and merge results offline. Experimental.
- [**Benchmarks & Playing Strength**](docs/benchmarks.md) — Perft throughput, NNUE micro-benchmarks, M4 1T/4T/8T SMP scaling, complete M2→M14 Elo ladder, and all Stockfish 19 calibration & full-strength match tables.
- [**Engine Architecture**](docs/architecture.md) — Capability boundaries, module map, search heuristics, 4-way lockless atomic TT, Lazy SMP design, and cross-platform portability.
- [**NNUE Specification & Provenance**](docs/nnue.md) — `RNUE0002` (`L1=384`) architecture, overflow-free exact-integer SCReLU proof, binary `.rnue` format, complete 7-architecture ablation study, and 1-billion-position training lineage.
- [**UCI Protocol, Build & CLI Guide**](docs/uci.md) — GUI setup, UCI commands & options (`Hash`, `Threads`, `EvalFile`, `UseNNUE`, `Move Overhead`), PGO build steps, engine CLI flags, and `regicide_match` manual.
- [**Experiment Ledger**](docs/experiments.md) — Chronological record (`E0`–`E24`) of every merged improvement and rejected ablation across all milestones.
- [**Baseline & Hardware Probe**](docs/baseline.md) — Reference Apple M4 host specs, Blood `0.0.24` primitive disassembly verification, and Stockfish 19 (`sf_19`) binary provenance.

## License

The [MIT License](LICENSE) covers Regicide’s source code, training pipeline, documentation, and pretrained neural network weights ([`data/regicide.rnue`](data/regicide.rnue)). You can use, modify, retrain, and redistribute the network, including commercially. Include the copyright and permission notices with all copies or substantial portions.

---

<div align="center">

*Independently designed and trained from scratch in 100% Blood — zero copied code, tables, or external weights.*

</div>
