<div align="center">

# ♔ REGICIDE

### A standalone, 3100+ Elo UCI chess engine & neural training suite written from scratch in 100% pure Blood.

[![Language](https://img.shields.io/badge/Language-100%25%20Blood%200.0.24-8B1E24?style=for-the-badge)](workspace.blood)
[![Version](https://img.shields.io/badge/Release-v1.0.0-1C1C1E?style=for-the-badge)](core/src/lib.blood)
[![NNUE](https://img.shields.io/badge/NNUE-RNUE0002%20(L1%3D384)-B8860B?style=for-the-badge)](docs/nnue.md)
[![Foreign Code](https://img.shields.io/badge/Foreign%20Code-0%20Lines-2E7D32?style=for-the-badge)](docs/architecture.md)
[![Platforms](https://img.shields.io/badge/Platforms-macOS%20arm64%20%C2%B7%20Windows%20%C2%B7%20Linux-3A3A3C?style=for-the-badge)](docs/uci.md)

[Quickstart](#quickstart) · [Highlights](#why-regicide) · [At a Glance](#performance-at-a-glance) · [Ecosystem](#ecosystem) · [Documentation](#documentation)

</div>

---

**Regicide** is a ground-up chess engine, quantized neural evaluator, self-play data generator, 10-core NNUE trainer, and statistical match harness — authored entirely in **14,658 lines of pure Blood** with zero C/C++/Rust/Python dependencies, zero `unsafe` or `extern` blocks, and zero handwritten assembly.

Built to prove what Blood can achieve under uncompromising systems-engineering constraints, Regicide pairs bit-exact SIMD neural evaluation (`RNUE0002`, trained from zero on **16.52 million** original self-play positions) with a lockless multi-threaded search that holds **Full-Strength 4-Thread Stockfish 19** to draws on equal hardware.

---

## Why Regicide

| | |
|---|---|
| **100% Pure Blood, Zero Foreign Code** | Every line of executable code — bitboard movegen, selective search, Lazy SMP, SIMD NNUE inference, 10-core AdamW+SWA training, and the SPRT match runner — is written exclusively in Blood `0.0.24`. Zero external libraries, zero FFI, zero runtime dependencies. |
| **Compile-Time Capability Isolation** | Blood's [`engine/package.blood`](engine/package.blood) enforces `caps: [.Fs, .Env, .Stdio, .Clock, .Scheduler]`. Both `.Process` and `.Net` are statically absent: the compiler guarantees the engine cannot invoke external binaries or touch the network. |
| **Original `RNUE0002` Neural Evaluation** | `HalfKA_hm (6,144 → 384 SCReLU → 8)` (`4.51 MiB`, `2.36M` params) trained entirely from scratch in Blood on 16.52M self-play positions. Runs in **`42–53 ns`** on Apple M4 NEON (faster than classical eval) with bit-exact `i64` scalar oracle parity. |
| **Elite Selective Search & Lazy SMP** | 4-way 64-byte lockless atomic transposition table, 4-stage lazy move ordering, 4-term residual-gravity CorrHist, 4-ply ContHist, singular/double extensions, ProbCut, and race-free Lazy SMP scaling up to 16 threads (`51/51` TSan verified). |
| **Verified Against Stockfish 19** | Calibrated at **`~3050–3113+ Elo`** on Stockfish 19's `UCI_Elo` scale (`0` protocol incidents across hundreds of games) and holds **Full-Strength 4T Stockfish 19** to **`25%` draws (`0/2/6`)** on identical threads, hash, and clock. |
| **Portable Native Speed** | Tuned with LTO + PGO on Apple Silicon (M4) while containing **zero** OS- or architecture-specific tokens — compiles natively to Apple Silicon, Windows `x86_64`, and Linux using portable `std.simd` and `std.sync`. |

---

## Performance at a Glance

Measured on native Apple M4 (`macOS arm64`, Blood `0.0.24`, `--opt=3 --lto=full --pgo`). Full tables, confidence intervals, SMP curves, and Stockfish 19 match logs live in [**docs/benchmarks.md**](docs/benchmarks.md).

| Metric | Measured Result | Context | Reference |
|---|---:|---|---|
| **Playing Strength** | **`~3050–3113+ Elo`** | Calibrated vs `Stockfish 19` (`UCI_Elo=3000/3150/3190`) | [Benchmarks](docs/benchmarks.md#6-stockfish-19-calibration--equal-resource-matches) |
| **vs Full-Strength Stockfish 19** | **`25.0%` Draws (`0/2/6`)** | 4T vs 4T, `5s + 0.1s`, `Hash=256 MiB`, `--confirm`, `0` incidents | [Benchmarks](docs/benchmarks.md#62-equal-resource-matches-vs-full-strength-stockfish-19) |
| **NNUE Forward Pass** | **`42–53 ns`** | `RNUE0002` (`L1=384`, `4.51 MiB`), M4 NEON, bit-exact oracle match | [NNUE Spec](docs/nnue.md#2-shipped-architecture-rnue0002--screlu-384) |
| **Multi-Core Search Speed** | **`15.72 MNPS`** *(peak `22.16`)* | 8T `d=14` (`RNUE0002 L1=384`; `22.16 MNPS` peak on `L1=256`) | [Benchmarks](docs/benchmarks.md#4-search-throughput--multi-core-smp-scaling) |
| **Move Generation (Perft)** | **`548.7 MNPS`** | Kiwipete d5 (`193.7M` nodes in `352 ms`), 1T Hyperbola Quintessence | [Benchmarks](docs/benchmarks.md#2-move-generation--perft-throughput) |
| **Self-Play Training Corpus** | **`16.52M` Positions** | 220k pure-NNUE games (`255k` total) generated & trained in 100% Blood | [NNUE Spec](docs/nnue.md#41-self-play-corpora-generated-1652m-deduplicated-pure-nnue-positions) |

---

## Quickstart

Requires **Blood `0.0.24`** (automatically selected via [`workspace.blood`](workspace.blood)) and a standard platform C linker.

### 1. Build

```sh
# Apple Silicon (M4 tuned)
BLOOD_CPU=apple-m4 blood build regicide.main -o ./regicide --opt=3 --lto=full

# Portable native build (macOS / Windows x86_64 / Linux)
blood build regicide.main -o ./regicide --opt=3 --lto=full
```

> Want peak speed (+12–35% NPS)? See the 4-line [Profile-Guided Optimization (PGO) build guide](docs/uci.md#profile-guided-optimization-pgo-build).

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
| [**`harness/`**](harness/package.blood) | `./regicide_match` | `.Fs` `.Env` `.Stdio` `.Clock` `.Process` `.Random` `.Scheduler` | Resumable paired UCI match runner, pentanomial SPRT/CI statistics, self-play datagen, and 10-core SWA NNUE trainer. |

---

## Documentation

All deep technical specifications, benchmarks, match logs, and CLI references are organized in [`docs/`](docs/):

- [**Benchmarks & Playing Strength**](docs/benchmarks.md) — Perft throughput, NNUE micro-benchmarks, M4 1T/4T/8T SMP scaling, complete M2→M14 Elo ladder, and all Stockfish 19 calibration & full-strength match tables.
- [**Engine Architecture**](docs/architecture.md) — Capability boundaries, module map (`31` files / `14,658` LOC), search heuristics, 4-way lockless atomic TT, Lazy SMP design, and cross-platform portability.
- [**NNUE Specification & Provenance**](docs/nnue.md) — `RNUE0002` (`L1=384`) architecture, overflow-free exact-integer SCReLU proof, binary `.rnue` format, complete 7-architecture ablation study, and 16.52M-position training lineage.
- [**UCI Protocol, Build & CLI Guide**](docs/uci.md) — GUI setup, UCI commands & options (`Hash`, `Threads`, `EvalFile`, `UseNNUE`, `Move Overhead`), PGO build steps, engine CLI flags, and `regicide_match` manual.
- [**Experiment Ledger**](docs/experiments.md) — Chronological record (`E0`–`E20`) of every merged improvement and rejected ablation across all milestones.
- [**Baseline & Hardware Probe**](docs/baseline.md) — Reference Apple M4 host specs, Blood `0.0.24` primitive disassembly verification, and Stockfish 19 (`sf_19`) binary provenance.

---

<div align="center">

*Independently designed and trained from scratch in 100% Blood — zero copied code, tables, or external weights.*

</div>
