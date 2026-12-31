# Regicide Neural Evaluation (`.rnue` / NNUE) Specification

## 1. Independent Design & Provenance

Regicide uses a 100% original neural evaluation pipeline (**Route A**) designed, trained, and executed exclusively in pure Blood (`core/src/nnue.blood` and `harness/src/train.blood`):

- **Zero external pretrained weights:** Stockfish 19's `nn-1a298aa575a0.nnue` (`109 MiB`, GPLv3, SFNNv16 threat inputs) was deliberately declined so Regicide remains 100% original in architecture, training data, and licensing.
- **Zero foreign training scripts:** Self-play data generation, Zobrist deduplication, virtual feature factorization, 10-core zero-allocation SIMD AdamW optimization, Stochastic Weight Averaging (`SWA`), quantization verification, and `.rnue` serialization are written in 100% Blood.
- **Bit-exact SIMD guarantee:** Every vectorized SIMD inference kernel (`std.simd.i16x8`) is verified bit-for-bit against an unoptimized `i64` scalar oracle across test suites and `--bench-nnue`.

---

## 2. Shipped Architecture (`RNUE0002` — SCReLU-384)

`HalfKA_hm(8 king buckets × 768 = 6,144 features) → L1 = 384 (per perspective, i16) → SCReLU → 8 Output Buckets`

- **Parameters:** `2,365,832` quantized parameters (`4,731,744` bytes / `4.51 MiB`) — fits inside Apple M4's shared L2 cache.
- **Shipped Weights:** [`data/regicide.rnue`](../data/regicide.rnue) (`gen8_all_10ep.rnue`, SHA-256 `e93534f2570276c512acd95531caf33e2584cbecd150f90f1f115399b5bcaa99`).

### 2.1 Feature Indexing & Horizontal Mirroring

For each perspective `p ∈ {WHITE=0, BLACK=1}`:

1. Orient king square vertically: `v_ksq = (p == WHITE) ? ksq : (ksq ^ 56)`.
2. Horizontal mirroring: `hm = (v_ksq & 7) >= 4` (if the perspective king lies on files `e..h`, mirror all squares via `^ 7` so the king always resides on files `a..d`).
3. Map `v_ksq_hm = v_ksq ^ (hm ? 7 : 0)` to king bucket `0..7`:
   - Rank 0: files `a..b` → `0`, files `c..d` → `1`
   - Rank 1: files `a..b` → `2`, files `c..d` → `3`
   - Ranks 2–3: files `a..b` → `4`, files `c..d` → `5`
   - Ranks 4–5 → `6`
   - Ranks 6–7 → `7`
4. For every piece `pc ∈ 0..11` on square `sq ∈ 0..63`:
   - `rel_pc = (p == WHITE) ? pc : (pc < 6 ? pc + 6 : pc - 6)` (`0..5` own `P,N,B,R,Q,K`; `6..11` opponent `P,N,B,R,Q,K`).
   - `osq = ((p == WHITE) ? sq : (sq ^ 56)) ^ (hm ? 7 : 0)`.
   - `feature_idx = bucket * 768 + rel_pc * 64 + osq` (`0..6143`).

### 2.2 4-Bank Zero-`_memcpy` Lazy Accumulator Stack & Finny Table

- Each search ply maintains a `2 × 384` `i16` accumulator (`768 B` per perspective) plus a 12-byte `NnueDelta` storing up to 2 removed and 2 added `(piece, sq)` pairs.
- Splitting White/Black and Even/Odd plies into **4 disjoint `Vec<AccBlock>` banks** (`w_even`, `b_even`, `w_odd`, `b_odd`) allows Blood to pass parent source and child destination blocks by 8-byte `mut` pointer with zero `_memcpy` copies, zero copy-on-write traps, and zero inner-loop bounds checks.
- Updates are **lazy** (`make_move` only writes `NnueDelta` and marks `ply + 1` dirty; `unmake_move` is a no-op), so TT cutoffs and pruned subtrees pay zero accumulator cost.
- Each search thread owns a **Finny Table** (`2 × 16` cached `(bucket, hm)` accumulators + piece bitboards) so king-bucket crossings apply sparse board diffs instead of recomputing all ~32 pieces from scratch.
- Accumulator updates are tiled in `6 × 64` chunks (`8 × i16x8` registers held live in NEON registers per tile) for zero register spilling on Apple M4.

