# Regicide Baseline — Host, Blood Toolchain, and Stockfish 19

## 1. Host Environment

- **Hardware:** Apple M4 — 10 physical cores (4 Performance + 6 Efficiency), 32 GiB unified memory (`34,359,738,368` bytes)
- **OS:** macOS 27.3.1 (Build `26C91`), Darwin `27.3.0` (`RELEASE_ARM64_T8132`, `arm64`)
- **Xcode CLT:** `/Library/Developer/CommandLineTools`, package `com.apple.pkg.CLTools_Executables` version `27.3.0.0.1796019205`
- **C Linker / Compiler:** Apple clang `21.0.0` (`clang-2100.5.3.3`, target `arm64-apple-darwin27.3.0`)
- **Blood Toolchain:** `blood 0.0.24 (store vintage #e480e909)` (the version used for this baseline; `workspace.blood` has the current pin)
- **Release Build Flags:** `BLOOD_CPU=apple-m4 blood build regicide.main -o ./regicide --opt 3 --lto full`

## 2. Repository Verification

- **Remote:** `https://github.com/Adolanium/regicide`
- **Visibility readback:** `{"isPrivate": true, "visibility": "PRIVATE"}`
- **GitHub Actions permissions readback:** `{"enabled": false, "sha_pinning_required": false}`
- **Root metadata commit (`main`):** `70f6da5bc90ed511708ca855d1aa88e815830fca`

## 3. Release-Mode Blood 0.0.24 Primitive Probe on Apple M4

Source: `core/src/probe.blood` and `core/src/probe_tests.blood` (initially probed on `0.0.19`, upgraded and re-verified on `0.0.24`).

| Primitive | Blood API | Verified Behavior | Disassembly / Measurement |
|---|---|---|---|
| 64-bit wrapping & shifts | `@overflow(wrap)` | Zero overflow/shift traps in hot loop | Straight `madd`, `add`, `lsl`, `lsr`, `eor` |
| Population count | `u64.popcount()` | Exact match | `fmov d0, x8` / `cnt.8b v0, v0` / `addv.8b b0, v0` / `fmov x15, d0` |
| Trailing zeros | `u64.trailing_zeros()` | Exact match | `rbit x16, x8` / `clz x16, x16` |
| Leading zeros | `u64.leading_zeros()` | Exact match | `clz x17, x8` |
| Clear lowest bit | `u64.clear_lowest()` | Exact match | `and x12, x12, x8` |
| Fixed buffers (`[u64; 64]`) | Stack arrays + slice borrow | Zero heap allocations (`alloc_delta=0`) | Verified via `std.perf.heap_allocs()` delta |
| Monotonic clock | `std.perf.now_ns()` (`CLOCK_UPTIME_RAW`) | Monotonic ns delta (`2958 ns` for 2048 iters on `0.0.24`) | ~1.4 ns/iteration |
| Stdio flush | `std.sys.Stdio.write_out` | Verified via `Stdio.Capture` & live stdout | Single write syscall |
| Atomics & Cancellation | `std.sync.Atomic<u64>`, `CancelSource`, `PoolTasks` | `atomic_sum=10000` (2×5000), `cancel_observed=true` | Lock-free `Relaxed`/`Acquire` atomics |
| SIMD `i16x8` CReLU+madd | `std.simd.i16x8.{load_slice, max, min, madd}` | Exact scalar oracle match (incl. tail) | `ldr q3`, `smax.8h`, `smin.8h`, `smull`/`smull2`, `uzp1`/`uzp2`, `add.4s`, `addv.4s` |
| SIMD `i8x16` dot product | `std.simd.i8x16.{load_slice, sdot}` | Exact scalar oracle match (incl. tail) | Fully unrolled `ldp q1, q2` + `sdot.4s` + `addv.4s` |

### Key M4 Codegen Findings
1. Blood `0.0.19` lowers `popcount`, `trailing_zeros`, `leading_zeros`, and `clear_lowest` under `@overflow(wrap)` to optimal branchless ARM64 instructions with zero traps or spills.
2. `std.simd.i8x16.sdot` emits native ARMv8.2-A NEON `sdot.4s` instructions with pair-loads (`ldp`) and zero bounds checks inside fixed-length loops — ideal for quantized NNUE hidden layers on Apple M4.
3. `std.simd.i16x8.madd` lowers to `smull` + `smull2` + `uzp1` + `uzp2` + two `add.4s` (emulating pairwise adjacent accumulation). Where pairwise ordering is not needed, `i8x16.sdot` offers higher throughput per instruction.

## 4. Official Stockfish 19 (`sf_19`) Baseline (External)

Stored strictly outside the repository at `/Users/adolan/.cache/regicide-external/sf_19/`.

- **Release:** `https://github.com/official-stockfish/Stockfish/releases/tag/sf_19` (published `2026-09-05T08:33:17Z`)
- **Archive:** `stockfish-macos-universal.tar.gz` (`82,323,876` bytes)
- **Archive SHA-256:** `a1f0e3bcc5a6927a11fe6fc8e54a779754645f3c2bae2cf13420fd1957adaa77` (verified against GitHub release digest)
- **Executable:** `stockfish-macos-universal` (Mach-O universal `x86_64` + `arm64`, executed natively as `arm64`)
- **Executable SHA-256:** `8eed61129d1493c5d1f2fd9323f0c54c47ac49319911fbde18c6b9c87e8b13c5`
- **UCI Identity:** `Stockfish 19` by `the Stockfish developers (see AUTHORS file)`
- **Compiler Report:** `clang++ 17.0.0 on Apple`, `apple-silicon`, `64bit NEON_DOTPROD POPCNT`
- **Default Network:** `nn-1a298aa575a0.nnue` (`109 MiB`, `(86896, 1024, 32, 32, 1)`)
- **Strength Limiting:** Verified off by default (`Skill Level = 20`, `UCI_LimitStrength = false`)
- **Startpos `eval` Check:** `NNUE evaluation -1 (side to move, internal units)`, `Final evaluation +0.00 (white side)`
- **Baseline `bench 16 1 13 default depth` on this M4:**
  - Total time: `2,006 ms`
  - Nodes searched: `2,497,913`
  - Speed: `1,245,220 nps`
