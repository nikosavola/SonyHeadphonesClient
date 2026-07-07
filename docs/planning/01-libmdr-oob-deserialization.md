# Harden protocol deserialization against malformed device input (out-of-bounds reads)

**Labels:** `safety`, `security`, `libmdr`, `priority: critical`

## Summary

`libmdr` parses framed packets received **from the headphones** — an external,
untrusted source over Bluetooth. Several parsing paths index into buffers and
compute sizes without first validating that enough bytes are present. A
malformed, truncated, or malicious packet (whose outer markers/checksum can
still be valid) can trigger out-of-bounds reads and undefined behavior. This is
reachable in normal operation from a buggy device or a hostile BT peer.

## Findings

### 1. `MDRUnpackCommand` indexes the unescaped buffer with no length check — *Critical*
`libmdr/src/Command.cpp:110-117`

After stripping markers and unescaping, the code reads `command[0]`,
`command[1]`, does `command.subspan(2)`, reads `command[0..3]` for the size,
`data = command.subspan(4)`, and `data.back()` — **with no length check** on the
unescaped buffer. `Unescape` legitimately returns an empty buffer for an
empty/short payload (or `{}` on a malformed escape). A packet as small as
`> <` yields an empty span, so `command[0]` is an OOB read; `subspan(2)` /
`subspan(4)` with offset > size is UB; `data.back()` on empty is UB. The
length validation at line 126 happens far too late.

**Fix:** after unescaping, `if (command.size() < 7) return INCOMPLETE;`
(2 for type/seq + 4 for size + 1 checksum) before any indexing/subspan, and
guard `data` non-empty before `.back()`.

### 2. `MDRArray::Read` — unchecked element count + `maxSize` underflow — *High*
`libmdr/include/mdr/Protocol.hpp:318-327`

Reads the count byte with no `maxSize >= 1` check, then `maxSize--` (underflows
to `SIZE_MAX` if `maxSize == 0`), `resize(count)` with an attacker-controlled
`count`, and loops calling `T::Read(..., maxSize)` relying entirely on each
element's own bounds check — which passes against a wrapped-huge `maxSize`.
Reachable via device-sent `deviceList` (paired-device parsing).

**Fix:** check `maxSize >= 1` before reading the count, and bound the loop on
remaining bytes each iteration.

### 3. `MDRPodArray::Read` — off-by-one OOB + missing size guard — *High*
`libmdr/include/mdr/Protocol.hpp:278-287`

The count byte is consumed but `MDR_CHECK_MSG(size <= maxSize, ...)` compares
against the pre-consumption `maxSize`; only `maxSize - 1` bytes actually remain,
so an exact-fit `count` causes a 1-byte OOB `memcpy`. There is also no
`maxSize >= 1` check before reading the count byte.

**Fix:** `MDR_CHECK_MSG(size + 1 <= maxSize, ...)` and guard the count-byte read.

### 4. `MDRPrefixedString::Read` — `maxSize` underflow → OOB `memcpy` — *High*
`libmdr/include/mdr/Protocol.hpp:241-249`

Reads the length byte with no check, then `maxSize--`; if entered with
`maxSize == 0` it underflows to `SIZE_MAX`, so `MDR_CHECK_MSG(len <= maxSize)`
always passes and `memcpy` reads up to 255 bytes OOB.

**Fix:** `MDR_CHECK_MSG(maxSize >= 1, ...)` before reading the length byte.

### 5. `HandleLogParamT1` — multiple unchecked OOB reads — *High*
`libmdr/src/HeadphonesV2T1.cpp:737-764`

`cmd[1]`, `cmd[2]`, `cmd[3]` are indexed with no size check; `begin = &cmd[3]`
can form a past-the-end pointer; `MDRPrefixedString::Read(&begin, res,
cmd.size())` passes the *full* `cmd.size()` as the remaining budget even though
`begin` is already advanced 2–3 bytes (over-reads); and
`std::string(cmd.begin() + 4, cmd.end())` with `cmd.size() < 4` constructs from
an inverted (first > last) range → UB. Already author-flagged
"rawdogged parsing - FIXME".

**Fix:** validate `cmd.size()` at each step and pass the correct remaining length.

### 6. Signed left-shift into the sign bit when assembling the size — *Low*
`libmdr/src/Command.cpp:114`

`command[0] << 24u` promotes the `UInt8` to `int`; for bytes ≥ `0x80` this
shifts into the sign bit (signed overflow, UB).

**Fix:** assemble the value via `uint32_t`. (Note: the result is wrapped in
`Int32BE`, which byte-swaps, and the later `operator int32_t` swaps back — a
confusing no-op round-trip worth cleaning up while here.)

## Why this matters

These are the highest-risk defects in the codebase: they are reachable from
device-controlled input with no privilege, can crash the app, and (for the
`memcpy` cases) constitute out-of-bounds memory access. They also block a clean
AddressSanitizer CI run (see issue 11).

## Acceptance criteria

- [ ] Every read/index/`subspan`/`memcpy` on device input is preceded by a
      length check; no path can index past the buffer or underflow `maxSize`.
- [ ] A corpus of malformed packets (empty payload, truncated header, oversized
      length prefixes, exact-fit arrays, inverted ranges) is parsed without OOB
      access — verify under ASan/UBSan.
- [ ] Add unit tests / a small fuzz target for `MDRUnpackCommand` and the
      `Read` helpers covering the above.
</content>
