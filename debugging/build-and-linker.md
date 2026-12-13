# Build And Linker Failures

## 1. Linker reports undefined or duplicate symbols
- **Issue:** Linking stops because a referenced function or variable has no definition, or multiple object files provide conflicting definitions.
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

## 8. Firmware links but fails because object files use incompatible ABIs
- **Issue:** Calls return corrupted arguments, structures differ across modules, or failures appear after changing one library or toolchain component.
- **Debug:** Compare compiler version, target ABI, structure packing, calling convention, floating-point mode, and generated headers for each linked object.
- **Cause:** Objects or libraries were built with incompatible ABI or configuration flags even though their symbols resolve successfully.
- **Fix:** Rebuild all components with one pinned target configuration and make ABI-affecting options part of the build dependency key.
- **Prevent:** Record toolchain/ABI metadata in artifacts and reject mixed object provenance during linking.

## 9. Initialized globals contain zero or garbage on target
- **Issue:** Global variables have unexpected startup values despite correct source initializers.
- **Debug:** Inspect `.data` load/runtime addresses, `.bss` bounds, startup copy/zero loops, and bootloader-provided memory state in the map and debugger.
- **Cause:** Startup code uses incorrect linker symbols, skips a memory bank, or clears a region that contains retained/no-init data.
- **Fix:** Match startup initialization to linker section symbols and explicitly separate initialized, zeroed, and retained regions.
- **Prevent:** Add a startup test for representative `.data`, `.bss`, and retained variables in every boot mode and memory configuration.

## 10. Incremental build succeeds with stale generated or object files
- **Issue:** A clean build differs from a local incremental build, or changing a header/configuration has no effect on the executable.
- **Debug:** Compare dependency files, generated inputs, timestamps, build commands, and artifact hashes after clean and incremental builds.
- **Cause:** Build dependencies omit a header, generated file, linker script, or configuration input, so affected objects are not rebuilt.
- **Fix:** Add complete dependency tracking and regenerate derived inputs when their source or configuration changes.
- **Prevent:** Compare clean and incremental build hashes in CI and fail when declared build inputs do not explain artifact differences.
