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

All self-play data generation (`harness.train.run_datagen`, up to 10 cores, `max_depth=24` endgame search cap), Zobrist deduplication, game-ID 95/5 train/val splitting, virtual feature factorization (`ft_shared[768*256] + ft_w[6144*256]`, cached in `eff_ft` for 50% lower forward bandwidth and folded once per mini-batch via exact linearity for 50% lower backward bandwidth), persistent pre-allocated 10-core worker gradient buffers (`par_for_chunks_mut`, zero per-batch allocations, `~674,000` positions/sec on Apple M4), multi-core validation evaluation, Stochastic Weight Averaging (`SWA`) over the final 30% cosine-annealing epochs with automatic validation-loss safeguarding, damped sparse-bucket `f32x4` FMA AdamW optimization, quantization MAE verification, and `.rnue` serialization are implemented in 100% pure Blood in `harness/src/train.blood`.

### 4.1 Datasets Generated (Apple M4, 8–10 threads)

| Dataset | Generator | Games | Unique Pos | W / D / B | Wall Time | SHA-256 (prefix) |
|---|---|---:|---:|---|---:|---|
| `gen0_15k.rdata` | M5.2 Classical, 5k nodes/mv, 8 random plies | 15,000 | 967,651 | — | ~210s | `c8890611b18a` |
| `gen0_bal_20k.rdata` | M5.2 Classical, 6k nodes/mv, 2–4 plies, `\|d4\|<=250` | 20,000 | 1,515,727 | 8126 / 5290 / 6584 | 347s | `cc54dc8e4e09` |
| `gen1_bal_20k.rdata` | M6 Gen 0 NNUE, 8k nodes/mv, 2–4 plies, `\|d4\|<=250` | 20,000 | 1,560,644 | 7340 / 6644 / 6016 | 976s | `479714fe1c33` |
| `gen2_m71_24k.rdata` | M7.1 + Gen 1 NNUE, 10k nodes/mv, 2–4 plies, 8T | 24,000 | 1,889,758 | 8907 / 8101 / 6992 | 1,306s | `0ae719ab7e81` |
| `gen3_m8_32k.rdata` | M7.1 + Gen 2 NNUE (`+81 Elo`), 12k nodes/mv, `d<=24`, 10T | 32,000 | 2,458,553 | 11824 / 10596 / 9580 | 2,112s | `01153e34f5b6` |
| `gen4_m8_40k.rdata` | M8 + Gen 3 Pure (`+124.5 Elo`), 14k nodes/mv, `d<=24`, 10T | 40,000 | 3,003,785 | 15216 / 12741 / 12043 | 2,861s | `81617dbfc548` |
| `gen5_m10_48k.rdata` | M10 + Gen 4 Pure+FT34 (`~3029 Elo` 1T), 16k nodes/mv, `d<=24`, 10T | 48,000 | 3,632,974 | 18219 / 15395 / 14386 | 4,003s | `5fc2325e29e5` |
| `gen6_m12_56k.rdata` | M12 + Gen 5 Pure5 (`~3121 Elo` 1T), 18k nodes/mv, 6 random plies, `d<=24`, 10T | 56,000 | 4,119,362 | 21817 / 16917 / 17266 | 4,712s | `897bf5eac1b9` |

### 4.2 M8 Controlled 4-Architecture Ablation (Identical `5.91M` Gen 0–2 Corpus, Apple M4 PGO)

Before committing to a larger network format, four complete architectures were implemented in 100% Blood NEON, verified bit-exact with `i64` scalar oracles, trained on the exact same `5,912,800`-position 4-shard corpus, PGO-compiled, and matched head-to-head at equal time (`1.5+0.04`, `Hash=16`):

| Architecture | Params | Size | `simd_forward_ns` | 1T M4 PGO NPS | `best_val_loss` | `final_train_loss` | Measured Elo vs M7.1 (`0` incidents) |
|---|---:|---:|---:|---:|---:|---:|---|
| **`RNUE0001` (`8×768 -> 256 SCReLU -> 8`)** | **`1.58M`** | **`3.01 MiB`** | **`28 ns`** | **`4.54 MNPS`** | `1.81e-3` | `1.17e-3` | **`+81.06 Elo` `[+14.81, +153.75]` (`20/19/9`) — WINNER** |
| `SCReLU-512` (`8×768 -> 512 SCReLU -> 8`) | `3.15M` | `6.02 MiB` | `65 ns` | `3.60 MNPS` | `1.84e-3` | `0.95e-3` | `~+22.6 Elo` (`6/28/14`, `-58.45` vs `RNUE0001-Gen2`) |
| `Deep-SDOT` (`256 -> 16 -> 32 -> 1` + Skip) | `1.65M` | `3.08 MiB` | `136 ns` | `2.85 MNPS` | **`1.77e-3`** | `1.09e-3` | `~-1.9 Elo` (`12/25/27`, `-82.97` vs `RNUE0001-Gen2`) |
| `Pairwise-768` (`12×768 -> 768 Pairwise -> 8`) | `7.08M` | `13.51 MiB` | `60 ns` | `2.75 MNPS` | `1.99e-3` | `0.90e-3` | `-10.86 Elo` (`17/28/19`, `-92` vs `RNUE0001-Gen2`) |

