## 1. Stack content overwrites nearby data
- **Issue:** Crashes, corrupt locals, or return-address faults appear with deep calls or large local buffers.
- **Debug:** Paint the stack with a sentinel, identify the first changed byte, and enable RTOS overflow checks. Capture stacked PC/LR and the fault address; compare worst-depth and shallow runs.
- **Cause:** Task, interrupt, or linker stack allocation is too small, or an out-of-bounds write corrupts a frame.
- **Fix:** Move large buffers to static or pool storage, reduce recursion, and increase the allocation using measured usage and interrupt nesting.
- **Prevent:** Measure peak usage under worst-case nesting and enable stack canaries or overflow detection in test builds.

## 2. A buffer write corrupts an adjacent object
- **Issue:** An unrelated variable changes, and layout-sensitive builds or link maps alter the symptom.
- **Debug:** Watchpoint the corrupted variable, inspect adjacent addresses in the map, and place canaries around the suspected buffer. Stop at the first write.
- **Cause:** An index, copy length, or terminator exceeds the destination and writes into adjacent data or heap metadata.
- **Fix:** Validate lengths before copies and indexed writes, use bounded APIs, and reject truncated or unterminated input.
- **Prevent:** Enable bounds instrumentation and test exact-size, oversized, and unterminated inputs.

## 3. A freed object is read or released twice
- **Issue:** Heap checks fail, or behavior changes with allocation patterns and object lifetime.
- **Debug:** Poison released memory, log allocation/free caller addresses, and use heap guards or host sanitizers. Compare the first invalid access with the final crash.
- **Cause:** A stale pointer, duplicate release, size mismatch, or overflow corrupts allocator metadata or a neighboring block.
- **Fix:** Correct ownership and bounds, centralize allocation/free policy, and invalidate references after release.
- **Prevent:** Prefer static pools for bounded real-time objects and run heap canaries, sanitizers, and lifetime tests where dynamic allocation is required.

## 4. A packed or offset field faults on access
- **Issue:** A HardFault or incorrect value appears only on strict-alignment cores or at odd buffer offsets.
- **Debug:** Inspect the fault status and stacked PC, enable alignment traps in testing, and compare the access with a correctly aligned copy.
- **Cause:** A cast makes a multi-byte access through a pointer that is not suitably aligned for the core.
- **Fix:** Decode wire fields byte-by-byte or copy into an aligned object with `memcpy` before accessing them.
- **Prevent:** Define wire formats explicitly, avoid casts into packed buffers, and test on the strictest supported core.

## 5. Shared data is inconsistent across an interrupt or task boundary
- **Issue:** Related values intermittently disagree when interrupt rate or compiler optimization changes.
- **Debug:** Trace every producer and consumer, inspect generated accesses, and compare native-width reads with a critical-section snapshot. Record ISR/task ownership and ordering.
- **Cause:** A multi-field update is observed partway through, or `volatile` is relied on for atomicity, ordering, or mutual exclusion.
- **Fix:** Use an atomic operation, short critical section, sequence counter, or ISR-safe queue according to the data and execution contexts.
- **Prevent:** Document ownership and synchronization, use race/static analysis, and stress shared structures under worst-case scheduling.

## 6. Code, read-only data, or protected memory changes at runtime
- **Issue:** Instruction/data fetch faults occur or constants become modified values.
- **Debug:** Record fault address/type, PC/LR, memory attributes, protection region, and the write path. Compare the runtime mapping with the linker map.
- **Cause:** A write-through pointer or incorrect protection mapping makes a protected region writable or targets the wrong address.
- **Fix:** Remove the write and align linker and runtime regions with hardware memory attributes; mark code and constants read-only.
- **Prevent:** Enable memory protection in test builds and scan maps for writable executable or read-only sections.

## 7. Globals behave differently after a build or startup change
- **Issue:** Data is wrong after reset or changes when link options, object order, or startup code changes.
- **Debug:** Check map-file ranges for overlap and verify that startup copies `.data` and clears `.bss` at the intended runtime addresses.
- **Cause:** Sections overlap, linker boundaries are wrong, or startup initialization uses incorrect load/runtime symbols.
- **Fix:** Correct section placement and startup copy/zero loops, then verify symbol addresses after reset.
- **Prevent:** Enforce linker-region checks and test symbol ranges, overlap, `.data`, and `.bss` initialization.

## 8. Corruption follows an allocator or pool boundary
- **Issue:** Objects stay valid until a new allocation or pool reset changes nearby data.
- **Debug:** Log allocation size, alignment, lifetime, and pool selection; use canaries across object boundaries and compare pool pressure with the first corruption.
- **Cause:** Pool size, alignment, count, or cleanup lifetime is wrong and overwrites metadata or another object.
- **Fix:** Match allocation/free APIs, align and cap buffers explicitly, and size pools for measured worst-case live objects.
- **Prevent:** Enforce allocator ownership and soak-test every pool with boundary-pattern allocations.

## 9. Stored state is inconsistent after power loss or reset
- **Issue:** Persistent or retained data becomes inconsistent only after abrupt reset or power removal.
- **Debug:** Capture reset reason, write sequence, transaction generation, and checksum at each commit boundary.
- **Cause:** An in-place write or split metadata/data commit is not atomic, or retained RAM is reused without validation.
- **Fix:** Order commits with generation/checksum validation, add rollback where needed, and clear or validate retained state explicitly.
- **Prevent:** Test power loss at every write/commit state and verify sequence/checksum invariants during recovery.

## 10. Corruption appears only with optimization or a different compiler build
- **Issue:** A release build crashes or changes values while a debug build behaves correctly, even though the same inputs are used.
- **Debug:** Capture the first invalid write/read, compare compiler warnings and optimization settings, inspect aliasing/alignment assumptions, and use sanitizers or a reduced reproducer on a host build where possible.
- **Cause:** Undefined behavior such as an out-of-bounds access, invalid pointer lifetime, strict-aliasing violation, or uninitialized read is exposed by different code generation or timing.
- **Fix:** Correct the invalid operation rather than relying on debug layout, add explicit bounds and ownership rules, and use well-defined copies/conversions for shared or packed data.
- **Prevent:** Treat optimization-level changes as a test dimension, keep warnings and undefined-behavior checks enabled, and run representative release builds under stress.
