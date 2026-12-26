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
| E0 | #3 | `feat/3-baseline-probe-scaffold` | M0 Blood `0.0.19` probe & workspace scaffold | N/A (baseline) | 5/5 probe tests pass (`--release`), `alloc_delta=0`, native `cnt.8b`/`rbit+clz`/`sdot.4s` verified on M4 | Merged |
