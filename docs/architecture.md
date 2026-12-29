# Regicide Architecture

Regicide is a clean-slate, 100% pure Blood chess engine and training suite with zero foreign dependencies, zero `extern` FFI blocks, zero `unsafe` blocks, and zero handwritten assembly.

---

## 1. Workspace & Capability Isolation

Blood's package manifest enforces compile-time capability ceilings across three workspace members in [`workspace.blood`](../workspace.blood):

```mermaid
flowchart LR
    H["harness (regicide_match)\ncaps: .Fs .Env .Stdio .Clock .Process .Random .Net .Scheduler"] --> C["core (regicide.core)\ncaps: .Fs .Clock .Scheduler"]
    E["engine (regicide)\ncaps: .Fs .Env .Stdio .Clock .Scheduler\nNO .Process · NO .Net"] --> C
```

| Package | Manifest | Capability Ceiling | Responsibility |
|---|---|---|---|
| **`core`** | [`core/package.blood`](../core/package.blood) | `.Fs`, `.Clock`, `.Scheduler` | Pure chess kernel: board, attacks, movegen, classical & NNUE eval, lockless atomic TT, search, Lazy SMP, benchmarks. |
| **`regicide`** | [`engine/package.blood`](../engine/package.blood) | `.Fs`, `.Env`, `.Stdio`, `.Clock`, `.Scheduler` | Standalone UCI engine binary. **Statically excludes `.Process` and `.Net`** — the compiler guarantees it cannot spawn external engines or touch the network. |
| **`harness`** | [`harness/package.blood`](../harness/package.blood) | `.Fs`, `.Env`, `.Stdio`, `.Clock`, `.Process`, `.Random`, `.Net`, `.Scheduler` | UCI match runner, PGN logger, pentanomial SPRT/CI statistics, fault-injection selftest, self-play datagen, and 10-core Blood NNUE trainer. |

---

## 2. Module Map

### `core/src/` (Chess Engine Kernel)
- `types.blood` — Packed `u32` moves (from, to, promo, flags), bounded squares/pieces/colors, mate-score arithmetic, `MAX_PLY`.
- `zobrist.blood` — Deterministic PRNG-derived 64-bit Zobrist keys for pieces, side to move, castling rights, and en passant files.
- `attacks.blood` — Precomputed leaper tables, ARM64 `rbit`/`rev` Hyperbola Quintessence sliding attack generator (`2 KiB`, `0.15 ms` init), plus Plain Magic comparison tables.
- `board.blood` — 12-piece bitboards + color occupancies + 64-byte mailbox, compact undo stack, strict 6-field FEN parser/formatter, repetition & 50-move rule detection, and incremental auxiliary hashes (`pawn_hash`, `w_nonpawn_hash`, `b_nonpawn_hash`, `minor_hash`).
- `movegen.blood` — Slow ray-based legal oracle (for 10,200-position differential testing), fast legal move generator, split tactical (`gen_tactical`) and quiet (`gen_quiets`) generators for true 4-stage move ordering, and `perft` / `divide`.
- `see.blood` — Full bitboard X-ray Static Exchange Evaluation (`see_ge`) handling hidden batteries, en passant, and promotions.
- `eval.blood` — Independent tapered MG/EG classical evaluator (zero allocations; PSTs, pawn structure, passed pawns with king proximity & rook behind passer, bishop pair, safe mobility, outposts, rook open/7th, quadratic king safety, tempo, OCB/insufficient-material/50-move scaling).
- `nnue.blood` — Original `RNUE0002` (`HalfKA_hm 6,144 -> L1=384 SCReLU -> 8`) neural evaluator: 4-bank zero-`_memcpy` lazy accumulator stack (`w_even`/`b_even`/`w_odd`/`b_odd`), per-thread `FinnyTable` king-bucket cache, `6×64` M4 NEON SIMD inference, overflow-free `2×192` `i32->i64` accumulation, bit-exact `i64` scalar oracle, and FNV-1a checksummed `.rnue` codec.
- `tt.blood` — Lockless Hyatt-Mann 4-way 64-byte atomic transposition table (`Vec<Atomic<u64>>`, zero-heap inline probes, XOR key verification, generation aging, `tt_pv` bit, mate-distance normalization).
- `search.blood` — Elite selective PVS search, quiescence search, heuristic tables, time manager (`SearchClock` live & injectable test clock), and `SmpPool` Lazy SMP coordinator.
- `bench.blood` — Deterministic 16-position multi-phase benchmark suite (`1T` and `SMP`).
- `probe.blood` — Hardware primitive verification harness (wrapping bitops, zero-alloc stack buffers, atomics, `i16x8` & `i8x16.sdot` SIMD parity).

### `engine/src/` (UCI Frontend)
- `main.blood` — CLI dispatcher (`--eval-file`, `--bench`, `--bench-smp`, `--bench-nnue`, `--bench-sliding`, `--perft`, `--divide`, `--probe`, `--version`) and default `data/regicide.rnue` auto-loader.
- `uci.blood` — Concurrent stdin reader + persistent search worker loop over typed Blood channels (`std.sync.Channel`, `Atomic<bool>` cancellation, CRLF/EOF safe, `SearchReporter` effect layer).

