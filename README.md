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
- `data/` — Development opening suite (`openings_dev.epd`) and default trained 100%-Blood NNUE weights (`regicide.rnue`, `RNUE0001` Gen 5 Pure5 48ep `lambda=0.05` SWA, SHA-256 `809501b85240...`).

## Quickstart (macOS arm64)

Requires pinned Blood `0.0.24` (pinned in `workspace.blood`) and Xcode Command Line Tools (Clang 16+).

```sh
# Type-check and lint the workspace
blood check && blood lint

# Run all tests in release mode (probe + perft + 10,200-position differential oracle)
blood test --release

# Build native Apple M4 release executables (optional 2-step PGO adds +12–35% NPS)
BLOOD_CPU=apple-m4 blood build regicide.main -o ./regicide --opt 3 --lto full
BLOOD_CPU=apple-m4 blood build harness.main -o ./regicide_match --opt 3 --lto full

# Optional Profile-Guided Optimization (PGO) build for peak Apple M4 throughput
mkdir -p /tmp/regicide_pgo
BLOOD_CPU=apple-m4 blood build regicide.main -o /tmp/regicide_pgo/gen --opt 3 --lto full --pgo generate=/tmp/regicide_pgo
/tmp/regicide_pgo/gen --eval-file data/regicide.rnue --bench 13 1 > /dev/null
xcrun llvm-profdata merge -o /tmp/regicide_pgo/merged.profdata /tmp/regicide_pgo/*.profraw
BLOOD_CPU=apple-m4 blood build regicide.main -o ./regicide --opt 3 --lto full --pgo use=/tmp/regicide_pgo/merged.profdata
rm -rf /tmp/regicide_pgo

# Run M4 hardware primitive probe, NNUE micro-bench, multi-phase 1T & SMP search bench, sliding-attack bench, and perft
./regicide --probe
./regicide --bench-nnue
./regicide --bench 10 3
./regicide --eval-file data/regicide.rnue --bench 12 3
./regicide --eval-file data/regicide.rnue --bench-smp 14 4 1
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

- **Stage:** M13 (Elite Search v4 — QSearch TT stand-pat refinement, mate-distance pruning, `ply-4` improving fallback, fail-low cutoff history boost, depth-scaled improving RFP, TT-upper NMP guard, single-move clock saver, root TT store, root node-count ordering & `1.5×` aspiration widening — `+35.4%` faster 8-way parallel-reduction 10-core Blood trainer, Gen 6 `56k @ 18k` M12 corpus (`4.12M` pos → `16.52M` total pure-NNUE), & `RNUE0002-SDOT` native ARM64 `sdot.4s` MLP ablation — **`+13.58 Elo`** (`26/81/21`, `0` double-losses out of 64 pairs!) over M12 at a new all-time Apple M4 record **`4.57 MNPS` d12** (`538 ms`, `-4.6%` nodes), and held **Full-Strength 4T Stockfish 19** to **`0/2/6`** (`25.0%` draws — 273-ply White French draw & 62-ply Black Grünfeld repetition draw, `0` incidents)).
- **Host:** Apple M4 (4P + 6E cores), 32 GiB RAM, macOS 27.3.1 (arm64).
- **Toolchain:** `blood 0.0.24 (store vintage #e480e909)` pinned in `workspace.blood`.
- **Perft Throughput (1T, M4, `BLOOD_CPU=apple-m4 --opt 3 --lto full`):**
  - Startpos d6 (`119,060,324` nodes): `312 ms` (`380.7 MNPS`)
  - Kiwipete d5 (`193,690,690` nodes): `352 ms` (`548.7 MNPS`, ARM64 `rbit`/`rev` Hyperbola Quintessence; beats 841 KiB Plain Magic at `533.7 MNPS` with `0.15 ms` vs `121.2 ms` init)
- **NNUE Micro-Benchmark (`./regicide --bench-nnue`, Kiwipete, M4 NEON, bit-exact with scalar oracle):**
  - `simd_forward_only_ns = 28 ns` (**2.1× faster than `eval_classical` at `59 ns`**, `ipc = 6.67`, zero inner-loop bounds traps), `inc_make_eval_unmake_ns = 74 ns` (4-bank disjoint `w_even/b_even/w_odd/b_odd`, zero `_memcpy`, `apply_delta_simd` frame `384 B` down from `3,792 B`), `cold_refresh_both_ns = 38 ns` warm Finny hit (down from `339 ns`, **8.9× faster**), `scalar_full_oracle_ns = 1,560 ns`.
- **Search Benchmarks (`BLOOD_CPU=apple-m4 --opt 3 --lto full --pgo`, `data/regicide.rnue`, 16 multi-phase positions):**
  - **M7.1 1T NNUE (`--bench 12 3`, `Hash=16`):** `4.40–4.54 MNPS` (`575–611 ms`; vs M6 `783 ms` / `3.18 MNPS` = **`+38–43%` faster**)
  - **M7.1 1T NNUE (`--bench-smp 14 1 1`, `Hash=64`):** `6,618,699` nodes (**`-12.9%` fewer nodes** than M7 `7,601,081`) in **`1,857 ms`** (vs M7 `2,120 ms` = **`+14.2%` faster time-to-depth 14**)
  - **M7.1 4T NNUE (`--bench-smp 14 4 1`, `Hash=64`):** `12,393,674` nodes (**`-18.7%` fewer nodes** than M7 `15,250,560`) in **`1,081 ms`** (`910 ms` / `14.61 MNPS` peak)
  - **M7 8T Peak Throughput (`--bench-smp 14 8 1`, `Hash=64`):** up to **`20.82 MNPS`** (`874–884 ms`, `2.40×` TTD / `5.81×` NPS)
- **Measured Strength Ladder (paired color-reversed openings, `0` incidents unless noted):**
  - **`Regicide-M13` vs `Regicide-M12` (1T & 4T, `1.5+0.04`):** 1T (`64p/128g`, `Hash=16`): **`26/81/21`** (`51.95%`, `penta=[0,16,30,15,3]`, **`+13.58 Elo`**, `0` double-losses, `63.28%` draws); 4T (`24p/48g`, `Hash=64`, `--confirm`): `8/31/9` (`48.96%`, `64.58%` draws, `0` incidents)
  - **`Regicide-M13` vs Full-Strength `Stockfish 19` (4T, `5+0.1`, `Hash=256`, `--confirm`, `4p/8g`):** **`0/2/6`** (`12.50%`, **`25.00%` draws** — 273-ply White French draw & 62-ply Black Grünfeld draw, `-338.04 Elo`, `0` incidents); 1T vs `SF19-Elo3150` (`3+0.06`, `24p/48g`, `Hash=64`): `6/23/19` (`36.46%`, `0` incidents)
  - **`Regicide-M12` vs `Regicide-M11` (1T & 4T, `1.5+0.04`):** 1T (`64p/128g`, `Hash=16`): **`35/63/30`** (`51.95%`, **`+13.58 Elo`**); 4T (`24p/48g`, `Hash=64`, `--confirm`): **`13/28/7`** (`56.25%`, `penta=[0,5,9,9,1]`, **`+43.66 Elo`**, `0` double-losses)
  - **`Regicide-M12 (1T)` Stockfish 19 Elo Calibration (`3+0.06`, `Hash=64`, `24p/48g` each):**
    - vs **`SF19-Elo3150`:** **`11/22/15`** (`45.83%` `[37.21%, 54.45%]`, `penta=[1,7,11,5,0]`, **`-29.02 Elo`** → **`~3121 Elo` at 1T!**, `0` incidents)
    - vs **`SF19-Elo3000`:** **`17/17/14`** (`53.13%`, four 2-0 sweeps, **`+21.74 Elo`**, `0` incidents)
  - **`Regicide-M12` vs Full-Strength `Stockfish 19` (`5+0.1`, `Hash=256`, `--confirm`):** 4T **`0/1/7`** (250-ply Grünfeld 50-move draw, `0` incidents); 1T `0/0/8` (`57–156` plies, `0` incidents)
  - **`Regicide-M11 (Gen 5 Pure5 48ep l=0.05 SWA)` vs `Regicide-M10 (Gen 4)` (1T)** (`1.5+0.04`, 64 pairs / 128 games, `Hash=16`): **`48/59/21`** (`60.55%` `[95% CI: 54.68%, 66.41%]`, `penta=[0,12,21,23,8]`, **`+74.40 Elo` `[95% CI: +32.61, +118.44]`**, `0` double-losses, `0` incidents)
  - **`Regicide-M11 (1T)` Stockfish 19 Elo Calibration (`3+0.06`, `Hash=64`, `24p/48g` each):**
    - vs **`SF19-Elo3000`:** **`18/19/11`** (`57.29%` `[45.86%, 68.72%]`, `penta=[1,5,7,8,3]`, **`+51.03 Elo`** → **`~3051 Elo` at 1T**, `0` incidents)
    - vs **`SF19-Elo3150`:** **`6/19/23`** (`32.29%`, `penta=[5,11,5,2,1]` incl. a 2-0 sweep, `-128.62 Elo` → **`~3021–3051 Elo` 1T**, `0` incidents)
  - **`Regicide-M11` vs Full-Strength `Stockfish 19` (`5+0.1`, `Hash=256`, `--confirm`):** 1T `0/0/8` (`62–143` plies), 4T `0/0/8` (`47–226` plies), `0` incidents
  - **`Regicide-M10` vs Full-Strength `Stockfish 19` (Equal Resources, `5+0.1`, `Hash=256`, `--confirm`):**
    - **4T vs 4T (`3p/6g`):** **`0/2/4`** (**`16.67%`**, `33.33%` draws — 119-ply White draw & 255-ply Black draw to bare kings, **`-279.59 Elo`**, `0` incidents)
    - **1T vs 1T (`4p/8g`):** **`0/1/7`** (`6.25%` — 212-ply Black 50-move draw, `-470.44 Elo`, `0` incidents)
  - **`Regicide-M10 (1T)` vs `Stockfish 19 (UCI_Elo=3000)`** (`3+0.06`, 24 pairs / 48 games, `Hash=64`): **`19/14/15`** (`54.17%` `[42.66%, 65.68%]`, `penta=[2,4,8,8,2]`, **`+29.02 Elo`** → **`~3029 Elo` at 1T**, `0` incidents)
  - **`Regicide-M10` vs `Regicide-M9` (1T)** (`1.5+0.04`, 64 pairs / 128 games, `Hash=16`): **`38/70/20`** (`57.03%` `[95% CI: 51.20%, 62.86%]`, `penta=[2,11,22,25,4]`, **`+49.18 Elo` `[95% CI: +8.34, +91.43]`**, `0` time losses, `0` incidents)
  - **`Regicide-M10` vs `Regicide-M9` (4T)** (`1.5+0.04`, 24 pairs / 48 games, `Hash=64`, `--confirm`): **`13/26/9`** (`54.17%`, `penta=[1,5,8,9,1]`, **`+29.02 Elo`**, `0` incidents)
  - **`Regicide-M9 (Gen 4 Pure+FT34 SWA)` vs `Regicide-M8 (Gen 3 Pure)` (1T)** (`1.5+0.04`, 64 pairs / 128 games, `Hash=16`): **`48/54/26`** (`58.59%` `[95% CI: 52.38%, 64.81%]`, `penta=[1,12,24,18,9]`, **`+60.31 Elo` `[95% CI: +16.53, +106.09]`**, `0` time losses, `0` incidents)
  - **`Regicide-M9` Stockfish 19 Elo Calibration (`3+0.06`):** 1T vs `SF19-Elo3000` (`Hash=64`, 16p/32g, NNUE-PGO): `5/15/12` (`39.06%`, `46.88%` draws, `-77.25 Elo`, `0` incidents); 4T vs `SF19-Elo3150` (`Hash=128`, 12p/24g): `3/12/9` (`37.50%`, `50.00%` draws, `-88.74 Elo`, `0` incidents -> `~3061 Elo` 4T)
  - **`Regicide-M9` vs Full-Strength `Stockfish 19` (1T & 4T)** (`5+0.1`, `Hash=256`, `--confirm`): 1T `0/0/8` (`67–139` plies, `0` incidents); 4T `0/0/6` (`67–155` plies, `0` incidents)
  - **`Regicide-M8 (Gen 3 Pure)` vs `Regicide-M7.1 (Gen 1)` (1T)** (`1.5+0.04`, 32 pairs / 64 games, `Hash=16`): **`29/28/7`** (`67.19%` `[95% CI: 59.45%, 74.93%]`, `penta=[0,3,9,15,5]`, **`+124.50 Elo` `[95% CI: +66.43, +190.20]`**, `0` time losses, `0` incidents)
  - **`Regicide-M8 (Gen 3 Pure)` vs `Regicide-M8 (Gen 2 All)` (1T)** (`1.5+0.04`, 24 pairs / 48 games, `Hash=16`): **`17/20/11`** (`56.25%` `[45.35%, 67.15%]`, `penta=[1,4,10,6,3]`, **`+43.66 Elo`**, `0` incidents)
  - **`Regicide-M8 (Gen 2 All)` vs `Regicide-M7.1 (Gen 1)` (1T)** (`1.5+0.04`, 24 pairs / 48 games, `Hash=16`): **`20/19/9`** (`61.46%` `[52.13%, 70.79%]`, `penta=[0,4,7,11,2]`, **`+81.06 Elo` `[+14.81, +153.75]`**, `0` incidents)
  - **`Regicide-M8` vs `Stockfish 19` (1T & 4T)** (`5+0.1`, `Hash=256`, `--confirm`): 1T `0/0/8` (`79–145` plies, `0` incidents); 4T `0/0/6` (`66–182` plies, `0` incidents)
  - **`Regicide-M7.1` vs `Regicide-M7` (1T)** (`1.5+0.04`, 32 pairs / 64 games, `Hash=16`): **`16/41/7`** (`57.03%` `[95% CI: 51.32%, 62.75%]`, `penta=[0,2,20,9,1]`, **`+49.18 Elo` `[95% CI: +9.14, +90.58]`**, `0` time losses, `0` incidents)
  - **`Regicide-M7.1-4T` vs `Regicide-M7-4T`** (`1.5+0.04`, 16 pairs / 32 games, `Hash=64`, `--confirm`): **`8/18/6`** (`53.13%` `[95% CI: 42.39%, 63.86%]`, `penta=[0,4,6,6,0]`, **`+21.74 Elo` `[-53.33, +98.93]`**, `0` time losses, `0` incidents)
  - **`Regicide-M7-4T` vs `Regicide-M7-1T`** (`1.5+0.04`, 24 pairs / 48 games, `Hash=64`, `--confirm`): **`20/23/5`** (`65.63%` `[95% CI: 55.87%, 75.38%]`, `penta=[0,3,7,10,4]`, **`+112.33 Elo` `[95% CI: +41.00, +194.35]`**, `0` time losses, `0` incidents)
  - **`Regicide-M7-4T` vs `Stockfish 19 (4T)`** (`5+0.1`, 3 pairs / 6 games, `Threads=4`, `Hash=256`, `--confirm`): `0/0/6` (`0.00%`, `0` time losses, `0` incidents)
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

- `Hash` (`spin`, default `16`, min `1`, max `2048`): Lockless atomic transposition table size in MiB (4-way 64-byte XOR-verified buckets with `tt_pv` flag).
- `Clear Hash` (`button`): Clears the transposition table and search heuristics immediately.
- `Threads` (`spin`, default `1`, min `1`, max `16`): Multi-threaded Lazy SMP worker count (`1` = exact deterministic reference mode; `2..16` share the lockless atomic TT and zero-copy read-only NNUE weights).
- `Move Overhead` (`spin`, default `15`, min `0`, max `5000`): Safety reserve in milliseconds subtracted from remaining clock per move.
- `EvalFile` (`string`): Path to a checksummed `.rnue` neural network file (`data/regicide.rnue` auto-loaded on interactive startup when present; `--eval-file PATH` enforces strict loud startup validation).
- `UseNNUE` (`check`): Toggle neural evaluation on/off (falls back cleanly to tapered classical evaluation when `false`).

## Connecting to a UCI GUI

Point any standard UCI chess GUI (e.g., En Croissant, BanksiaGUI, Nibbler, Cute Chess) directly at the native executable `./regicide` (built with `BLOOD_CPU=apple-m4 blood build regicide.main -o ./regicide --opt 3 --lto full`). It runs completely offline with zero external dependencies.
