# Eliminate UI busy-spin and per-frame allocations

**Labels:** `performance`, `client`, `priority: high`

## Summary

The desktop client renders in an uncapped loop with no vsync and no frame
pacing, pinning a CPU/GPU core at 100% and draining battery even when idle. On
top of that, the render loop performs per-frame heap allocations for labels.
Both are easy wins with large real-world impact for a background utility app.

## Findings

### 1. Uncapped render loop / no vsync — 100% CPU busy-spin — *High*
`client/SDLMain.cpp:104, 143-145`

`SDL_CreateRenderer(gWindow, nullptr)` never enables vsync, and the desktop loop
`while (!gShouldClose) mainLoop();` has no frame pacing (only `SDL_Delay(10)`
when minimized). The UI renders as fast as possible. This also defeats the
`Headphones.hpp` guidance to gate on `mdrConnectionPoll`, which the client only
ever calls with timeout 0 (`Client.cpp:628`).

**Fix:** enable vsync (`SDL_SetRenderVSync(gRenderer, 1)`) and/or add frame
delay; optionally block on the connection poll with a real timeout when
connected. Consider redrawing only on input/events when idle
(ImGui power-saving pattern).

### 2. Per-frame `fmt::format(...).c_str()` allocations — *Low*
`client/Client.cpp:680` (also `:537, :614`)

The menu label (`gDevice.mModelName`) is re-formatted and heap-allocated every
frame while connected.

**Fix:** cache the formatted string; rebuild only when the source changes.

## Why this matters

A headphone-control tray utility is expected to sit idle in the background. A
constant 100% core is the single most user-visible efficiency problem and is
trivially fixable.

## Acceptance criteria

- [ ] Idle CPU usage drops to near-zero (vsync-capped or event-driven redraw).
- [ ] No per-frame heap allocation for static/rarely-changing labels (verify
      with a profiler or allocation counter).
- [ ] Web (Emscripten) path continues to use `emscripten_set_main_loop` pacing.
</content>
