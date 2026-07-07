# CI quality gates: codegen-drift check, tests, lint, sanitizers

**Labels:** `devops`, `ci`, `priority: high`

## Summary

CI currently only compiles the client on each platform. There is no test job, no
lint enforcement (despite `.clang-format`/`.clang-tidy` existing), no sanitizer
run (despite an `MDR_BUILD_WITH_ASAN` option existing), and — most importantly —
the committed generated code is never regenerated in CI, so it can silently
drift from the protocol headers. These gaps mean protocol/memory-safety
regressions (see issues 01–08) ship undetected.

## Findings

### 1. Codegen disabled in CI → committed generated files can drift — *Critical*
`.github/workflows/cmake.yml:71, 79, 84` (`-DMDR_ENABLE_CODEGEN=OFF`) with
committed outputs `libmdr/src/Generated/*.cpp`, `libmdr/include/mdr/Generated/*.hpp`

The LLVM/libTooling generators never run in CI. If someone edits
`ProtocolV2T*.hpp` without running codegen locally, stale `Generated/` files
compile and ship with no drift detection.

**Fix:** add a Linux job that installs LLVM, configures with
`-DMDR_ENABLE_CODEGEN=ON`, builds the `codegen` target, then
`git diff --exit-code libmdr/**/Generated` to fail on drift.

### 2. No test job at all — *High*
Whole repo; `cmake.yml` has only a `build` job. Nothing verifies protocol
serialization/validation correctness.

**Fix:** wire a unit-test framework (Catch2 or GoogleTest via FetchContent),
`enable_testing()`, and a `ctest` CI step. Seed it with tests for
`MDRPackCommand`/`MDRUnpackCommand` round-trips and the malformed-packet corpus
from issues 01–02.

### 3. `clang-format` / `clang-tidy` defined but never enforced — *High*
`.clang-format`, `.clang-tidy` exist; no CI reference.

**Fix:** add a `lint` job running `clang-format --dry-run --Werror` and
`clang-tidy` (with `-DCMAKE_EXPORT_COMPILE_COMMANDS=ON`).

### 4. No ASan/UBSan job despite the existing option — *Medium*
`CMakeLists.txt:6-14` defines `MDR_BUILD_WITH_ASAN` but CI never uses it; no
UBSan wiring at all.

**Fix:** add a debug Linux job with `-DMDR_BUILD_WITH_ASAN=ON` plus
`-fsanitize=undefined`, running the new test suite. This directly guards the
memory-safety fixes in issues 01–06.

## Acceptance criteria

- [ ] A CI job fails if committed `Generated/` output differs from a fresh
      codegen run.
- [ ] `ctest` runs a unit-test suite in CI, including protocol round-trip and
      malformed-input tests.
- [ ] A lint job enforces `clang-format` and runs `clang-tidy`.
- [ ] An ASan+UBSan job runs the tests and is green (after issues 01–06).
</content>
