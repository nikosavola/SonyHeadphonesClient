# Optimize libmdr I/O hot paths

**Labels:** `performance`, `libmdr`, `platform`, `priority: medium`

## Summary

The receive/parse path uses `std::deque<UInt8>` byte buffers, rescans the whole
buffer on every poll, and allocates several temporary buffers per packet. On
Windows-BLE, a fresh `std::thread` with COM apartment init/uninit is spawned per
`Send`. None are correctness issues, but they add avoidable overhead to a loop
that runs every frame.

## Findings

### 1. `std::deque<UInt8>` for the byte streams — *Low*
`libmdr/include/mdr/Headphones.hpp:388`

Per-byte `std::deque` has high per-element overhead and poor locality;
`std::ranges::find` and the per-poll copy in `MoveNext` are slower than on a
contiguous buffer.

**Fix:** use a ring buffer, or a `std::vector` with a consumed-offset / head
index.

### 2. `MoveNext` rescans the whole buffer every poll — *Low*
`libmdr/src/Headphones.cpp:155-156`

`find(kStartMarker)` + `find(kEndMarker)` run O(n) on each `PollEvents` even when
the frame is incomplete.

**Fix:** cache a scan cursor so partial frames aren't rescanned from the start.

### 3. Multiple allocations/copies per packet in pack/unpack — *Low*
`libmdr/src/Command.cpp:74-95, 107-129`

Each outbound command allocates `unescaped` + `escaped` + `res`; each inbound
one allocates `unescaped` + `outData`, plus the `packedCommand` copy in
`MoveNext`.

**Fix:** reuse scratch buffers (thread-local or member) to cut allocator churn.

### 4. Windows BLE: a thread + COM apartment per `Send` — *Low*
`libmdr/src/Platform/Windows/PlatformWindowsBLE.cpp:142-189, 628-649`

`RunOnMTA` / `RunOnMTAVoid` spawn a fresh `std::thread` and
`init_apartment`/`uninit_apartment` on every `Send` and `GetDevicesList`; on a
hot send path this is heavy.

**Fix:** use a persistent MTA worker or `winrt::resume_background`.

## Acceptance criteria

- [ ] Receive path uses a contiguous buffer with no full-buffer rescans on
      partial frames.
- [ ] Steady-state send/receive performs no per-packet heap allocations beyond
      what's strictly required.
- [ ] Windows-BLE `Send` does not spawn a thread per call.
- [ ] Behavior verified unchanged by the parser unit tests (issue 11).
</content>