**Key scientific finding:** At `5.91M` positions, widening the sparse input layer (`L1=256 -> 512 -> 768`) monotonically increased validation loss (`1.81e-3 -> 1.84e-3 -> 1.99e-3`) while costing `-21%` to `-39%` NPS. Adding a deep 3-layer `i8x16.sdot` MLP head broke through validation loss (`1.77e-3`), proving depth improves fit, but its `-37%` NPS cost outweighed the eval gain at equal time. Keeping `RNUE0001` (`28 ns` forward, `4.54 MNPS`) and scaling pure high-depth NNUE self-play data delivered the largest verified Elo gains (`+124.50 Elo` over M7.1).

### 4.3 Model Lineage & Match Validation (Apple M4, 1T, `0` incidents)

| Network | Corpus | Key Settings | Best Val Loss | Quant MAE | Match Validation (`1.5+0.04`, `Hash=16`) | SHA-256 (prefix) |
|---|---|---|---:|---:|---|---|
| `regicide_gen0.rnue` | `gen0_15k` (0.97M) | Unfactorized, `lambda=0.50` | — | — | `2/1/37` (`-470.44 Elo`) vs M5.2 | Retired |
| `regicide_gen0_fact.rnue` | `gen0_15k` (0.97M) | +Virtual factorization, `lambda=0.25` | `4.96e-3` | — | `4/1/15` (`-214.85 Elo`) vs M5.2 (`+256 Elo` jump) | Retired |
| `regicide_gen0_bal.rnue` | `gen0_bal_20k` (1.52M) | +Balanced data + damped bucket Adam, `lambda=0.30` | `6.85e-3` | `9.90 cp` | `10/10/20` (`-88.74 Elo`) vs M5.2 (`+126 Elo` jump) | Retired |
| `regicide_gen0_bal_l65.rnue` | `gen0_bal_20k` (1.52M) | High `lambda=0.65` ablation | `23.96e-3` | `14.35 cp` | `5/4/23` (`-221.14 Elo`) vs M5.2 (proved high `lambda` hurts) | Retired |
| `regicide_gen0_25m_l08.rnue` | `gen0_bal_20k + gen0_15k` (2.48M) | Calibrated `lambda=0.08`, 25 ep, 132s | `1.76e-3` | `8.41 cp` | **`26/9/5`** (`76.25%`, **`+202.63 Elo`** `[+104.23, +345.05]`) vs M5.2 | `4ca32e05169d` |
| `regicide_gen1_pure.rnue` | `gen1_bal_20k` (1.56M) | Pure Gen 1, `lambda=0.15`, 30 ep, 100s | `3.41e-3` | `7.87 cp` | `12/10/18` (`-52.51 Elo`) vs Gen0-25M | Retired |
| `regicide_gen1_mix.rnue` | `gen1_bal_20k + gen0_bal_20k` (3.08M) | `lambda=0.12`, 25 ep, 163s | `2.57e-3` | `7.45 cp` | `11/19/10` (`+8.69 Elo`, 47.5% draws) vs Gen0-25M | Retired |
| `regicide_gen1_4m_l06.rnue` | Gen 0–1 (3 shards, `4.04M`) | Calibrated `lambda=0.06`, 25 ep, 245s | `1.81e-3` | `4.66 cp` | **`21/21/6`** (`65.63%`, **`+112.33 Elo`** `[+44.60, +189.61]`) vs Gen0-25M | `ee3594df9667` |
| `regicide_rnue1_gen2_all.rnue` | Gen 0–2 (4 shards, `5.91M`) | `lambda=0.06`, 24 ep, 242s | `1.81e-3` | `5.83 cp` | **`20/19/9`** (`61.46%`, **`+81.06 Elo`** `[+14.81, +153.75]`) vs M7.1 | `a6d26c7241f7` |
| `regicide_rnue1_gen3_all.rnue` | Gen 0–3 (5 shards, `8.35M`) | 10-core zero-alloc trainer, `lambda=0.06`, 32 ep, 415s | `1.84e-3` | `5.59 cp` | `17/18/13` (`54.17%`, `+29.02 Elo`) vs Gen2-All | Retired |
| `regicide_rnue1_gen3_ft.rnue` | Pretrain `8.35M` -> FT `4.34M` (`gen2+gen3`) | 12 ep FT `lr=0.0006->2e-5`, 89s | `1.79e-3` | `5.56 cp` | `14/22/12` (`52.08%`, `+14.48 Elo`) vs Gen2-All | Retired |
| `regicide_rnue1_gen3_pure_l12.rnue` | Pure NNUE `gen1+gen2+gen3` (`5.94M`) | `lambda=0.12`, 40 ep, 364s | `2.46e-3` | `5.79 cp` | `13/17/18` (`-36.32 Elo`) vs Gen3-Pure (`lambda=0.06`) | Retired |
| `regicide_rnue1_gen3_pure.rnue` | Pure NNUE `gen1+gen2+gen3` (`5.94M`) | 10-core zero-alloc trainer, `lambda=0.06`, `wd=1.5e-4`, 28 ep, 244s | `1.87e-3` | `7.20 cp` | **`29/28/7`** (`67.19%`, `penta=[0,3,9,15,5]`, **`+124.50 Elo`** `[+66.43, +190.20]`) vs M7.1 (`+43.66 Elo` vs Gen2-All) | `f793fe295d1c` |
| `regicide_rnue1_gen4_top3_swa.rnue` | Strictly high-depth `gen2+gen3+gen4` (`7.32M`) | 10-core SWA trainer, `lambda=0.06`, 32 ep, 334s (`674k` pos/s) | `1.97e-3(SWA)` | `6.54 cp` | `19/27/18` (`+5.43 Elo`) vs M8; **`18/31/15`** (**`+16.30 Elo`**) vs identical `--no-swa` | Retired |
| `regicide_rnue1_gen4_pure4_swa.rnue` | Pure NNUE `gen1..gen4` (`8.86M`) | 10-core SWA trainer, `lambda=0.06`, `wd=1.5e-4`, 32 ep, 427s | `1.96e-3(SWA)` | `7.62 cp` | **`23/27/14`** (`57.03%`, `penta=[0,5,17,6,4]`, **`+49.18 Elo`**) vs M8 | Retired |
| `regicide_rnue1_gen4_pure4_48ep_swa.rnue` | Pure NNUE `gen1..gen4` (`8.86M`) | 10-core SWA trainer, `lambda=0.06`, `wd=2.0e-4`, 48 ep, 611s | `1.97e-3(SWA)` | `5.02 cp` | `19/30/15` (`+21.74 Elo`) vs `pure4_swa` | Retired |
| `regicide_rnue1_gen4_48ep_ft34_swa.rnue` | Pretrain `48ep_swa` -> FT `gen3+gen4` (`5.46M`) | 10 ep FT `lr=0.0003->1e-5`, `wd=2.0e-4`, 75s | `2.02e-3` | `4.11 cp` | `16/29/19` (`-16.30 Elo`) vs `pure4_ft34_swa` | Retired |
| `regicide_rnue1_gen4_pure4_ft34_swa.rnue` | Pretrain `gen1..4` (`8.86M`, 32 ep SWA) -> FT `gen3+gen4` (`5.46M`, 10 ep) | 10-core SWA trainer, `lambda=0.06`, `lr=0.35e-3->1e-5`, `wd=1.5e-4`, 83s FT | `2.01e-3` | `5.74 cp` | **`48/54/26`** (`58.59%`, `penta=[1,12,24,18,9]`, **`+60.31 Elo`** `[+16.53, +106.09]`, 128g, `0` incidents) vs M8 | `62902a6e8a0b` |
| `regicide_rnue1_gen5_top4_swa.rnue` | High-depth `gen2..5` (`10.91M`) | 10-core SWA trainer, `lambda=0.06`, 36 ep, 568s (`665k` pos/s) | `2.03e-3(SWA)` | `6.26 cp` | `25/22/17` (`+43.66 Elo`) vs M10-Gen4 | Retired |
| `regicide_rnue1_gen5_pure5_swa.rnue` | Pure NNUE `gen1..5` (`12.45M`) | 10-core SWA trainer, `lambda=0.06`, `wd=1.5e-4`, 36 ep, 651s (`662k` pos/s) | `2.05e-3(SWA)` | `6.35 cp` | **`25/27/12`** (`60.16%`, `penta=[0,8,7,13,4]`, **`+71.57 Elo`** `[+7.22, +141.22]`) vs M10-Gen4 | Retired |
| `regicide_rnue2_512_gen5_pure5_swa.rnue` | `RNUE0002` `L1=512` (4× NEON, `6.02 MiB`), `gen1..5` (`12.45M`) | 10-core SWA trainer, `lambda=0.06`, `wd=2.0e-4`, 36 ep, 1,376s | `2.08e-3` | `6.49 cp` | `15/52/29` (`-51.03 Elo` `[-95.88, -7.82]`, 96g PGO) vs `RNUE0001` `gen5_pure5_swa` | Retired |
| `regicide_rnue2_hybrid256_gen5_48ep_l05_swa.rnue` | `Hybrid SCReLU+Pairwise-256` (`23 ns`, `3.01 MiB`), `gen1..5` (`12.45M`) | 10-core SWA trainer, `lambda=0.05`, `wd=2.0e-4`, 48 ep, 871s | `2.01e-3(SWA)` | `7.91 cp` | `24/43/29` (`-18.11 Elo`, 96g PGO) vs `RNUE0001` `gen5_pure5_48ep_l05_swa` | Retired |
| `regicide_rnue1_gen6_pure6_60ep_l05_swa.rnue` | `RNUE0001` (`L1=256`), newest-first `gen6..1` (`16.52M`) | 8-way parallel-reduction 10-core SWA trainer, `lambda=0.05`, `wd=2.0e-4`, 60 ep, 1,788s | `2.08e-3(SWA)` (`2.19e-3` on `gen5`) | `4.79 cp` | `22/53/21` (`+3.62 Elo`, 96g PGO) vs M12 (confirmed `L1=256` saturation) | Retired |
| `regicide_rnue1_gen6_ft56_l04_swa.rnue` | Pretrain `G6-A` -> FT `gen5+gen6` (`7.75M` `16k–18k` M10/M12) | 12 ep FT `lr=0.35e-3->1e-5`, `lambda=0.04`, `wd=2.0e-4`, 199s | `2.17e-3` | `4.55 cp` | `28/39/29` (`-3.62 Elo`, 96g PGO) vs M12 | Retired |
| `regicide_rnue2_sdot_gen6_pure6_60ep_l05_swa.rnue` | `RNUE0002-SDOT` (`256 -> [SCReLU Skip + 512->16 sdot.4s -> SCReLU -> 1]`, `3.07 MiB`, `81 ns`, `3.71 MNPS` PGO), `gen6..1` (`16.52M`) | 10-core SWA trainer, `lambda=0.05`, `wd=2.0e-4`, 60 ep, ~2,100s | `2.20e-3` on `gen5` (`2.32e-3` on `gen6`) | — | `26/64/38` (`-32.67 Elo`, 128g PGO) vs M12 (per-bucket `8x512x16` overfit + `-18%` NPS) | Retired |
| **`data/regicide.rnue`** (`gen5_pure5_48ep_l05_swa`) | **Pure NNUE `gen1..5` (`12.45M`)** | **10-core SWA trainer, `lambda=0.05`, `wd=2.0e-4`, 48 ep, 865s (`664k` pos/s)** | **`1.97e-3(SWA)`** | **`5.49 cp`** | **`48/59/21`** (`60.55%`, `penta=[0,12,21,23,8]`, **`+74.40 Elo`** `[+32.61, +118.44]`, 128g, `0` double-losses) vs M10-Gen4 (**`+54.74 Elo`** `[+1.07, +111.15]` vs `gen5_pure5_swa`) | **`809501b85240`** |

