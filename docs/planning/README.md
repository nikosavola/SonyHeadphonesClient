# Engineering Improvement Plan

This directory contains a prioritized set of proposed improvements for
SonyHeadphonesClient, derived from a full-repository audit of the `rewrite`
branch. Each file is written as a ready-to-file GitHub issue (title, labels,
body with `file:line` references, and acceptance criteria).

The focus areas, per project priorities, are **code safety**, **stability**,
**DevOps**, and **performance**.

## Architecture context (why the findings are shaped this way)

- **`libmdr`** is a portable C++20 library implementing the Sony MDR V2
  protocol. It parses framed, escaped, checksummed packets coming **from the
  device** — i.e. from an untrusted external source over Bluetooth. The bulk of
  the safety findings concern hardening this parser.
- The runtime model is **cooperative and single-threaded**: `MDRHeadphones`
  state (`gDevice`) is only ever mutated from the render thread via
  `PollEvents()`/`Invoke()`. So the classic "UI thread vs. poll thread" data
  races on device state do **not** exist. The real cross-thread surface is the
  per-platform connection backends (macOS and Windows-BLE run their own I/O
  threads) whose error strings and connection flags the UI reads.
- Serialization/validation code under `libmdr/**/Generated/` is produced by a
  bespoke LLVM/libTooling codegen (`tooling/`). The generated files are
  **committed** to the repo, and CI builds with `MDR_ENABLE_CODEGEN=OFF`, so
  there is no protection against the committed output drifting from the headers.

## Priority summary

| # | Title | Area | Severity |
|---|-------|------|----------|
| 01 | Harden protocol deserialization against malformed device input (OOB reads) | libmdr / safety | Critical |
| 02 | Prevent deserialization exceptions from crashing across the C ABI (DoS) | libmdr / stability | Critical |
| 03 | Fix heap buffer overflows & unsafe DBus reads in device enumeration | platform / safety | Critical |
| 04 | Fix use-after-free / null-deref in client connection lifecycle | client / safety | Critical |
| 05 | Close socket / handle / DBus leaks on backend error paths | platform / stability | High |
| 06 | Make async backend error strings & connection state thread-safe | platform / safety | High |
| 07 | libmdr framing & protocol correctness bugs | libmdr / stability | High |
| 08 | Client robustness: exception coverage, switch fall-through, stale index | client / stability | High |
| 09 | Eliminate UI busy-spin and per-frame allocations | client / performance | High |
| 10 | Optimize libmdr I/O hot paths | libmdr / performance | Medium |
| 11 | CI quality gates: codegen-drift check, tests, lint, sanitizers | devops / ci | High |
| 12 | Supply-chain & CI hardening: pin deps/actions, cache, least privilege | devops / security | High |
| 13 | Release automation & developer experience | devops / dx | Medium |

## Suggested sequencing

1. **Safety first (01–04):** these are remotely/locally triggerable memory-safety
   defects. 01, 02, and 03 are reachable from device-controlled input.
2. **Stability (05–08):** leaks, races, and correctness bugs that degrade
   long-running sessions and reconnection.
3. **Add the safety net (11):** an ASan + unit-test + codegen-drift CI job makes
   every subsequent change verifiable; ideally land alongside the fixes so the
   parser fuzz/unit tests lock in 01–02.
4. **Performance (09–10)** and **remaining DevOps (12–13)** can proceed in
   parallel.
</content>
</invoke>
