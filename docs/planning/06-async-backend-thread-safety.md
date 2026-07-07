# Make async backend error strings & connection state thread-safe

**Labels:** `safety`, `stability`, `platform`, `priority: high`

## Summary

The runtime is otherwise cooperative single-threaded, but the macOS and
Windows-BLE backends run their own I/O threads (a connect `jthread`,
IOBluetooth run-loop delegates). These threads write connection flags and error
strings that the UI/poll thread reads via `GetLastError` — with no
synchronization. This is a genuine data race that can dangle a reallocated
`std::string` buffer or read torn state, most visibly around connect/disconnect.
The macOS `GetLastError` additionally returns a transient autoreleased pointer.

## Findings

### 1. Windows BLE: `lastError` data race — *High*
`libmdr/src/Platform/Windows/PlatformWindowsBLE.cpp:79` (decl) with writes at
`269/275/317/377/497/503/641/703` and the read at `719`

`lastError` is a plain `std::string` written by the background connect `jthread`
and the notification/`Send` paths while `GetLastError` reads `.c_str()` from the
polling thread — the buffer can be reallocated mid-read and dangle.

**Fix:** guard `lastError` with a mutex, or store into a fixed atomically-swapped
buffer; snapshot under lock in `GetLastError`.

### 2. macOS: `nonatomic` connection state raced across threads — *High*
`libmdr/src/Platform/MacOS/PlatformMacOS.mm:21-22, 143-162, 219, 262-276`

`isConnected` / `isConnecting` / `lastError` are `nonatomic` properties written
from IOBluetooth delegate callbacks (run-loop thread) and read from
`Poll`/`Recv`/`Send`.

**Fix:** make these atomic or guard them with the existing `_bufferMutex`.

### 3. macOS: `GetLastError` returns a dangling inner pointer — *High*
`libmdr/src/Platform/MacOS/PlatformMacOS.mm:323-333`

Returns `[self->delegate.lastError UTF8String]`, whose lifetime ends with the
string/autorelease pool; the C API contract requires a stable non-null pointer.

**Fix:** cache into a `std::string`/char member and return that.

### 4. macOS: async `writeAsync` may use freed buffer — *High*
`libmdr/src/Platform/MacOS/PlatformMacOS.mm:130-135, 239-241`

`sendData` passes `(void*)data.bytes` from an autoreleased `NSData` created in
`Send`'s `@autoreleasepool`. `writeAsync` is asynchronous and does not retain
the buffer, so the bytes may be freed when the pool drains before the transfer
completes — use-after-free.

**Fix:** retain the `NSData` for the write's lifetime (e.g. via `refcon`,
released in the write-complete delegate).

### 5. UI reads racy/transient error string — *Medium*
`client/Client.cpp:651, 1413`

The render thread calls `mdrConnectionGetLastError(conn)` and feeds it to
`ImGui::Text` while the backend mutates it from another thread (see #1, #3).

**Fix:** resolved once backends return a stable, lock-protected snapshot.

### 6. Windows BLE: re-`Connect` without `Disconnect` overwrites in-flight state — *Low*
`libmdr/src/Platform/Windows/PlatformWindowsBLE.cpp:307`

Assigning `ptr->connectThread` while a previous connect `jthread` still runs
relies on move-assignment to stop+join, blocking the caller, and prior WinRT
handles (`device`/`service` at 314/384) may be overwritten mid-use.

**Fix:** explicitly stop/join and clear state before starting a new connect.

## Acceptance criteria

- [ ] All shared backend state (error strings, connection flags) is accessed
      under a lock or via atomics; `GetLastError` returns a stable pointer.
- [ ] Async writes retain their payload until completion.
- [ ] A ThreadSanitizer run over a connect/disconnect/error cycle on macOS and
      Windows-BLE is clean.
</content>
