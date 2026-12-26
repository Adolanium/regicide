# Regicide Neural Evaluation (`.rnue` / NNUE) Specification

## 1. Route Investigation (Section 5 of Regicide.md)

Regicide evaluated both neural evaluation routes:

- **Route A — Original Regicide `.rnue` Network (Selected Primary):**
  - Independently designed sparse king-relative feature transformer (`HalfKA_hm`), dual-perspective lazy-incremental `i16` accumulators, quantized exact-integer SCReLU activation, 8 piece-count output buckets, Apple M4 NEON SIMD inference via `std.simd.i16x8`, versioned checksummed `.rnue` binary format, and a 100% Blood self-play + `f32x4` FMA AdamW training pipeline in `harness/`.
  - Zero foreign code, zero license restrictions, fits cleanly within Apple M4's shared L2 cache (`3.01 MiB` weights), and matches a slow `i64` scalar oracle bit-for-bit.
- **Route B — Compatible External Pretrained Weights (Declined):**
  - Stockfish 19's default network (`nn-1a298aa575a0.nnue`, `109 MiB`, SFNNv16 with `86,896` threat inputs) is licensed under GPLv3 and its exact binary encoding and threat-feature indexing are defined inside Stockfish's source code, which Regicide strictly avoids reading. Therefore Route A is used exclusively, ensuring 100% original design and provenance.

## 2. Architecture (`RNUE0001`)

`HalfKA_hm(8 king buckets × 768 = 6,144 features) -> L1 = 256 (per perspective, i16) -> SCReLU -> 8 Output Buckets`

### 2.1 Feature Indexing & Orientation

For perspective `p ∈ {WHITE=0, BLACK=1}`:

1. Let `ksq = board.king_sq[p]`.
2. Orient vertically to perspective: `v_ksq = (p == WHITE) ? ksq : (ksq ^ 56)`.
3. Horizontal mirroring: `hm = (v_ksq & 7) >= 4` (if king is on files `e..h`, horizontally mirror all squares via `^ 7` so the perspective king always lies on files `a..d`).
4. King bucket (`0..7`) from `v_ksq_hm = v_ksq ^ (hm ? 7 : 0)`:
   - Rank 0, files `a..b` -> `0`; files `c..d` -> `1`
   - Rank 1, files `a..b` -> `2`; files `c..d` -> `3`
   - Ranks 2..3, files `a..b` -> `4`; files `c..d` -> `5`
   - Ranks 4..5 -> `6`
   - Ranks 6..7 -> `7`
5. For every piece `pc ∈ 0..11` on square `sq ∈ 0..63`:
   - `rel_pc = (p == WHITE) ? pc : (pc < 6 ? pc + 6 : pc - 6)` (`0..5` = own `P,N,B,R,Q,K`; `6..11` = opponent `P,N,B,R,Q,K`).
   - `osq = ((p == WHITE) ? sq : (sq ^ 56)) ^ (hm ? 7 : 0)`.
   - `feature_idx = bucket * 768 + rel_pc * 64 + osq` (`0..6143`).

### 2.2 Refresh Triggers & Lazy Incremental Stack

- Each search ply maintains a `2 × 256` `i16` accumulator plus a 12-byte `NnueDelta` recording up to 2 removed and 2 added `(piece, sq)` pairs (covering quiet moves, captures, promotions, en passant, castling, and null moves).
- Updates are **lazy**: `make_move` only records `NnueDelta` and marks `ply + 1` dirty (`~3 ns`), so TT cutoffs and pruned nodes pay zero accumulator cost. `unmake_move` is a no-op because parent plies remain intact.
- When `eval_nnue` is requested at `ply`, for each perspective `p`:
  - If any move since the nearest clean ancestor changed `(bucket, hm)` for perspective `p`, run a full perspective refresh (`ft_biases + sum(active feature columns)`).
  - Otherwise, apply fused SIMD incremental updates (`copy + sub/add`) forward along the short chain of dirty plies.

### 2.3 Quantization & Overflow-Free Exact Integer SCReLU