### 2.3 Quantization & Overflow-Free Exact Integer SCReLU

- `QA = 255`, `QB = 64`, `SCALE = 400`.
- `ft_weights`, `ft_biases`: `i16` scaled by `QA`.
- `out_weights`: `i16` scaled by `QB`, strictly validated to `[-127, 127]` on file load.
- `out_biases`: `i32` scaled by `QA * QB`.
- Output bucket from total piece count `pc = popcount(all_occ)`: `ob = clamp((pc - 2) / 4, 0, 7)`.
- Exact integer SCReLU forward pass per perspective (`us = side_to_move`, `them = !us`):
  - `v[i] = clamp(acc[i], 0, 255)` (`i16`)
  - `vw[i] = v[i] * w[i]` (`i16`, bounded by `255 * 127 = 32,385 < 32,767` → proven zero `i16` overflow)
  - Pairwise widen-multiply-add via `std.simd.i16x8.madd(vw, v)` → `simd<i32, 4>` summing `v[i]^2 * w[i]`.
  - **Overflow-free `2 × 192` split accumulation:** Because `384 * 255^2 * 127 = 3,170,894,400 > i32::MAX`, each 384-element perspective is split into two `192`-element halves (`0..192` and `192..384`), each bounded by `192 * 255^2 * 127 = 1,585,447,200 < i32::MAX`, and horizontally reduced into `i64` before summing `sum_i64 = sum_us_lo + sum_us_hi + sum_them_lo + sum_them_hi`.
  - `eval_cp = ((sum_i64 / QA + out_b[ob]) * SCALE) / (QA * QB)`.

---

## 3. Versioned Binary Format (`.rnue`)

Little-endian, exact total size **`4,731,744` bytes** (`RNUE0002`, `L1 = 384`). *(Legacy `RNUE0001` used `version = 1`, `l1_size = 256`, total `3,154,528` bytes.)*

| Offset | Size (bytes) | Field |
|---:|---:|---|
| `0` | `8` | Magic `"RNUE0002"` |
| `8` | `4` | `version: u32 = 2` |
| `12` | `4` | `num_king_buckets: u32 = 8` |
| `16` | `4` | `l1_size: u32 = 384` |
| `20` | `4` | `num_out_buckets: u32 = 8` |
| `24` | `4` | `qa: u32 = 255` |
| `28` | `4` | `qb: u32 = 64` |
| `32` | `4` | `scale: u32 = 400` |
| `36` | `4` | `flags: u32 = 0` |
| `40` | `8` | `payload_checksum: u64` (FNV-1a 64-bit over bytes `64..4,731,744`) |
| `48` | `16` | Reserved (`0`) |
| `64` | `4,718,592` | `ft_weights[6144 * 384]` (`i16` LE) |
| `4,718,656` | `768` | `ft_biases[384]` (`i16` LE) |
| `4,719,424` | `12,288` | `out_weights[8 * 768]` (`i16` LE, validated in `[-127, 127]`) |
| `4,731,712` | `32` | `out_biases[8]` (`i32` LE) |

---

## 4. 100% Blood Training Pipeline

Implemented entirely in [`harness/src/train.blood`](../harness/src/train.blood):

