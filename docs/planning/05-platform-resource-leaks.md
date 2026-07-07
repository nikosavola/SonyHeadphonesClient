# Close socket / handle / DBus leaks on backend error paths

**Labels:** `stability`, `platform`, `priority: high`

## Summary

Several platform backends leak OS resources (sockets, Windows `HANDLE`s, DBus
sessions) on error paths, and one uses the wrong sentinel/return convention for
socket file descriptors. Over a long session with repeated connect/enumerate
attempts these leaks accumulate and can exhaust handles; the sentinel bug can
make a failed socket look successful.

## Findings

### 1. Linux: wrong fd sentinel — `fd == 0` vs `fd == -1` — *Critical (correctness)*
`libmdr/src/Platform/Linux/PlatformLinux.cpp:45-46`

`ptr->fd = socket(...); if (!ptr->fd)` tests for `0`, but `socket()` returns
`-1` on failure. A failed socket (`-1`) passes the check and is then used in
`setsockopt`/`connect`; conversely `fd == 0` (a legitimate descriptor) is
treated everywhere as "disconnected."

**Fix:** check `fd < 0`, and use `-1` (not `0`) as the closed sentinel
throughout (the `!fd` checks at 69, 78, 97, 156 and resets at 70, 149).

### 2. Windows: no-radio branch falls through and uses an uninitialized `HANDLE` — *High*
`libmdr/src/Platform/Windows/PlatformWindows.cpp:256-282`

When `BluetoothFindFirstRadio` fails with `ERROR_NO_MORE_ITEMS`, the code sets
`*ppList=nullptr` / `*pCount=0` but does **not** return; it falls into the
`do { ... } while` loop and uses the uninitialized `HANDLE radio` (line 254) in
`BluetoothFindFirstDevice`.

**Fix:** `return MDR_RESULT_OK;` in the no-radio branch.

### 3. Windows: find-handle leaks on enumeration error returns — *High*
`libmdr/src/Platform/Windows/PlatformWindows.cpp:296-299, 316-320, 324-328`

Early error returns leak find handles: line 298 returns without closing
`deviceFindHandle` or `radioFindHandle`; line 319 returns without closing
`radioFindHandle`.

**Fix:** close both find handles before every early return (ideally an RAII
wrapper).

### 4. Linux: RFCOMM socket leak on failed connect — *High*
`libmdr/src/Platform/Linux/PlatformLinux.cpp:53-61`

`Connect` early-returns on `serviceUUIDtoBytes` failure (line 54) and on
`sdp_connect_nb` failure (line 60) without `close(ptr->fd)`.

**Fix:** close `fd` and reset the sentinel before returning.

### 5. Linux: SDP session + socket leak in `Poll` — *High*
`libmdr/src/Platform/Linux/PlatformLinux.cpp:126-136`

The `res < 0` path (128) and the `ch == 0` path (134) return
`MDR_RESULT_ERROR_NET` without `sdp_close(ptr->sdpSession)` or `close(ptr->fd)`.

**Fix:** clean up both on these error paths.

### 6. Linux: no destructor / unchecked `dbusConn` — *Medium*
`libmdr/src/Platform/Linux/PlatformLinux.cpp:176` and the `MDRConnectionLinux`
type

`GetDevicesList` calls `dbus_list_adapters(ptr->dbusConn)` without checking that
`dbusConn` is non-NULL (construction at line 33 can yield NULL) → NULL flows
into `dbus_connection_send_with_reply_and_block` → assert/crash. Also
`MDRConnectionLinux` has no destructor, so `dbusConn` is never
`dbus_connection_unref`'d and `fd`/`sdpSession` leak if destroyed while open.

**Fix:** null-check `dbusConn`; add a destructor that unrefs the bus and closes
fd/session.

### 7. Windows: `WSAStartup` never paired with `WSACleanup`; racy global init — *Low*
`libmdr/src/Platform/Windows/PlatformWindows.cpp:16, 57-66`

`gWSAStartup` is a non-atomic global with no locking (concurrent `Connect` races
on it), and `WSACleanup` is never called (process-lifetime leak).

**Fix:** use `std::once_flag` / atomic init and pair cleanup appropriately.

## Acceptance criteria

- [ ] Repeated connect/disconnect and enumerate cycles show no growth in open
      file descriptors / handles (verify with `/proc/<pid>/fd`, Handle viewer).
- [ ] Linux uses `-1` as the fd sentinel consistently; a failed `socket()` is
      detected.
- [ ] All error paths in Windows enumeration and Linux connect/poll release
      their resources.
</content>
