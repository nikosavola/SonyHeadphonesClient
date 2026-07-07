# Supply-chain & CI hardening: pin deps/actions, cache, least privilege

**Labels:** `devops`, `security`, `ci`, `priority: high`

## Summary

The build is not reproducible or supply-chain-hardened: third-party sources and
GitHub Actions are pinned to mutable tags rather than commit SHAs, FetchContent
re-clones large deps on every run with no cache, the build workflow grants the
default (over-broad) token scope, and there is no concurrency cancellation. Some
of these are quick, high-leverage hardening steps.

## Findings

### 1. Dependencies pinned to mutable tags, not SHAs; no hash verification — *High*
`contrib/CMakeLists.txt:7, 15, 23` (`fmt 12.1.0`, `SDL release-3.2.26`,
`imgui v1.92.7`) with `GIT_SHALLOW TRUE`

Git tags can be force-moved; there is no `URL_HASH`/commit-SHA pinning, so builds
aren't bit-reproducible and are exposed to upstream tag tampering.

**Fix:** pin `GIT_TAG` to full commit SHAs, or use release tarballs with
`URL_HASH SHA256=...`.

### 2. No FetchContent caching — slow, network-exposed CI — *High*
`contrib/CMakeLists.txt:4-26`; no `actions/cache` in either workflow

Every run re-clones fmt + SDL (large) + imgui.

**Fix:** cache `build/_deps` (or set `FETCHCONTENT_BASE_DIR`) keyed on the pinned
tags/SHAs.

### 3. Outdated / unpinned actions — *High*
`.github/workflows/cmake.yml:56` uses `actions/checkout@v3` (emscripten.yml uses
`@v4`); all actions are pinned to floating major tags.

**Fix:** bump to `actions/checkout@v4`; consider SHA-pinning all third-party
actions.

### 4. No `permissions:` block on the build workflow — *Medium*
`.github/workflows/cmake.yml` (whole file)

Runs with the repo/org default `GITHUB_TOKEN` scope instead of least privilege.

**Fix:** add top-level `permissions: contents: read`.

### 5. No concurrency cancellation on the build workflow — *Medium*
`.github/workflows/cmake.yml` has no `concurrency:` block

Rapid pushes run redundant multi-OS matrices to completion.

**Fix:** `concurrency: { group: build-${{ github.ref }}, cancel-in-progress: true }`.

### 6. Fragile Windows configure step — *Medium*
`.github/workflows/cmake.yml:71`

`cmake .. -DCMAKE_BUILD_TYPE=$BUILD_TYPE` runs without `shell: bash`; on Windows
the default shell is PowerShell where `$BUILD_TYPE` isn't the env var, so it
expands empty — and `CMAKE_BUILD_TYPE` is ignored by the MSVC multi-config
generator anyway. It only "works" because the build step passes `--config`.

**Fix:** use `${{ env.BUILD_TYPE }}` consistently, or drop `CMAKE_BUILD_TYPE` on
Windows.

### 7. Misleading `submodules: true` on checkout — *Low*
`.github/workflows/cmake.yml:57-58`; the repo has no `.gitmodules` (uses
FetchContent).

**Fix:** remove `submodules: true`.

### 8. `file(GLOB)` source lists without `CONFIGURE_DEPENDS` — *Low*
`libmdr/include/CMakeLists.txt:3,14`, `libmdr/src/CMakeLists.txt:7-8`,
`tooling/CMakeLists.txt:2`

Newly added files aren't picked up without a manual reconfigure — a known CMake
footgun.

**Fix:** list sources explicitly or add `CONFIGURE_DEPENDS`.

## Acceptance criteria

- [ ] All FetchContent deps and third-party actions are pinned to commit SHAs
      (or hashed tarballs).
- [ ] CI caches `_deps`; cold vs. warm run time difference is visible.
- [ ] Build workflow declares least-privilege `permissions` and cancels
      superseded runs.
- [ ] Windows configure no longer relies on shell-specific env expansion.
</content>
