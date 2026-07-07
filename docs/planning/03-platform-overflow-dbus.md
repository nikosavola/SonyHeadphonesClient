# Fix heap buffer overflows & unsafe DBus reads in device enumeration

**Labels:** `safety`, `security`, `platform`, `priority: critical`

## Summary

The Windows and Linux device-enumeration backends copy Bluetooth device names
into a fixed `char szDeviceName[128]` using the *source* length as the bound,
which overflows the heap array for long names (BT names can be up to 248 bytes).
The Linux DBus property reader also dereferences an unchecked/possibly-NULL
pointer with no type validation. All are driven by attacker-influenceable input
(a nearby device's advertised name / DBus reply).

## Findings

### 1. Windows: `strncpy` bounded by source length → heap overflow — *Critical*
`libmdr/src/Platform/Windows/PlatformWindows.cpp:312-313`

`strncpy(back.szDeviceName, szName.c_str(), szName.size() + 1)` copies the full
name into a fixed `char[128]`. A device name longer than 127 bytes overruns the
heap array.

**Fix:** bound by `sizeof(back.szDeviceName) - 1` and force-terminate (as the
BLE backend already does at `PlatformWindowsBLE.cpp:238-239`).

### 2. Linux: same `strncpy` overflow — *Critical*
`libmdr/src/Platform/Linux/PlatformLinux.cpp:184-185`

`strncpy(..., name.size() + 1)` into `szDeviceName[128]`; a DBus device `Name`
longer than 127 bytes overflows the heap array.

**Fix:** bound by `sizeof(...) - 1` and NUL-terminate.

### 3. Linux DBus: type-confusion + NULL deref in property read — *High*
`libmdr/src/Platform/Linux/DBusHelper.cpp:262-265`

`dbus_get_property` recurses into the reply variant and calls
`dbus_message_iter_get_basic(&subargs, &interface)` with **no** arg-type check;
if the property isn't a string this is type-confusion UB, and if `interface`
stays `NULL`, `std::string(interface)` at line 265 is a null-deref.

**Fix:** verify `dbus_message_iter_get_arg_type(...) == DBUS_TYPE_STRING` and
guard NULL before constructing the string.

### 4. MAC address strings are used unvalidated — *Medium*
`libmdr/src/Platform/Platform.hpp:37-51`, `PlatformWindows.cpp:98`,
`PlatformLinux.cpp:144`

`macAddressToULL` returns `~0ULL` on parse failure; only the BLE backend
(`PlatformWindowsBLE.cpp:296-302`) checks this sentinel. The classic Windows/
Linux backends feed unvalidated MAC strings straight into the address (`str2ba`
result unchecked on Linux), so a malformed MAC silently targets a bogus address
instead of erroring.

**Fix:** validate the conversion / `str2ba` result before connecting.

## Acceptance criteria

- [ ] Device-name copies are bounded by the destination size and always
      NUL-terminated on every backend; verified with a 200-byte name under ASan.
- [ ] DBus property reads validate the value type and never construct a string
      from NULL.
- [ ] Malformed MAC input returns `MDR_RESULT_ERROR_BAD_ADDRESS` rather than
      connecting to a bogus address.
</content>
