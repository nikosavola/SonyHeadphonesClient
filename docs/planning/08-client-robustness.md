# Client robustness: exception coverage, switch fall-through, stale device index

**Labels:** `stability`, `client`, `priority: high`

## Summary

The client's render loop has gaps that turn recoverable conditions into crashes
or corrupted UI state: the exception handler catches too narrow a type, an event
`switch` falls through after a disconnect, and a persistent device index can go
out of bounds after the device list shrinks.

## Findings

### 1. `ExceptionHandler` catches only `std::runtime_error` — *High*
`client/Client.cpp:510-521`

`fmt::format_error`, `std::bad_alloc`, `std::length_error`, `std::out_of_range`,
etc. escape; nothing in the SDL main loop (`SDLMain.cpp:143-145`, `mainLoop`)
catches them → `std::terminate`.

**Fix:** catch `const std::exception&` (and add a `catch(...)`), and/or wrap
`mainLoop`.

### 2. Missing `break` after `MDR_HEADPHONES_ERROR` — fall-through on disconnect — *Medium*
`client/Client.cpp:1382-1389`

After `mdrConnectionDisconnect` + setting `CONN_STATE_DISCONNECTED`, control
falls through into `MDR_HEADPHONES_EVT_DEVICE_INFO` and calls
`MaterialYouTheme::ApplyForModelColor(gDevice.mModelColor)` on a
just-disconnected device.

**Fix:** add `break;` after line 1385.

### 3. Stale `deviceIndex` → out-of-bounds device access — *High*
`client/Client.cpp:583, 602`

`static int deviceIndex` persists across refreshes; after a `Refresh` shrinks
the list, a stale index (e.g. 4 with 2 devices) is used in
`devices[deviceIndex]` (`std::span::operator[]`, no bounds check) → OOB read.
`BeginDisabled(devices.empty())` only guards emptiness, not index validity.

**Fix:** clamp `deviceIndex` to `[0, nDeviceInfo)` before use and reset it in
`RefreshDeviceList`.

### 4. `DrawDeviceControls` header/tabs drawn outside the exception handler — *Medium*
`client/Client.cpp:1364-1367` vs `:1368`

`ImGui::BeginChild` (1364) / `EndChild` (1367) and the header/tab draws are
outside `ExceptionHandler`. A throw from `DrawDeviceControlsHeader`/`Tabs`
(e.g. `fmt::format` at line 680) unwinds past `EndChild`, leaving the ImGui
window/ID stack imbalanced (only saved today by `ConfigErrorRecovery`).

**Fix:** wrap the whole body in the handler, or use a scoped RAII child guard.

### 5. Device-list memory leak / stale static pointer — *Medium*
`client/Client.cpp:532-533, 599-607`

`static MDRDeviceInfo* pDeviceInfo` is freed only on platform switch (574-575).
On a successful `Connect` the popup closes without freeing the list → leak, and
the static keeps a stale pointer into the next discovery session.

**Fix:** free `pDeviceInfo` when leaving the discovery state / on successful
connect.

### 6. Runtime-selected string used as a format string — *Low*
`client/Client.cpp:1300, 1318`

`ImGui::Text(cond ? PSI_OK : PSI_REMOVE)` passes a runtime-selected string as
the format string. Safe only because the macros contain no `%`; brittle.

**Fix:** use `ImGui::TextUnformatted(...)`.

## Acceptance criteria

- [ ] Any `std::exception` thrown during rendering is caught and surfaced,
      never terminates the app.
- [ ] Disconnect handling does not fall through into device-info handling.
- [ ] Selecting/using a device after a shrinking refresh cannot read out of
      bounds.
- [ ] No device-list leak across connect/refresh cycles.
</content>