- **Self-Play Data Generation (`run_datagen`):** Multi-core (10T) self-play with `max_depth=24` endgame cap, eight or nine random opening moves per game, quiet-position filtering, and `.rdata` serialization.
- **Newest-First Zobrist Deduplication:** Loading shards newest-first (`gen6 .. gen1`) retains the strongest teacher's evaluation label whenever early-game positions collide across generations.
- **Virtual Feature Factorization:** Every one of the 768 piece-and-square features has weights that all king buckets share plus a difference per bucket (`shared[768 × L1] + delta[6144 × L1]`). The forward pass reads their stored sum, and the gradients of a feature's buckets add up to the gradient of its shared weights.
- **Stronger Bucket Regularization (M14):** Bucket-specific residual weights receive `10×` weight decay (`wd_bk = 10 * wd`) and `0.20×` learning rate (`lr_bk = 0.20 * lr`) relative to the shared weights, preventing sparse king-bucket overfitting at wider `L1 = 384`.
- **Training on Every Core:** Cores take blocks of 64 samples for the forward and backward pass, then rows of features. A row's gradients, its AdamW update and its new sums are done in one go. Gradients are added in sample order, so the trained network doesn't depend on `--threads`. On an Apple M4 with 10 threads, one pass over 19.3 million positions takes 24.5 s including loading.
- **Weight Averaging:** Networks from the last 30% of the cosine schedule are averaged (`SWA`), and the average is kept only if its held-out loss is better.

### 4.1 Self-Play Corpora Generated (`1.007B` Pure-NNUE Positions After Deduplication)

| Dataset | Teacher Engine | Games | Unique Pos | W / D / B | Wall Time | SHA-256 (prefix) |
|---|---|---:|---:|---|---:|---|
| `gen0_15k.rdata` | M5.2 Classical, 5k nodes/mv, 8 random plies | `15,000` | `967,651` | — | ~210s | `c8890611b18a` |
| `gen0_bal_20k.rdata` | M5.2 Classical, 6k nodes/mv, 2–4 plies, `\|d4\|<=250` | `20,000` | `1,515,727` | `8126 / 5290 / 6584` | `347s` | `cc54dc8e4e09` |
| `gen1_bal_20k.rdata` | M6 Gen 0 NNUE, 8k nodes/mv, 2–4 plies | `20,000` | `1,560,644` | `7340 / 6644 / 6016` | `976s` | `479714fe1c33` |
| `gen2_m71_24k.rdata` | M7.1 + Gen 1 NNUE, 10k nodes/mv, 8T | `24,000` | `1,889,758` | `8907 / 8101 / 6992` | `1,306s` | `0ae719ab7e81` |
| `gen3_m8_32k.rdata` | M7.1 + Gen 2 NNUE, 12k nodes/mv, `d<=24`, 10T | `32,000` | `2,458,553` | `11824 / 10596 / 9580` | `2,112s` | `01153e34f5b6` |
| `gen4_m8_40k.rdata` | M8 + Gen 3 Pure, 14k nodes/mv, `d<=24`, 10T | `40,000` | `3,003,785` | `15216 / 12741 / 12043` | `2,861s` | `81617dbfc548` |
| `gen5_m10_48k.rdata` | M10 + Gen 4 Pure (`~3029 Elo` 1T), 16k nodes/mv, 10T | `48,000` | `3,632,974` | `18219 / 15395 / 14386` | `4,003s` | `5fc2325e29e5` |
| `gen6_m12_56k.rdata` | M12 + Gen 5 Pure5 (`~3121 Elo` 1T), 18k nodes/mv, 6 plies, 10T | `56,000` | `4,119,362` | `21817 / 16917 / 17266` | `4,712s` | `897bf5eac1b9` |
| `gen7_m14_5k_274k.games` | 0.2.0 + `gen6_pure6` NNUE, 5k nodes/mv, 8–9 random plies, 32 vCPU Linux | `274,323` | `20,365,871` | `104512 / 65656 / 104155` | `3,600s` | `b4045d883ece` |
| `gen8a_m14_5k.games` | 0.2.0 + `gen7_all` NNUE, 5k nodes/mv, 8–9 random plies, seed 5, 25 × 4 vCPU Linux | `11,896,949` | `933,053,857` stored | — | `58,700s` | `eea5d7569d93` |
| `gen8b_m14_5k.games` | Same, seed 6, for machines that finished their share of `gen8a` early | `926,496` | `69,930,881` (`72,698,230` stored) | — | within `gen8a` | `4373938d6abf` |

