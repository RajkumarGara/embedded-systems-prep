# Memory Corruption

## 1. Stack content overwrites nearby data
- **Issue:** Variables or return addresses change without a code path writing them.
- **Debug:** Use canary, MPU/MMU, stack painting, map, and disassembly; capture PC/LR and fault address.
- **Cause:** Stack overflow, invalid pointer, or out-of-bounds write is corrupting adjacent memory.
- **Fix:** Reduce stack use or increase stack, fix the write, and add guards/checking around the owner region.
- **Prevent:** Measure peak stack and add hardware or runtime overflow protection in test builds.

## 2. Heap object is corrupted or freed twice
- **Issue:** Alloc/free, realloc, or heap walk fails with inconsistent metadata.
- **Debug:** Enable heap checking/instrumentation and capture allocation/free call and fault context.
- **Cause:** Use-after-free, double-free, buffer overflow, or incompatible allocator use is corrupting heap metadata.
- **Fix:** Fix object lifetime and bounds, and centralize alloc/free implementation for all components.
- **Prevent:** Run heap canaries, sanitizers, and leak/lifetime tests in CI or nightly builds.

## 3. Code or read-only data changes at runtime
- **Issue:** Instruction/data fetch faults or constants become modified values.
- **Debug:** Read memory attributes and protection events; compare flash/RAM sections and write code path.
- **Cause:** Write-through pointer, executable region mapped writable, or vector/table placement is invalid.
- **Fix:** Remove the write, mark flash/code read-only, and correct section and MPU/MMU mappings.
- **Prevent:** Enable memory protection and reject runtime writes to protected regions.

## 4. Corruption appears only at a concurrency boundary
- **Issue:** Data is corrupt after interrupt or task/API interleaving.
- **Debug:** Capture lock ordering, atomicity, shared variables, ISR access, and memory barriers.
- **Cause:** Race, missing lock/barrier, or ISR/task lifetime mismatch is updating shared state unsafely.
- **Fix:** Protect shared state with the correct primitive, atomics, or ISR-safe copy/queue.
- **Prevent:** Use race/static analysis and stress test shared structures with worst-case scheduling.

## 5. Corruption follows allocator or pool boundary only
- **Issue:** Objects stay valid until a new allocation or pool reset changes nearby data.
- **Debug:** Log allocation size/alignment/lifetime and run canary/redzone patterns across object boundaries and pool selection.
- **Cause:** Wrong pool size, alignment, count, or cleanup lifetime overwrites metadata or an unrelated object.
- **Fix:** Use matching alloc/free APIs, align/cap buffers explicitly, and set pool size/count for measured worst-case live objects.
- **Prevent:** Enforce allocator ownership and soak-test all pool types with boundary-pattern allocation.

## 6. A read-only or execute region is modified
- **Issue:** Flash/code or protected RAM silently changes or raises a memory fault.
- **Debug:** Record fault address/type, PC/LR, memory attributes, MPU/MMU/MPU region, and the write instruction/call path.
- **Cause:** Pointer arithmetic or a linker/relocation mapping makes the target writable; wrong section placement is a separate build branch.
- **Fix:** Stop the write at the owner call, mark flash/code read-only, and align linker/runtime regions with hardware memory attributes.
- **Prevent:** Enable memory protection in test builds and scan link maps for writable execute/code conflicts.

## 7. Corruption appears after power-loss or reset replay
- **Issue:** Valid memory becomes inconsistent only after abrupt reset or power removal.
- **Debug:** Capture retained data, reset reason, write sequence, transaction generation, and checksum at every power-loss boundary.
- **Cause:** An in-place write or split metadata/data commit is not atomic; RAM state may also be reused without invalidation.
- **Fix:** Commit data and metadata with generation/checksum ordering, add backup/rollback, and clear or validate retained state explicitly.
- **Prevent:** Test power-loss in every write/commit state and track sequence/checksum invariants in recovery.
