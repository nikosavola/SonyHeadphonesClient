# Prevent deserialization exceptions from crashing across the C ABI (DoS)

**Labels:** `stability`, `safety`, `libmdr`, `priority: critical`

## Summary

`MDRHeadphones::PollEvents()` is the main pump, exposed to C callers as
`mdrHeadphonesPollEvents`. On the receive path it deserializes device packets,
and every `*::Deserialize` / `Read` helper throws `std::runtime_error` (via
`MDR_CHECK_MSG`) on any short or malformed-but-checksum-valid payload. That
exception is **not** caught on the `Handle` path and propagates out of
`PollEvents` through the C export to its C caller → `std::terminate`. A
malicious or simply buggy device can crash the client remotely (DoS).

## Finding

`libmdr/src/Headphones.cpp:127-179` (`MoveNext`) wraps only `TaskMoveNext` in a
`try/catch`. The `Handle(command, type, seqNum)` call at line 167 — which drives
`HandleCommandV2T1` / `HandleCommandV2T2` and thus all `Deserialize` calls — is
outside any handler. `PollEvents` (lines 20-40) adds none either.

Callsite chain:
`mdrHeadphonesPollEvents` (`Headphones.cpp:314`) → `PollEvents` → `MoveNext` →
`Handle` → `HandleCommandV2T*` → `T::Deserialize` (throws) → unwinds across the
`extern "C"` boundary → `std::terminate`.

## Fix

Wrap the unpack/`Handle` path in the same `try/catch` used for tasks: on
`std::exception`, store `e.what()` into `mLastError`, drain/discard the
offending packet, and return `MDR_HEADPHONES_ERROR` so the caller can surface
the error and recover instead of aborting the process.

Consider also marking the C exports so exceptions can never escape (a top-level
`catch(...)` in each `extern "C"` shim that can throw), since throwing across a
C ABI boundary is itself UB even before reaching the caller.

## Acceptance criteria

- [ ] A malformed inbound packet that passes framing/checksum but fails
      deserialization yields `MDR_HEADPHONES_ERROR` + a populated
      `GetLastError()`, never `std::terminate`.
- [ ] No `extern "C"` entry point in `libmdr` can propagate a C++ exception to
      its caller.
- [ ] Regression test feeding a crafted packet through `PollEvents` asserts
      graceful error return.
</content>