### 4.4 M4 Micro-Benchmarks, Search Throughput & Stockfish 19 Diagnostics

- **`./regicide --bench-nnue` (Kiwipete, M4 NEON, bit-exact match with scalar oracle):**
  - `simd_forward_only_ns = 28–41 ns`, `inc_make_eval_unmake_ns = 53–79 ns` (4-bank zero-`_memcpy` `NnueStack`), `cold_refresh_both_ns = 38–42 ns` (warm Finny hit).
- **M13 Search Benchmarks (`./regicide`, Apple M4 NNUE-profiled PGO, `data/regicide.rnue`, 16 positions):**
  - **1T d12 (`Hash=16`):** `2,461,760` nodes (**`-4.6%` fewer nodes** than M12) in **`538 ms`** (**`4.57 MNPS`** — new all-time M4 record, **`5.8%` faster TTD-12** than M12 `569 ms`)
  - **4T d14 (`Hash=64`):** `13,141,875` nodes in `937 ms` (**`14.03 MNPS`**).
  - **M11 Peak SMP Reference:** 8T d14 `900 ms` (**`22.16 MNPS`**).
- **Stockfish 19 Calibration & Equal-Resource Diagnostics:**
  - **M13 vs Full-Strength `Stockfish 19`** (`5+0.1`, `Hash=256`, `--confirm`): **4T `0/2/6`** (**`25.00%` draws** — 273-ply White French 50-move draw & 62-ply Black Grünfeld repetition draw, `12.50%` score, `-338.04 Elo`, `0` incidents); 1T vs `SF19-Elo3150` (`3+0.06`, `Hash=64`, 24p/48g): `6/23/19` (`36.46%`, `0` incidents).
  - **M12 (1T, NNUE-PGO) vs `SF19-Elo3150`** (`3+0.06`, `Hash=64`, 24p/48g): **`11/22/15`** (`45.83%`, `penta=[1,7,11,5,0]`, **`-29.02 Elo`** → **`~3121 Elo` at 1T**, `0` incidents).
  - **M12 (1T, NNUE-PGO) vs `SF19-Elo3000`** (`3+0.06`, `Hash=64`, 24p/48g): **`17/17/14`** (`53.13%`, four 2-0 sweeps, **`+21.74 Elo`**, `0` incidents).
  - **M12 vs Full-Strength `Stockfish 19`** (`5+0.1`, `Hash=256`, `--confirm`): **4T `0/1/7`** (250-ply Grünfeld 50-move draw), 1T `0/0/8`, `0` incidents.
  - **M11 (1T, NNUE-PGO) vs `SF19-Elo3000`** (`3+0.06`, `Hash=64`, 24p/48g): **`18/19/11`** (`57.29%`, `penta=[1,5,7,8,3]`, **`+51.03 Elo`** → `~3051 Elo` at 1T, `0` incidents).
  - **M11 (1T, NNUE-PGO) vs `SF19-Elo3150`** (`3+0.06`, `Hash=64`, 24p/48g): **`6/19/23`** (`32.29%`, incl. a 2-0 sweep, `-128.62 Elo` → `~3021–3051 Elo` 1T, `0` incidents).
  - **M11 vs Full-Strength `Stockfish 19`** (`5+0.1`, `Hash=256`, `--confirm`): 1T `0/0/8` (`62–143` plies), 4T `0/0/8` (`47–226` plies), `0` incidents.
  - **M10 (1T, NNUE-PGO) vs `SF19-Elo3000`** (`3+0.06`, `Hash=64`, 24p/48g): **`19/14/15`** (`54.17%`, `penta=[2,4,8,8,2]`, **`+29.02 Elo`** → `~3029 Elo` at 1T, `0` incidents).
  - **M10 vs Full-Strength `Stockfish 19`** (`5+0.1`, `Hash=256`, `--confirm`): **1T `0/1/7`** (`6.25%`, 212-ply Black 50-move draw); **4T `0/2/4`** (**`16.67%`**, `33.33%` draws — 119-ply White draw & 255-ply Black draw to bare kings, `-279.59 Elo`), `0` incidents.
  - **M9 (1T, NNUE-PGO) vs `SF19-Elo3000`** (`3+0.06`, `Hash=64`, 16p/32g): `5/15/12` (`39.06%`, `46.88%` draws, `-77.25 Elo`, `0` incidents; `~2930 Elo` 1T across 112 games).
  - **M9 (4T) vs `SF19-Elo3150 (4T)`** (`3+0.06`, `Hash=128`, 12p/24g): `3/12/9` (`37.50%`, `50.00%` draws, `-88.74 Elo`, `0` incidents -> `~3061 Elo` 4T).
  - **M9 vs Full-Strength `Stockfish 19`** (`5+0.1`, `Hash=256`, `--confirm`): 1T `0/0/8` (`67–139` plies, `0` incidents); 4T `0/0/6` (`67–155` plies, `0` incidents).
  - **M8 Gen 3 Pure vs Full-Strength `Stockfish 19`** (`5+0.1`, `Hash=256`, `--confirm`): 1T `0/0/8` (`79–145` plies); 4T `0/0/6` (`66–182` plies), `0` incidents.
  - **M6 Gen 1 vs Full-Strength `Stockfish 19`** (`5+0.1`, `Hash=256`, `--confirm`): 1T **`0/1/5`** (`8.33%`, 89-move draw to bare kings in Game 1.1, `0` incidents).