- `QA = 255`, `QB = 64`, `SCALE = 400`.
- Feature transformer weights `ft_w` and biases `ft_b` are `i16` (scaled by `QA`).
- Output weights `out_w` are `i16` (scaled by `QB`), strictly validated on load to `[-127, 127]`.
- Output biases `out_b` are `i32` (scaled by `QA * QB`).
- Output bucket from total piece count `pc = popcount(all_occ)`: `ob = clamp((pc - 2) / 4, 0, 7)`.
- Exact integer activation and dot product per perspective (`us = side_to_move`, `them = !us`):
  - `v[i] = clamp(acc[i], 0, 255)` (`i16`)
  - `vw[i] = v[i] * w[i]` (`i16`, bounded by `255 * 127 = 32,385 < 32,767` -> proven zero `i16` overflow)
  - Pairwise widen-multiply-add via `std.simd.i16x8.madd(vw, v)` -> `simd<i32, 4>` summing `v[i]^2 * w[i]`.
  - Per-perspective sum bounded by `256 * 255 * 255 * 127 = 2,113,929,600 < i32::MAX` -> proven zero `i32` overflow.
  - Accumulate `sum_i64 = sum_us.to_i64() + sum_them.to_i64()`.
  - `eval_cp = ((sum_i64 / QA + out_b[ob]) * SCALE) / (QA * QB)`.

## 3. Versioned Binary Format (`.rnue`)

Little-endian, exact total size `3,154,528` bytes:

| Offset | Size | Field |
|---|---|---|
| `0` | 8 | Magic `"RNUE0001"` |
| `8` | 4 | `version: u32 = 1` |
| `12` | 4 | `num_king_buckets: u32 = 8` |
| `16` | 4 | `l1_size: u32 = 256` |
| `20` | 4 | `num_out_buckets: u32 = 8` |
| `24` | 4 | `qa: u32 = 255` |
| `28` | 4 | `qb: u32 = 64` |
| `32` | 4 | `scale: u32 = 400` |
| `36` | 4 | `flags: u32 = 0` |
| `40` | 8 | `payload_checksum: u64` (FNV-1a 64-bit over bytes `64..3154528`) |
| `48` | 16 | Reserved (`0`) |
| `64` | `3,145,728` | `ft_weights[6144 * 256]` (`i16` LE) |
| `3,145,792` | `512` | `ft_biases[256]` (`i16` LE) |
| `3,146,304` | `8,192` | `out_weights[8 * 512]` (`i16` LE, each in `[-127, 127]`) |
| `3,154,496` | `32` | `out_biases[8]` (`i32` LE) |

## 4. Training Pipeline & Provenance (100% Blood)

All self-play data generation (`harness.train.run_datagen`), Zobrist deduplication, game-ID 95/5 train/val splitting, virtual feature factorization (`ft_shared[768*256] + ft_w[6144*256]`, merged losslessly on export), damped sparse-bucket `f32x4` FMA AdamW optimization, quantization MAE verification, and `.rnue` serialization are implemented in 100% pure Blood in `harness/src/train.blood`.

### 4.1 Datasets Generated (Apple M4, 8 threads)

| Dataset | Generator | Games | Unique Pos | W / D / B | Wall Time | SHA-256 (prefix) |
|---|---|---:|---:|---|---:|---|
| `gen0_15k.rdata` | M5.2 Classical, 5k nodes/mv, 8 random plies | 15,000 | 967,651 | — | ~210s | `c8890611b18a` |
| `gen0_bal_20k.rdata` | M5.2 Classical, 6k nodes/mv, 2–4 plies, `\|d4\|<=250` | 20,000 | 1,515,727 | 8126 / 5290 / 6584 | 347s | `cc54dc8e4e09` |
| `gen1_bal_20k.rdata` | M6 Gen 0 NNUE, 8k nodes/mv, 2–4 plies, `\|d4\|<=250` | 20,000 | 1,560,644 | 7340 / 6644 / 6016 | 976s | `479714fe1c33` |

### 4.2 Model Lineage & Match Validation (Apple M4, 1T, `0` incidents)

