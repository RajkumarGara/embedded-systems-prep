# Build And Linker Failures

## 1. Linker reports undefined or duplicate symbols
- **Issue:** Build fails with unresolved or multiply-defined symbol names.
- **Debug:** Trace the symbol to object files and use link map/symbol output to find the owner.
- **Cause:** Missing source/ library, stale object, preprocessor branch, or multiple definitions are inconsistent.
- **Fix:** Remove duplicate definitions, link required objects/libraries, and correct conditionally compiled symbols.
- **Prevent:** Make builds reproducible and fail on accidental duplicate definitions or missing dependencies.

## 2. Code size or RAM use exceeds the target
- **Issue:** Linker reports section overflow or binary/RAM is unexpectedly large.
- **Debug:** Inspect map file sections, symbols, dead code, and configuration-dependent features.
- **Cause:** Unexpected data, debug artifacts, fragmentation, or uncollected dead code is consuming memory.
- **Fix:** Remove unused sections, reduce feature footprint, place constants in flash, and tune buffers.
- **Prevent:** Track flash/RAM budgets per build and add linker limit checks to CI.

## 3. Correct source builds but wrong binary runs
- **Issue:** Artifact behavior or version does not match the intended source/revision.
- **Debug:** Compare build ID, source revision, timestamps, and map file against generated artifacts.
- **Cause:** Stale cache, wrong toolchain, mixed worktrees, or non-reproducible build inputs are involved.
- **Fix:** Clean and rebuild in an isolated environment with pinned toolchain and generated inputs.
- **Prevent:** Pin dependencies and toolchains; include revision/build metadata in every artifact.

## 4. Binary data overlaps or is placed at runtime addresses incorrectly
- **Issue:** Startup, boot, or flash update fails due to section placement.
- **Debug:** Check linker script symbols, memory regions, load address, runtime address, and boot headers.
- **Cause:** Region length, alignment, or image-address assumptions do not match hardware or bootloader contracts.
- **Fix:** Correct region boundaries and alignments; verify map and boot metadata agree.
- **Prevent:** Test signed or packaged binaries with the bootloader and record placement in CI artifacts.

## 5. A successful link produces nondeterministic output
- **Issue:** Two clean builds of the same source differ or attribution/debug data points to another build.
- **Debug:** Compare checksums, build timestamps, tool versions, environment, and map files from isolated builds.
- **Cause:** Uncontrolled environment/tool inputs or nondeterministic generated objects change binary layout, not a source-code logic branch.
- **Fix:** Pin toolchain and dependencies, strip nondeterministic metadata where reproducibility is required, and rebuild from a generated manifest.
- **Prevent:** Add reproducible-build checksums and a source/tool manifest to every release artifact.

## 6. Packaging strips or relocates required sections
- **Issue:** Link succeeds, but the signed/packaged image omits data or executes the wrong region.
- **Debug:** Compare linker map, ELF/HEX/BIN parser output, image manifest, and final on-device readback.
- **Cause:** Region trimming or address translation differs between build, packager, programmer, and runtime boot contracts.
- **Fix:** Use one canonical image-conversion manifest and verify final hash, size, load address, and required sections after packaging.
- **Prevent:** Test the exact packaged artifact in CI and in the bootloader, not only the ELF or raw image.

## 7. Link succeeds but startup behavior differs after optimization or LTO
- **Issue:** Debug or low-optimization builds work while release/LTO builds fault, reorder code, or miss an initialization routine.
- **Debug:** Compare map files, function sections, startup traces, compiler diagnostics, and symbol addresses between working and failing optimization levels.
- **Cause:** Section GC, function multi-versioning, startup dependency assumptions, or link-time optimization changed reachability or ordering.
- **Fix:** Mark required entry sections and startup dependencies explicitly and test the exact optimized link topology rather than source-only assumptions.
- **Prevent:** CI should link and boot every optimization/profile variant and reject unexpected section or symbol reachability changes.
