# Fix use-after-free / null-deref in client platform connection lifecycle

**Labels:** `safety`, `stability`, `client`, `priority: critical`

## Summary

The client's per-platform connection glue (`clientPlatformConnection*`) has
several lifecycle bugs: macOS can never obtain a connection, three backends
leave a dangling `gConn` after destroy (use-after-free on next use), and the
connecting path dereferences a possibly-null connection. These are correctness
defects that make macOS non-functional and can crash on reconnect.

## Findings

### 1. macOS: missing `return` — connection never obtained — *Critical*
`client/Platform/MacOS/PlatformMacOS.cpp:24`

`clientPlatformConnectionGet()` calls `mdrConnectionMacOSGet(gConn)` but omits
`return`, so it always falls through to `return nullptr` (line 25). macOS can
never get a live connection; every downstream `conn` is null.

**Fix:** `return mdrConnectionMacOSGet(gConn);` (mirror Linux at line 24).

### 2. `gConn` left dangling after destroy → use-after-free — *Critical*
`client/Platform/Linux/PlatformLinux.cpp:16-20`,
`client/Platform/MacOS/PlatformMacOS.cpp:16-20`,
`client/Platform/Emscripten/PlatformEmscripten.cpp:17-21`

`clientPlatformConnectionDestroy()` frees `gConn` but never nulls it. The next
`clientPlatformConnectionGet()` passes its `if (gConn)` guard and dereferences
freed memory. Windows (lines 22-24) correctly nulls both.

**Fix:** set `gConn = nullptr;` after destroy on all three backends.

### 3. Connecting path dereferences possibly-null `conn` — *Medium*
`client/Client.cpp:628`

`DrawDeviceConnecting` calls `mdrConnectionPoll(conn, 0)` with no null check;
combined with #1 this is a null-deref on macOS, and it assumes non-null
generally.

**Fix:** `if (!conn) { connState = CONN_STATE_DISCONNECTED; return; }`.

### 4. Missing double-init guard — *Low*
`client/Platform/Linux/PlatformLinux.cpp:13`,
`client/Platform/MacOS/PlatformMacOS.cpp:13`,
`client/Platform/Emscripten/PlatformEmscripten.cpp:14`

`clientPlatformConnectionInit` overwrites `gConn` from `...Create()` without the
guard Windows has (`PlatformWindows.cpp:11`). A second init without destroy
leaks the previous connection.

**Fix:** add the same `MDR_CHECK_MSG` double-init guard on all backends.

## Acceptance criteria

- [ ] macOS obtains a working connection and can connect to a device.
- [ ] Connect → disconnect → connect cycles do not touch freed memory (verify
      under ASan): `gConn` is null after every destroy.
- [ ] The connecting UI path is null-safe.
</content>
