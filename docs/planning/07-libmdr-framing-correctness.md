# libmdr framing & protocol correctness bugs

**Labels:** `stability`, `libmdr`, `priority: high`

## Summary

A cluster of correctness bugs in the framing/receive path and protocol handlers.
Individually small, together they cause latent buffer garbage, a stuck receive
buffer, and incorrect device-capability gating (notably on WH-1000XM6). None are
memory-safety issues, but they degrade reliability.

## Findings

### 1. End marker is never consumed — stray bytes accumulate — *Medium*
`libmdr/src/Headphones.cpp:166` and `:175`

`mRecvBuf.erase(mRecvBuf.begin(), commandEnd)` erases up to but **not
including** the `kEndMarker` byte, leaving a stray `<` in the buffer after every
packet (both the OK and BAD_MARKER/BAD_CHECKSUM cases). `packedCommand` was
built as `{commandBegin, commandEnd + 1}`, so the erase should also reach
`commandEnd + 1`.

**Fix:** erase to `commandEnd + 1`.

### 2. Size-valid-but-mismatched packet stalls the receive buffer — *Medium*
`libmdr/src/Command.cpp:126-127` with `libmdr/src/Headphones.cpp:168`

A packet with intact markers and a correct checksum but a declared `outSize` not
matching the payload returns `INCOMPLETE`; `MoveNext` then performs no erase, so
the packet is never drained and every subsequent poll re-parses it (livelock on
that frame).

**Fix:** treat a size mismatch as a discardable framing error (erase past the
end marker), not `INCOMPLETE`.

### 3. `HandleProtocolInfoT1` sets `hasTable2` from the wrong field — *High (functional)*
`libmdr/src/HeadphonesV2T1.cpp:16`

`.hasTable2 = res.supportTable1Value == ...ENABLE` is a copy-paste bug; the
struct has a distinct `supportTable2Value` (confirmed at
`ProtocolV2T1.hpp:1163`). `hasTable2` therefore always equals `hasTable1`, so
Table2 command gating (init / voice-guidance / pairing) is wrong on devices that
differ between the two tables.

**Fix:** use `res.supportTable2Value`.

### 4. `Int24BE::operator=` corrupts the high byte — *Medium*
`libmdr/include/mdr/Protocol.hpp:111` (and `:106`)

`high = v & 0xFF;` should be `high = (v >> 16) & 0xFF;` — it duplicates the low
byte and drops bits 16–23. `operator int32_t` (line 106) also treats `low` as
the most-significant byte, inconsistent with the assignment's ordering, so
round-tripping is broken. Currently only `bluetoothClassOfDevice` uses it, which
limits impact.

**Fix:** correct the shift and make read/write byte order consistent; add a
round-trip unit test.

## Acceptance criteria

- [ ] After parsing a packet the receive buffer contains no leftover marker
      bytes.
- [ ] A checksum-valid packet with a mismatched declared size is discarded, not
      retried forever.
- [ ] `hasTable2` reflects `supportTable2Value`; Table2-gated features work on a
      device where the tables differ.
- [ ] `Int24BE` round-trips a 24-bit value correctly (unit test).
</content>