| Network | Corpus | Key Settings | Best Val Loss | Quant MAE | Match Validation (`1.5+0.04`, `Hash=16`) | SHA-256 (prefix) |
|---|---|---|---:|---:|---|---|
| `regicide_gen0.rnue` | `gen0_15k` (0.97M) | Unfactorized, `lambda=0.50` | — | — | `2/1/37` (`-470.44 Elo`) vs M5.2 | Retired |
| `regicide_gen0_fact.rnue` | `gen0_15k` (0.97M) | +Virtual factorization, `lambda=0.25` | `4.96e-3` | — | `4/1/15` (`-214.85 Elo`) vs M5.2 (`+256 Elo` jump) | Retired |
| `regicide_gen0_bal.rnue` | `gen0_bal_20k` (1.52M) | +Balanced data + damped bucket Adam, `lambda=0.30` | `6.85e-3` | `9.90 cp` | `10/10/20` (`-88.74 Elo`) vs M5.2 (`+126 Elo` jump) | Retired |
| `regicide_gen0_bal_l65.rnue` | `gen0_bal_20k` (1.52M) | High `lambda=0.65` ablation | `23.96e-3` | `14.35 cp` | `5/4/23` (`-221.14 Elo`) vs M5.2 (proved high `lambda` hurts) | Retired |
| `regicide_gen0_25m_l08.rnue` | `gen0_bal_20k + gen0_15k` (2.48M) | Calibrated `lambda=0.08`, 25 ep, 132s | `1.76e-3` | `8.41 cp` | **`26/9/5`** (`76.25%`, **`+202.63 Elo`** `[+104.23, +345.05]`) vs M5.2 | `4ca32e05169d` |
| `regicide_gen1_pure.rnue` | `gen1_bal_20k` (1.56M) | Pure Gen 1, `lambda=0.15`, 30 ep, 100s | `3.41e-3` | `7.87 cp` | `12/10/18` (`-52.51 Elo`) vs Gen0-25M | Retired |
| `regicide_gen1_mix.rnue` | `gen1_bal_20k + gen0_bal_20k` (3.08M) | `lambda=0.12`, 25 ep, 163s | `2.57e-3` | `7.45 cp` | `11/19/10` (`+8.69 Elo`, 47.5% draws) vs Gen0-25M | Retired |
| **`data/regicide.rnue`** (`gen1_4m_l06`) | **All 3 shards (`4.04M`)** | **Calibrated `lambda=0.06`, 25 ep, 245s** | **`1.81e-3`** | **`4.66 cp`** | **`21/21/6`** (`65.63%`, **`+112.33 Elo`** `[+44.60, +189.61]`) vs Gen0-25M (**`~+315 Elo`** vs M5.2) | **`ee3594df9667`** |

### 4.3 M4 Micro-Benchmarks & Search Throughput

- **`./regicide --bench-nnue` (Kiwipete, M4 NEON, bit-exact match with scalar oracle):**
  - `simd_forward_only_ns = 28 ns` (`35.7M` evals/sec, **2.1× faster than `eval_classical` at `59 ns`**, `ipc = 6.67`, verified ARM64 `smax.8h`/`smin.8h`/`mul.8h`/`smull`/`addp.4s`, zero inner-loop bounds traps).
  - `inc_make_eval_unmake_ns = 93 ns` | `cold_refresh_both_ns = 339 ns` | `scalar_full_oracle_ns = 1,527 ns`.
- **`./regicide --eval-file data/regicide.rnue --bench 10 3` (16-position multi-phase suite, 1T, `Hash=16`):**
  - `928,343` deterministic nodes (16% fewer nodes than Classical's `1,104,639`), `median_ms = 284 ms` (`spread [284, 287]`), **`median_nps = 3,264,126`** (vs `4.61 MNPS` Classical and `1.25 MNPS` Stockfish 19).
- **Stockfish 19 Diagnostic (`5+0.1`, 3 pairs / 6 games, 1T, `Hash=256`, `--confirm`):**
  - **`0/1/5`** (`8.33%` `[0.00%, 44.19%]`, `penta=[2,1,0,0,0]`, `-416.56 Elo` `[-inf, -40.56]`, `0` time losses, `0` incidents). First draw against full-strength Stockfish 19 in Game 1.1 (`177` plies / `89` moves to bare kings `K vs K`).