Replaying `gen8a` in five groups of shards found `4.7`–`4.8%` repeated positions within each group. The trainer removes duplicates within each of the 27 parts it splits the games into, which leaves `1,001,381,629` training and `5,753,190` held-out positions from `gen8..gen1`.

---

## 5. Complete 7-Architecture Empirical Ablation Study

Every architecture below was fully implemented in 100% Blood SIMD, verified bit-exact against its `i64` scalar oracle, trained on Apple M4, PGO-compiled, and matched head-to-head at equal time (`1.5+0.04`):

| Architecture | Params | Size | Corpus | PGO Forward | 1T M4 PGO NPS | Head-to-Head vs `RNUE0001 (L1=256)` | Outcome |
|---|---:|---:|---|---:|---:|---|---|
| **`RNUE0002 (L1=384 SCReLU)`** | **`2.36M`** | **`4.51 MiB`** | `16.52M` (`gen6..1`, `wd_bk=10x`) | **`41–53 ns`** | `3.47–3.92 MNPS` | **`+8.14 Elo` (1T 128g) / `+36.32 Elo` (4T 48g, `0` double-losses)** | **Shipped (M14)** |
| `RNUE0001 (L1=256 SCReLU)` | `1.58M` | `3.01 MiB` | `4.04M` → `16.52M` | **`28 ns`** | **`4.57 MNPS`** | Undefeated through `12.45M`; saturated at `16.52M` (`+3.62` / `-3.62`) | M6–M13 Champion |
| `Hybrid SCReLU+Pairwise-256` | `1.58M` | `3.01 MiB` | `12.45M` (`gen1..5`) | `23 ns` | `4.45 MNPS` | `-18.11 Elo` (`24/43/29`, 96g) | Rejected (M12) |
| `RNUE0002-SDOT` (`256 → [Skip + 512→16 sdot.4s → 1]`) | `1.64M` | `3.07 MiB` | `16.52M` (`gen6..1`) | `81 ns` | `3.71 MNPS` | `-32.67 Elo` (`26/64/38`, 128g; per-bucket `8×512×16` overfit) | Rejected (M13) |
| `SCReLU-512` (`8×768 → 512 → 8`) | `3.15M` | `6.02 MiB` | `5.91M` & `12.45M` | `65–66 ns` | `3.59 MNPS` | `-58.45 Elo` (`5.91M`) / `-51.03 Elo` (`12.45M`, 96g) | Rejected (M8, M11) |
| `Deep-SDOT` (`256 → 16 → 32 → 1` + Skip) | `1.65M` | `3.08 MiB` | `5.91M` (`gen0..2`) | `136 ns` | `2.85 MNPS` | `-82.97 Elo` (lowest val loss `1.77e-3`, but `-37%` NPS) | Rejected (M8) |
| `Pairwise-768` (`12×768 → 768 → 8`) | `7.08M` | `13.51 MiB` | `5.91M` (`gen0..2`) | `60 ns` | `2.75 MNPS` | `-92 Elo` (exceeded M4 L2 cache + sparse FT overfit) | Rejected (M8) |

**Key scientific takeaway:** Scaling past `L1 = 256` failed five consecutive times across `5.91M`–`16.52M` positions whenever extra parameters either overfit sparse king buckets (`L1=512`, `Pairwise-768`, `8×512×16` MLP) or paid too steep an NPS penalty (`Deep-SDOT`). Combining **`L1 = 384`** (`4.51 MiB`, still L2-resident on M4), **`16.52M` newest-first pure-NNUE positions**, **`10×` bucket weight decay (`lr_bk = 0.20`)**, and **`6×64` M4 NEON tiling** (`41–53 ns`) finally broke through the `L1 = 256` ceiling — beating M13 in validation loss (`2.18e-3` vs `2.19e-3` on `gen5`), cutting depth-12 nodes `-4.2%`, winning at 1T (`+8.14 Elo`), and surging **`+36.32 Elo`** stronger at 4T (`0` double-losses).

---

## 6. Model Lineage

