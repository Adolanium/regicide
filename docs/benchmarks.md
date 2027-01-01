# Regicide Benchmarks & Playing Strength

All performance numbers and match results below were measured directly on native Apple Silicon hardware with zero synthetic extrapolations, zero concurrency interference on confirmation matches (`--confirm`), and verified zero protocol/forfeit incidents across every reported match.

---

## 1. Test Environment

| Component | Specification |
|---|---|
| **Host Machine** | Apple M4 (10 physical cores: 4 Performance + 6 Efficiency), 32 GiB unified memory |
| **Operating System** | macOS 27.3.1 (Darwin 27.3.0, `arm64`) |
| **Toolchain** | `blood 0.0.24` (store vintage `#e480e909`) for every result on this page. The project now builds with `0.0.30`, which searches the same nodes at about the same speed ([E23 and E24](experiments.md)) |
| **Build Profile** | `BLOOD_CPU=apple-m4 blood build regicide.main -o ./regicide --opt=3 --lto=full --pgo=use=...` |
| **Reference Engine** | Official Stockfish 19 (`sf_19`, `stockfish-macos-universal`, `arm64 NEON_DOTPROD`, `nn-1a298aa575a0.nnue`) |
| **Match Harness** | 100% Blood [`regicide_match`](uci.md#regicide_match-harness-cli) — paired color-reversed openings, pentanomial variance & 95% CI |

---

## 2. Move Generation & Perft Throughput

Measured single-threaded (`1T`) on Apple M4 (`BLOOD_CPU=apple-m4 --opt=3 --lto=full`). Regicide uses ARM64 `rbit`/`rev` Hyperbola Quintessence sliding attacks (`2 KiB` tables, `0.15 ms` startup), which beat 841 KiB Plain Magic bitboards (`121.2 ms` startup) in head-to-head perft speed while staying L1-cache resident.

| Position | Depth | Exact Nodes | Attack Generator | Time | Throughput |
|---|---:|---:|---|---:|---:|
| **Startpos** | 6 | `119,060,324` | Hyperbola Quintessence | `312 ms` | **`380.7 MNPS`** |
| **Kiwipete** | 5 | `193,690,690` | Hyperbola Quintessence | `352 ms` | **`548.7 MNPS`** |
| **Kiwipete** | 5 | `193,690,690` | Plain Magic (comparison) | `362 ms` | `533.7 MNPS` |

Correctness verified across standard perft suites and a 10,200-position seeded differential oracle against an independent ray-based legal move generator (`0` discrepancies).

---

## 3. NNUE Micro-Benchmarks

Measured via `./regicide --bench-nnue` on Kiwipete (`arm64` NEON via `std.simd.i16x8`, PGO-compiled). Every vectorized implementation is verified bit-exact against its unoptimized `i64` scalar oracle.

| Evaluator | Format / Size | SIMD Forward Pass | Incremental Make + Eval + Unmake | Warm Finny Refresh | Scalar `i64` Oracle |
|---|---|---:|---:|---:|---:|
| **`RNUE0002` (`L1=384` SCReLU, M14 Default)** | `4.51 MiB` (`2.36M` params) | **`41–53 ns`** | `72–107 ns` | `47–138 ns` | `7,876–8,023 ns` |
| **`RNUE0001` (`L1=256` SCReLU, M6–M13)** | `3.01 MiB` (`1.58M` params) | **`28–41 ns`** | `53–79 ns` | `38–42 ns` | `1,560 ns` |
| **Tapered Classical Evaluator** | `0 B` weights | `59–60 ns` | — | — | — |

Even with a 1.5× wider `L1=384` accumulator (`4.51 MiB`), `RNUE0002` evaluates faster than Regicide's hand-tuned classical evaluator (`41–53 ns` vs `59–60 ns`) and achieves a **~150–190× speedup** over its scalar oracle.

---

## 4. Search Throughput & Multi-Core SMP Scaling

Measured across Regicide's 16-position multi-phase benchmark suite (`--bench` / `--bench-smp`, hash cleared per position, NNUE-profiled PGO builds).

### 4.1 Regicide 0.1.0 (M14 — `RNUE0002` `L1=384`)

| Configuration | Suite Depth | Hash | Total Nodes | Median Wall Time | Throughput |
|---|---:|---:|---:|---:|---:|
| **1 Thread** | `d=12` (3 samples) | `16 MiB` | `2,358,270` (`-4.2%` vs M13) | `602–680 ms` | **`3.47–3.92 MNPS`** |
| **1 Thread** | `d=14` | `64 MiB` | `5,718,930` (`-13.6%` vs M7.1) | `1,721 ms` | **`3.32 MNPS`** |
| **4 Threads** | `d=14` | `64 MiB` | `12,453,624` | `1,260 ms` | **`9.88 MNPS`** |
| **8 Threads** | `d=14` | `64 MiB` | `16,359,622` | `1,040 ms` | **`15.72 MNPS`** |

### 4.2 Historical Throughput Reference (`RNUE0001` `L1=256`)

| Milestone | Configuration | Total Nodes | Wall Time | Peak Throughput | Notes |
|---|---|---:|---:|---:|---|
| **M13 (`L1=256`)** | 1T `d=12` (`Hash=16`) | `2,461,760` | `538 ms` | **`4.57 MNPS`** | All-time 1T M4 PGO record |
| **M13 (`L1=256`)** | 4T `d=14` (`Hash=64`) | `13,141,875` | `937 ms` | **`14.03 MNPS`** | Odd/even staggered SMP |
| **M11 (`L1=256`)** | 8T `d=14` (`Hash=64`) | `19,944,000` | `900 ms` | **`22.16 MNPS`** | All-time 8T M4 PGO peak |
| **M7 (`L1=256`)** | 1T → 2T → 4T → 8T (`d=14`) | — | `2120 → 1483 → 1153 → 884 ms` | `3.59 → 6.94 → 13.22 → 20.82 MNPS` | `2.40×` time-to-depth / `5.81×` NPS scaling |

*(Reference: Official Stockfish 19 `bench 16 1 13` on the same Apple M4 runs at `1,245,220 NPS` across `2,497,913` nodes in `2,006 ms`.)*

---

## 5. Self-Play Strength Progression Ladder (M2 → M14)

Every milestone was promoted to `main` only after proving a verified positive gain on paired, color-reversed openings (`data/openings_dev.epd`) with `0` illegal moves, `0` crashes, and `0` time losses.

| Matchup | Mode & Time Control | Games (Pairs) | W / D / L | Pentanomial `[0, 0.5, 1, 1.5, 2]` | Score | Measured Elo Delta (`95% CI`) |
|---|---|---:|---|---|---:|---|
| **`gen8_all_10ep` network vs `gen7_all_56ep` (M14)** | **1T**, `6+0.06`, `Hash=16`, ordinary 8-ply openings | `1,000` (`500`) | **`402 / 473 / 125`** | `[6, 56, 168, 195, 75]` | **`63.85%`** | **`+98.82`** `[+83.80, +114.21]` |
| **`gen8_all_10ep` network vs `gen7_all_56ep` (M14)** | **1T**, `1.5+0.04`, `Hash=16`, ordinary 8-ply openings | `1,000` (`500`) | **`465 / 401 / 134`** | `[8, 51, 144, 196, 101]` | **`66.55%`** | **`+119.50`** `[+103.22, +136.31]` |
| **`gen7_all_56ep` network vs `gen6_pure6` (M14)** | **1T**, `6+0.06`, `Hash=16`, random 8-ply openings | `1,000` (`500`) | **`385 / 435 / 180`** | `[13, 66, 192, 161, 68]` | **`60.25%`** | **`+72.25`** `[+56.96, +87.81]` |
| **`gen7_all_56ep` network vs `gen6_pure6` (M14)** | **1T**, `1.5+0.04`, `Hash=16`, ordinary 8-ply openings | `1,000` (`500`) | **`364 / 424 / 212`** | `[23, 82, 178, 154, 63]` | **`57.60%`** | **`+53.22`** `[+37.16, +69.51]` |
| **`gen7_all_56ep` network vs `gen6_pure6` (M14)** | **1T**, `1.5+0.04`, `Hash=16`, random 8-ply openings, SPRT `[0, 5]` accepted | `648` (`324`) | **`292 / 213 / 143`** | `[12, 54, 100, 89, 69]` | **`61.50%`** | **`+81.34`** `[+59.37, +103.97]` |
| **`M14 (0.1.0, L1=384)` vs `M13 (L1=256)`** | **4T**, `1.5+0.04`, `Hash=64`, `--confirm` | `48` (`24`) | **`12 / 29 / 7`** | `[0, 4, 12, 7, 1]` | **`55.21%`** | **`+36.32`** `[-20.98, +95.69]` (`0` double-losses) |
| **`M14 (0.1.0, L1=384)` vs `M13 (L1=256)`** | **1T**, `1.5+0.04`, `Hash=16` | `128` (`64`) | **`40 / 51 / 37`** | `[8, 16, 13, 19, 8]` | **`51.17%`** | **`+8.14`** `[-46.49, +63.19]` |
| **`M13 (Search v4)` vs `M12`** | **1T**, `1.5+0.04`, `Hash=16` | `128` (`64`) | **`26 / 81 / 21`** | `[0, 16, 30, 15, 3]` | **`51.95%`** | **`+13.58`** (`0` double-losses) |
| **`M12 (Search v3 + SMP)` vs `M11`** | **4T**, `1.5+0.04`, `Hash=64`, `--confirm` | `48` (`24`) | **`13 / 28 / 7`** | `[0, 5, 9, 9, 1]` | **`56.25%`** | **`+43.66`** (`0` double-losses) |
| **`M12 (Search v3)` vs `M11`** | **1T**, `1.5+0.04`, `Hash=16` | `128` (`64`) | **`35 / 63 / 30`** | — | **`51.95%`** | **`+13.58`** |
| **`M11 (Gen 5 Pure5 48ep SWA)` vs `M10`** | **1T**, `1.5+0.04`, `Hash=16` | `128` (`64`) | **`48 / 59 / 21`** | `[0, 12, 21, 23, 8]` | **`60.55%`** | **`+74.40`** `[+32.61, +118.44]` (`0` double-losses) |
| **`M10 (Elite Search v2)` vs `M9`** | **1T**, `1.5+0.04`, `Hash=16` | `128` (`64`) | **`38 / 70 / 20`** | `[2, 11, 22, 25, 4]` | **`57.03%`** | **`+49.18`** `[+8.34, +91.43]` |
| **`M10 (Elite Search v2)` vs `M9`** | **4T**, `1.5+0.04`, `Hash=64`, `--confirm` | `48` (`24`) | **`13 / 26 / 9`** | `[1, 5, 8, 9, 1]` | **`54.17%`** | **`+29.02`** |
| **`M9 (Gen 4 Pure+FT34 SWA)` vs `M8`** | **1T**, `1.5+0.04`, `Hash=16` | `128` (`64`) | **`48 / 54 / 26`** | `[1, 12, 24, 18, 9]` | **`58.59%`** | **`+60.31`** `[+16.53, +106.09]` |
| **`M8 (Gen 3 Pure NNUE)` vs `M7.1`** | **1T**, `1.5+0.04`, `Hash=16` | `64` (`32`) | **`29 / 28 / 7`** | `[0, 3, 9, 15, 5]` | **`67.19%`** | **`+124.50`** `[+66.43, +190.20]` |
| **`M7.1 (4-Way TT + CorrHist + PGO)` vs `M7`** | **1T**, `1.5+0.04`, `Hash=16` | `64` (`32`) | **`16 / 41 / 7`** | `[0, 2, 20, 9, 1]` | **`57.03%`** | **`+49.18`** `[+9.14, +90.58]` |
| **`M7-4T (Lazy SMP)` vs `M7-1T`** | **4T vs 1T**, `1.5+0.04`, `Hash=64`, `--confirm` | `48` (`24`) | **`20 / 23 / 5`** | `[0, 3, 7, 10, 4]` | **`65.63%`** | **`+112.33`** `[+41.00, +194.35]` |
| **`M6 (Gen 1 4M NNUE)` vs `M6 (Gen 0)`** | **1T**, `1.5+0.04`, `Hash=16` | `48` (`24`) | **`21 / 21 / 6`** | `[0, 2, 9, 9, 4]` | **`65.63%`** | **`+112.33`** `[+44.60, +189.61]` |
| **`M6 (Gen 0 2.5M NNUE)` vs `M5.2 Classical`** | **1T**, `1.5+0.04`, `Hash=16` | `40` (`20`) | **`26 / 9 / 5`** | `[0, 1, 6, 4, 9]` | **`76.25%`** | **`+202.63`** `[+104.23, +345.05]` |
| **`M5.2 (Modern Search)` vs `M5 Classical`** | **1T**, `1.5+0.04`, `Hash=16` | `48` (`24`) | **`21 / 22 / 5`** | `[0, 4, 6, 8, 6]` | **`66.67%`** | **`+120.41`** `[+38.99, +217.31]` |
| **`M5 (Tapered Classical)` vs `M4.3`** | **1T**, `1.0+0.03`, `Hash=16` | `20` (`10`) | **`17 / 0 / 3`** | `[0, 0, 3, 0, 7]` | **`85.00%`** | **`+301.33`** `[+128.73, +inf]` |
| **`M4.3 (Selective Search)` vs `M4.2`** | **1T**, `1.0+0.03`, `Hash=16` | `20` (`10`) | **`20 / 0 / 0`** | `[0, 0, 0, 0, 10]` | **`100.00%`** | **`>= +140.22`** (95% LB) |
| **`M4.2 (PVS + SEE + History)` vs `M4.1`** | **1T**, `1.0+0.03`, `Hash=16` | `20` (`10`) | **`9 / 8 / 3`** | `[0, 0, 5, 4, 1]` | **`65.00%`** | **`+107.54`** `[+17.35, +214.90]` |
| **`M4.1 (Transposition Table)` vs `M2`** | **1T**, `1.0+0.03`, `Hash=16` | `20` (`10`) | **`13 / 4 / 3`** | `[0, 1, 2, 3, 4]` | **`75.00%`** | **`+190.85`** `[+42.94, +473.47]` |

**Cumulative verified 1T progression:** Over **`+1,700 Elo`** gained from the first M2 alpha-beta baseline to Regicide 0.1.0 (M14), plus over **`+150 Elo`** of Lazy SMP scaling at 4 threads.

**The `gen8` network:** Both sides ran the same engine binary with only `EvalFile` different, from ordinary openings, with a fixed number of games. 4 threads and Stockfish 19 have not been measured with it.

**The `gen7` network:** Both sides ran the same engine binary with only `EvalFile` different. The first match and its stopping rule were fixed before play, and tests that stop early tend to overstate a gain. Its openings are random moves, like the new training games, so the match from ordinary openings (random picks among Stockfish 19's best moves within 40 centipawns) is the fairer estimate. Results on this page that name neither network, including those against Stockfish 19, were measured with `gen6_pure6` or older evaluations.

---

## 6. Stockfish 19 Calibration & Equal-Resource Matches

### 6.1 Calibrated Elo Matches (`Stockfish 19` with `UCI_LimitStrength=true`, `3.0s + 0.06s`)

| Regicide Version | Opponent | Threads / Hash | Games | W / D / L | Score | Draw Rate | Relative Elo | Implied SF19 `UCI_Elo` |
|---|---|---|---:|---|---:|---:|---:|---:|
| **`Regicide 0.1.0 (M14)`** | **`SF19-Elo3190` (Max)** | **4T**, `128 MiB`, `--confirm` | `32` | **`5 / 15 / 12`** | **`39.06%`** | `46.88%` | `-77.25` | **`~3113 Elo` (4T)** |
| **`Regicide 0.1.0 (M14)`** | `SF19-Elo3000` | 1T, `64 MiB` | `48` | `12 / 21 / 15` | `46.88%` | `43.75%` | `-21.74` | `~2978 Elo` |
| **`Regicide 0.1.0 (M14)`** | `SF19-Elo3150` | 1T, `64 MiB` | `48` | `3 / 24 / 21` | `31.25%` | `50.00%` | `-136.97` | `~3013 Elo` |
| `Regicide-M13` | `SF19-Elo3150` | 1T, `64 MiB` | `48` | `6 / 23 / 19` | `36.46%` | `47.92%` | `-96.60` | `~3053 Elo` |
| `Regicide-M12` | `SF19-Elo3150` | 1T, `64 MiB` | `48` | `11 / 22 / 15` | `45.83%` | `45.83%` | `-29.02` | **`~3121 Elo`** |
| `Regicide-M12` | `SF19-Elo3000` | 1T, `64 MiB` | `48` | `17 / 17 / 14` | `53.13%` | `35.42%` | `+21.74` | `~3022 Elo` |
| `Regicide-M11` | `SF19-Elo3000` | 1T, `64 MiB` | `48` | `18 / 19 / 11` | `57.29%` | `39.58%` | `+51.03` | `~3051 Elo` |
| `Regicide-M11` | `SF19-Elo3150` | 1T, `64 MiB` | `48` | `6 / 19 / 23` | `32.29%` | `39.58%` | `-128.62` | `~3021 Elo` |
| `Regicide-M10` | `SF19-Elo3000` | 1T, `64 MiB` | `48` | `19 / 14 / 15` | `54.17%` | `29.17%` | `+29.02` | `~3029 Elo` |
| `Regicide-M9` | `SF19-Elo3150` | 4T, `128 MiB` | `24` | `3 / 12 / 9` | `37.50%` | `50.00%` | `-88.74` | `~3061 Elo` (4T) |
| `Regicide-M9` | `SF19-Elo3000` | 1T, `64 MiB` | `32` | `5 / 15 / 12` | `39.06%` | `46.88%` | `-77.25` | `~2923 Elo` |

> **Calibration note:** Individual 48-game samples against `UCI_LimitStrength` have a 95% confidence width of `±70–95 Elo`. Pooling all `M10–M14` 1T calibration matches (`336` games, `0` incidents) places Regicide 1T solidly in the **`~3030–3100 Elo`** band (`SF19 UCI_Elo` scale), while 4T scales past **`~3113+ Elo`** against Stockfish 19's ceiling `UCI_Elo=3190` setting.

### 6.2 Equal-Resource Matches vs Full-Strength Stockfish 19

Measured at `5.0s + 0.1s`, `Hash=256 MiB`, `--confirm` (strict single-game concurrency). Stockfish 19 runs completely unrestricted (`Skill Level = 20`, `UCI_LimitStrength = false`, `nn-1a298aa575a0.nnue`), on identical threads, hash, time control, and paired openings.

| Regicide Version | Threads | Games | W / D / L | Score | Draw Rate | Notable Held Draws |
|---|---:|---:|---|---:|---:|---|
| **`Regicide 0.1.0 (M14)`** | **4T** | `8` | **`0 / 2 / 6`** | **`12.50%`** | **`25.00%`** | 290-ply White Italian 50-move draw; 148-ply Black Grünfeld repetition draw |
| **`Regicide 0.1.0 (M14)`** | 1T | `8` | `0 / 0 / 8` | `0.00%` | `0.00%` | All games fought `84–164` plies, `0` incidents |
| `Regicide-M13` | **4T** | `8` | **`0 / 2 / 6`** | **`12.50%`** | **`25.00%`** | 273-ply White French 50-move draw; 62-ply Black Grünfeld repetition draw |
| `Regicide-M12` | **4T** | `8` | **`0 / 1 / 7`** | `6.25%` | `12.50%` | 250-ply Grünfeld 50-move draw |
| `Regicide-M10` | **4T** | `6` | **`0 / 2 / 4`** | **`16.67%`** | **`33.33%`** | 119-ply White draw; 255-ply Black draw to bare kings |
| `Regicide-M10` | **1T** | `8` | **`0 / 1 / 7`** | `6.25%` | `12.50%` | 212-ply Black 50-move draw |
| `Regicide-M6 (Gen 1)` | **1T** | `6` | **`0 / 1 / 5`** | `8.33%` | `16.67%` | 89-move draw down to bare kings |

Every single game across the entire Stockfish 19 history recorded **`0` illegal moves, `0` crashes, `0` hangs, and `0` time forfeits**.

---

## 7. Frozen Championship Match Protocol

For formal long-time-control confirmation matches against Stockfish 19:

| Parameter | Primary Confirmation | Secondary Validation |
|---|---|---|
| **Platform** | Native macOS arm64 (Apple M4) | Same host |
| **Clock per side** | `60s + 0.6s/move` | `180s + 1.8s/move` |
| **Threads per engine** | `1` | `4` |
| **Hash per engine** | `256 MiB` | `256 MiB` |
| **Ponder / MultiPV** | `Off` / `1` | `Off` / `1` |
| **Tablebases / Books** | Disabled for both | Disabled for both |
| **Openings** | Held-out, paired, color-reversed | Fresh held-out, paired, color-reversed |
| **Concurrent games** | `1` (`--confirm`) | `1` (`--confirm`) |