### `harness/src/` (Testing, Matches & Training)
- `campaign.blood` and `coordinator.blood` — [Distributed self-play](distributed-selfplay.md), offline game assignment, loopback TCP, recovery and merging.
- `games.blood` — Compact [game records](distributed-selfplay.md#file-format), replayed into training positions.
- `runner.blood` — Multi-process UCI match orchestrator with independent legality adjudication, clock enforcement, PGN output, resumable `results.tsv`, concurrent dev execution, `--confirm` single-game lock, and fault-injection dummy engines.
- `stats.blood` — Paired pentanomial variance, normal 95% confidence intervals, Elo conversion, Wald SPRT (`LLR`), and 90%-power sample-size calculator.
- `train.blood` — 10-core self-play data generator (`max_depth=24` cap, Zobrist deduplication, `.rdata` format) and zero-allocation SIMD (`f32x4`) AdamW + virtual-factorized + 8-way parallel-reduction + tail-30% SWA NNUE trainer.

---

## 3. Search Architecture

Regicide's search (`core/src/search.blood`) combines classical alpha-beta rigor with modern selective pruning and history-driven move ordering, with every heuristic individually ablated against the preceding milestone:

- **Iterative Deepening & Aspiration Windows:** Exponential `1.5×` aspiration widening around previous iteration score, root TT storage (`BOUND_EXACT`, `tt_pv = true`), and root move re-ordering by cumulative subtree node count.
- **Principal Variation Search (PVS) & Mate-Distance Pruning:** Bounds tightened at every node to prune lines that cannot improve a shorter known mate.
- **Quiescence Search:** Stand-pat refined with TT bounds/values, tactical-only move generation, SEE threshold pruning, delta pruning, and `cap_history` ordering.
- **True 4-Stage Move Ordering:**
  1. Hash move (validated via exact `is_legal_move` without generating a move list)
  2. Tactical captures & promotions (`gen_tactical`, scored by MVV + `cap_history`, split into good/bad via SEE)
  3. Killer moves (2 slots/ply) & Countermove
  4. Quiet moves (`gen_quiets` generated lazily only if earlier stages fail to cut off, scored by butterfly history + 1/2/4-ply continuation history)
- **4-Term Residual-Gravity Correction History (`±180 cp`):** L1D-resident 4,096-entry tables indexed by `pawn_hash`, `w_nonpawn_hash`, `b_nonpawn_hash`, and `minor_hash`, adjusting static evaluation before pruning decisions.
- **Selective Pruning & Reductions:**
  - Improving heuristic (`eval[ply] > eval[ply-2]`, falling back to `eval[ply-4]` when in check)
  - Reverse Futility Pruning (`d <= 8`, improving-aware depth-scaled margins)
  - Razoring & Internal Iterative Reductions (IIR)
  - Guarded Null-Move Pruning (`R = 3 + d/3`, zugzwang guard, TT-upper guard, verification search at high depth)
  - Out-of-line ProbCut (`d >= 5`, improving-aware margin, `see >= 1`)
  - Logarithmic Late Move Reductions (LMR) modulated by `tt_pv`, `tt_capture`, cut-node status, improving status, history score, and capture LMR
  - Late Move Pruning (LMP), Futility Pruning, History Quiet Pruning (`d <= 4`), and Pre-Move Shallow SEE Pruning (`d <= 5`)
- **Extensions:** Capped check extensions, Singular Extensions (`d >= 8`), Double Singular Extensions, and Cut-Node Negative Extensions (Multi-Cut).
- **Time Management:** Soft/hard deadline allocator with best-move stability scaling, cumulative root-move node-fraction adjustment, single-move clock saver (`max_d = 4` on forced single legal replies), `Move Overhead` reserve, and `512`-node atomic stop checks.

---

## 4. Lockless Atomic TT & Lazy SMP

- **4-Way 64-Byte Cache-Line Buckets (`core/src/tt.blood`):** Each bucket occupies one 64-byte cache line (`4 × 16 B` slots stored as paired `Atomic<u64>` words). Slot keys are XOR-mixed with their payload (`key ^ data`) so concurrent readers detect torn reads lock-free with zero mutexes.
- **Lazy SMP (`SmpPool`):** `Threads = 1` runs exact deterministic single-threaded search. For `Threads = 2..16`, persistent helper workers share the lockless TT and immutable `NnueNetwork` weights with zero copies, using odd/even helper depth staggering and guarded `depth >= main_depth` root vote selection. Verified race-free under ThreadSanitizer (`blood test --tsan --release`, `51/51` pass).

---

## 5. Portability & Cross-Platform Design

Although Regicide was tuned and benchmarked on Apple Silicon (M4), **zero lines of code depend on macOS or ARM64**:
- SIMD kernels use Blood's portable `std.simd` vectors (`i16x8`, `f32x4`, `i8x16`), lowered by LLVM to ARM64 NEON on Apple Silicon or AVX2/SSE on Windows/Linux x86_64.
- Concurrency uses `std.sync.Atomic`, `std.sync.Channel`, and `std.tasks.PoolTasks`.
- Binary artifacts (`.rnue` weights and `.rdata` training shards) use explicit little-endian encoding with FNV-1a integrity verification. Merged `.games` files are little-endian with a SHA-256 checksum.