| Network | Corpus | Key Settings | Val Loss | Quant MAE | Equal-Time Match Result (`0` incidents) | SHA-256 (prefix) |
|---|---|---|---:|---:|---|---|
| `gen0_25m_l08` (`RNUE0001`) | `gen0` (`2.48M`) | `lambda=0.08`, 25 ep | `1.76e-3` | `8.41 cp` | **`+202.63 Elo`** (`26/9/5`) vs M5.2 Classical | `4ca32e05169d` |
| `gen1_4m_l06` (`RNUE0001`) | `gen0..1` (`4.04M`) | `lambda=0.06`, 25 ep | `1.81e-3` | `4.66 cp` | **`+112.33 Elo`** (`21/21/6`) vs Gen0-25M | `ee3594df9667` |
| `gen2_all` (`RNUE0001`) | `gen0..2` (`5.91M`) | `lambda=0.06`, 24 ep | `1.81e-3` | `5.83 cp` | **`+81.06 Elo`** (`20/19/9`) vs M7.1 | `a6d26c7241f7` |
| `gen3_pure` (`RNUE0001`) | Pure `gen1..3` (`5.94M`) | `lambda=0.06`, `wd=1.5e-4`, 28 ep | `1.87e-3` | `7.20 cp` | **`+124.50 Elo`** (`29/28/7`) vs M7.1 (`+43.66` vs Gen2) | `f793fe295d1c` |
| `gen4_pure4_ft34_swa` (`RNUE0001`) | Pure `gen1..4` (`8.86M`) → FT `gen3..4` | 32 ep SWA + 10 ep FT | `2.01e-3` | `5.74 cp` | **`+60.31 Elo`** (`48/54/26`, 128g) vs M8 | `62902a6e8a0b` |
| `gen5_pure5_48ep_l05_swa` (`RNUE0001`) | Pure `gen1..5` (`12.45M`) | 48 ep SWA, `lambda=0.05`, `wd=2e-4` | `1.97e-3` | `5.49 cp` | **`+74.40 Elo`** (`48/59/21`, 128g, `0` double-losses) vs M10 | `809501b85240` |
| `gen6_pure6_56ep_l05_swa` (`RNUE0002`, `L1=384`) | **Pure `gen6..1` newest-first (`16.52M`)** | **56 ep SWA, `lambda=0.05`, `wd=2.5e-4`, `wd_bk=10x`, `lr_bk=0.20`** | **`2.18e-3` (`gen5`) / `2.30e-3` (`gen6`)** | **`~5 cp`** | **`+8.14 Elo` (1T 128g) & `+36.32 Elo` (4T 48g, `0` double-losses) vs M13** | **`88fad9588729`** |
| `gen7_all_56ep` (`RNUE0002`, `L1=384`) | **`gen6..1`, then `gen7` (`36.78M`)** | **Same settings as `gen6_pure6`, seed 42** | **`2.01e-3` (`gen6`) / `2.13e-3` (all)** | **`7.26 cp`** | **`+53.22 Elo` `[+37.16, +69.51]` (1T, 1,000g, ordinary openings) and `+72.25 Elo` `[+56.96, +87.81]` (1T, 1,000g, `6+0.06`) vs `gen6_pure6`** | **`e723215e796f`** |
| **`data/regicide.rnue` (`gen8_all_10ep`, `RNUE0002`, `L1=384`)** | **`gen8..1` (`1.007B`)** | **Same settings, 10 ep in 27 parts each, seed 42 (`4 h 20 min` on an Apple M4)** | **`1.96e-3` (random held-out games, nearly all `gen8`)** | **`6.54 cp`** | **`+119.50 Elo` `[+103.22, +136.31]` (1T, 1,000g) and `+98.82 Elo` `[+83.80, +114.21]` (1T, 1,000g, `6+0.06`), both from ordinary openings, vs `gen7_all_56ep`** | **`e93534f25702`** |

*(Full per-match Elo progression and Stockfish 19 benchmarks live in [docs/benchmarks.md](benchmarks.md).)*
