# Regicide Architecture

## Package & Capability Boundaries

Regicide is structured as a three-member Blood workspace:

1. **`core`** (`core/package.blood`, `caps: [.Fs, .Clock, .Scheduler]`):
   - Pure, self-contained chess engine internals: bitboards, attack tables, board state & undo stack, Zobrist hashing, FEN/coordinate codec, slow legal oracle, fast move generator, perft, classical & neural evaluation, transposition table, search, and time management.
   - Zero dependency on `.Stdio`, `.Process`, or `.Net`.
2. **`regicide`** (`engine/package.blood`, `caps: [.Fs, .Env, .Stdio, .Clock, .Scheduler]`):
   - Thin UCI protocol frontend and CLI binary (`regicide.main`).
   - Statically prohibited from spawning processes (`.Process`) or opening network sockets (`.Net`).
3. **`harness`** (`harness/package.blood`, `caps: [.Fs, .Env, .Stdio, .Clock, .Process, .Random, .Scheduler]`):
   - Standalone Blood test harness: UCI match runner, PGN recorder, resumable match orchestration, pentanomial SPRT / 95% CI statistical analysis, benchmark runner, and neural network training tools.

## Planned Core Module Decomposition

- `regicide.core.types`: Explicit bounded `Square` (0..63), `Color` (White/Black), `Piece` (Pawn..King), `Move` (packed `u32`), `Score` (`i32` with mate bounds), `MAX_PLY`.
- `regicide.core.attacks`: Precomputed leaper tables and sliding attack generation (benchmarked on M4).
- `regicide.core.zobrist`: Deterministic PRNG-derived Zobrist keys for pieces, side, castling rights, and en passant file.
- `regicide.core.board`: Bitboard representation, mailbox piece array, compact undo stack, strict FEN parser/formatter, make/unmake, draw rules.
- `regicide.core.movegen`: Slow ray-based legal move oracle + fast legal/staged move generator + `perft` / `divide`.
- `regicide.core.eval`: Deterministic baseline evaluator -> tapered classical evaluator -> quantized NNUE evaluator with scalar oracle and NEON SIMD inference.
- `regicide.core.tt`: Bounded lockless/atomic transposition table with Zobrist verification, generation aging, and mate-distance normalization.
- `regicide.core.search`: Iterative deepening, PVS, aspiration windows, quiescence, staged move ordering, SEE, killers/history/continuation, LMR, NMP, pruning, extensions, SMP.
- `regicide.core.time`: Soft/hard deadline time manager with monotonic clock and injectable test clock.
