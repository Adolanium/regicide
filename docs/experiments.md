# Regicide Experiment Ledger

Every architectural change, optimization, evaluation update, and strength experiment is recorded here with its GitHub issue, commit SHA, hypothesis, exact measurement, and decision (Merged / Rejected / Pending).

## Frozen Match Protocol (Stockfish 19 Challenge)

| Parameter | Primary Confirmation | Secondary Validation |
|---|---|---|
| Platform | Native macOS arm64 (Apple M4) | Same host |
| Clock per side | `60s + 0.6s/move` | `180s + 1.8s/move` |
| Threads per engine | `1` | `4` |
| Hash per engine | `256 MiB` | `256 MiB` |
| Ponder / MultiPV | `Off` / `1` | `Off` / `1` |
| Tablebases / Books | Disabled for both | Disabled for both |
| Openings | Held-out, paired, color-reversed | Fresh held-out, paired, color-reversed |
| Concurrent games | `1` | `1` |

## Ledger

| ID | Issue | Commit / PR | Change | Control vs Treatment | Result / Evidence | Decision |
|---|---|---|---|---|---|---|
| E0 | #3 | PR #4 (`6f2c08d`) | M0 Blood probe & workspace scaffold | N/A (baseline) | 5/5 probe tests pass (`--release`), `alloc_delta=0`, native `cnt.8b`/`rbit+clz`/`sdot.4s` verified on M4 | Merged |
| E1 | #5 | PR #6 (`d09bf56`) | Toolchain upgrade to Blood `0.0.24` (`BLOOD_CPU=apple-m4 --opt 3 --lto full`) + M1 Board/FEN/Zobrist/Movegen | Blood-generated Plain Magic (`841 KiB`, `121.2 ms` init) vs ARM64 `rbit`/`rev` Hyperbola Quintessence (`2 KiB`, `0.15 ms` init) | Kiwipete d5 (`193,690,690`): HQ `548.7 MNPS` (`352 ms`) vs Magic `533.7 MNPS` (`362 ms`), +2.8% faster & 800x faster startup; Startpos d6 (`119,060,324`): `312 ms` (`380.7 MNPS`); 10,200 seeded differential positions vs slow ray oracle: 0 discrepancies | Merged |
| E2 | #7 | PR #8 (`4bae320`) | M2 UCI concurrent protocol + material/PST eval + iterative deepening alpha-beta + quiescence | N/A (first playable search) | 21/21 release tests pass (mate-in-1/2/3 incl. Philidor smothered mate, stalemate `0000`, `searchmoves`, CRLF, EOF, rapid stop/restart, timed games as both colors); Startpos d6 `12.97 MNPS` (`106 ms`), Kiwipete d5 `16.57 MNPS` (`29 ms`) | Merged |
| E3 | #9 | PR #10 (`acbe467`) | M3 100% Blood UCI match runner (`harness`), pentanomial SPRT/CI stats, fault-injection selftest, M2 vs SF19 diagnostic | Self-play `2+0.05` (2 pairs) & Regicide-M2 vs Stockfish 19 `5+0.1` (2 pairs, 1T, 256 MiB) | 29/29 release tests + `selftest ok` (illegal/crash/hang/overrun both colors + resume); self-play `2/0/2` (`0` incidents); Regicide-M2 vs SF19 `0/0/4` (`penta=[2,0,0,0,0]`, `0` illegal moves, `0` time losses, `0` incidents; 39–101 plies) | Merged |
| E4 | #11 | PR #12 (`8281583`) | M4.1 Bounded 2-way XOR-verified Transposition Table + mate normalization + UCI `Hash`/`Clear Hash`/`hashfull` | `Regicide-M4.1-TT` (`Hash=16`) vs `Regicide-M2` (10 pairs / 20 games, `1+0.03`, seed 41) | Startpos d6 `276,874` vs `1,375,296` nodes (`4.97x` cut); Match: `13/4/3` (`75.00%`, `penta=[0,1,2,3,4]`, **`+190.85 Elo` `[95% CI: +42.94, +473.47]`**, `0` time losses, `0` incidents) | Merged |
| E5 | #13 | PR #14 (`8f40d1c`) | M4.2 PVS + Aspiration Windows + Bitboard X-ray SEE + Killers/Countermove/Butterfly & Continuation History + QSearch SEE pruning | `Regicide-M4.2-PVS-SEE` vs `Regicide-M4.1-TT` (`Hash=16`, 10 pairs / 20 games, `1+0.03`, seed 42) | Startpos d8 `674,897` vs `4,470,742` nodes (`6.62x` cut); Match: `9/8/3` (`65.00%`, `penta=[0,0,5,4,1]`, **`+107.54 Elo` `[95% CI: +17.35, +214.90]`**, `0` time losses, `0` incidents) | Merged |
| E6 | #15 | PR #16 (`d7e0151`) | M4.3 Guarded NMP (zugzwang guard + verification), logarithmic LMR, RFP, Razoring, IIR, Futility/LMP/SEE pruning, capped check extensions, stability-aware time management + injectable `SearchClock` | `Regicide-M4.3-Selective` vs `Regicide-M4.2-PVS-SEE` (`Hash=16`, 10 pairs / 20 games, `1+0.03`, seed 43) | Startpos d8 `6,509` vs `674,897` nodes (`103x` cut); Startpos d13 in `89 ms`, Kiwipete d11 in `57 ms`; Match: **`20/0/0`** (`100.00%`, `penta=[0,0,0,0,10]`, 95% score LB `69.15%`, Elo LB **`+140.22`**, `0` time losses, `0` incidents) | Merged |
| E7 | #17 | PR #18 (`0c3691f`) | M5 Independent tapered classical evaluation (24-point MG/EG taper, MG/EG PSTs, doubled/isolated/connected/passed pawns + king proximity + rook behind passer, bishop pair, safe mobility, knight outposts, rook open/semi-open/7th rank, king shield + quadratic attacker danger, tempo, OCB/insufficient-material/50-move scaling, zero allocs) | `Regicide-M5-Classical` vs `Regicide-M4.3-Selective` (`Hash=16`, 10 pairs / 20 games, `1+0.03`, seed 50) + SF19 diagnostic (`5+0.1`, 2 pairs, 1T, `Hash=256`, seed 51) | 39/39 release tests pass (exact color-mirror symmetry, `alloc_delta=0`); Startpos d13 `152 ms` (`3.04 MNPS`), Kiwipete d11 `118 ms` (`2.94 MNPS`); Match vs M4.3: **`17/0/3`** (`85.00%`, `penta=[0,0,3,0,7]`, **`+301.33 Elo` `[95% CI: +128.73, +inf]`**, `0` incidents); vs SF19: `0/0/4` (`0` incidents, up to 177 plies; primary gap = classical eval ceiling + tactical depth) | Merged |
| E8 | #19 | `feat/19-concurrency-bench` | M5.1 Concurrent dev match runner (`--concurrency 1..8`, `--confirm` strict 1-game guard) + reproducible 16-position multi-phase `--bench [depth] [samples]` suite | Infrastructure / telemetry | `40/40` release tests pass (`0` lint); `selftest` passes sequential + concurrent resumable batches; `--concurrency 4` self-play (8 pairs / 16 games, `500+15`): `15.02 s` wall (`46.13 s` CPU, `3.07x` speedup), `3/10/3` (`50.00%`, `0` incidents), resume `newly_played=0`; `--bench 10 3` (1T, M5): `1,023,372` deterministic nodes, median `204 ms` `[199, 211]`, **`5.01 MNPS`** | Merged |
