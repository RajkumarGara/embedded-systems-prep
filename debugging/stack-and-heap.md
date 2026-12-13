# Stack And Heap Faults

## 1. Stack overflow corrupts execution
- **Issue:** A stack canary trips, the task resets, or nearby state is corrupted after a deep call chain, large local buffer, or interrupt nesting.
- **Debug:** Check peak stack/canary, call graph, interrupt nesting, and map; force worst-case branches.
- **Cause:** Stack budget is too low for call depth/local/interrupt use or recursion grew unexpectedly.
- **Fix:** Increase stack or reduce nested/local use and fix recursion; reserve and verify interrupt stacks.
- **Prevent:** Measure stack high-water and enforce budgets in every build/test.

## 2. Heap allocation fails intermittently
- **Issue:** malloc/new or pool allocation returns null after runtime.
- **Debug:** Log alloc/free size/live bytes and fragmentation, then repeat the workload.
- **Cause:** Leak, fragmentation, or peak allocation exceeds pool/heap size.
- **Fix:** Fix lifetime/leak, coalesce, tune pools, and add bounded allocation policy.
- **Prevent:** Run soak tests and track heap/fragmentation by partition.

## 3. Allocator call faults or hangs
- **Issue:** System stalls or faults in alloc/free from an ISR/task.
- **Debug:** Check context, lock, interrupt masking, and allocator implementation/configuration.
- **Cause:** Non-thread-safe/non-ISR-safe or blocking allocator use is occurring in an unsafe context.
- **Fix:** Use preallocated/ISR-safe objects or defer allocation to a task.
- **Prevent:** Document task/ISR allocator constraints and audit call sites for blocking or unsafe contexts.

## 4. Memory is valid until lifetime boundary
- **Issue:** Object becomes stale or invalid after owner/scope change.
- **Debug:** Trace allocation, ownership, free, and all references with lifetime instrumentation.
- **Cause:** Use-after-free or ownership rule is violated by one component.
- **Fix:** Fix ownership or reference lifecycle and free only after all users complete.
- **Prevent:** Document object ownership and test release boundaries with lifetime instrumentation or sanitizers.

## 5. Heap metadata corruption returns an allocator fault under load
- **Issue:** Alloc/free faults move to different call sites or look like double-free/use-after-free.
- **Debug:** Enable allocator canaries/debug hooks and trace exact allocation/free call, buffer end, size/alignment, and pool.
- **Cause:** User writes beyond/under an allocation or another component frees with the wrong API/pool; fragmentation is a separate capacity branch.
- **Fix:** Add redzones/bounds checks, centralize matching allocation APIs, and correct the first invalid write/free call path.
- **Prevent:** Run allocator sanitizer/checker and boundary-pattern tests in soak builds.

## 6. Interrupt stack use depends on nesting or critical section
- **Issue:** Overflow/reset appears only during nested interrupts or an unusually deep handler.
- **Debug:** Measure interrupt stack high-water and handler call graph under nested/peak interrupt load; compare separate interrupt stack configuration.
- **Cause:** Shared/ISR stack budget is too low or handler work/nesting is heavier than startup; task stack is a separate branch.
- **Fix:** Reserve and isolate interrupt stack, move handler work to tasks/queues, and bound nested-handler call depth.
- **Prevent:** Inject nested maximum-priority interrupts and enforce interrupt stack budgets in builds.

## 7. Heap fragmentation passes unit tests but fails after a long soak or lifecycle loop
- **Issue:** Allocation succeeds initially and under short tests, but later returns null or stalls after repeated create/delete/reconnect cycles.
- **Debug:** Track allocation age/size, free blocks, largest block, peak use, owner lifetime, and allocation-site trends over the full lifecycle.
- **Cause:** Variable-size allocations leave unusable fragments or a long-lived leak owner grows across suspend/resume/reconnect cycles.
- **Fix:** Pool repeated object sizes, return objects to owners on teardown, compact only where supported, and bound the heap by subsystem lifecycle.
- **Prevent:** Run soak and lifecycle stress tests with fragmentation/leak limits and allocation trace checks in CI qualification.

## 8. Stack overflow occurs only in a rarely used error path
- **Issue:** Normal operation passes, but a fault handler or nested recovery path resets the device or corrupts state when several error conditions coincide.
- **Debug:** Measure stack high-water under nested error handling and capture call depth, local buffers, formatting/logging routines, and interrupt nesting at the point of failure.
- **Cause:** Error paths add deep calls or large temporary buffers that were not included in the normal-path stack budget.
- **Fix:** Bound error-path work, move large buffers to reserved storage, and size task and interrupt stacks from measured worst-case call chains.
- **Prevent:** Fault-inject combinations of errors and assert a minimum stack reserve in stress and release-like builds.

## 9. Heap corruption is detected long after the invalid write
- **Issue:** An allocator check fails during an unrelated allocation, making the reported call site look innocent.
- **Debug:** Enable redzones/poisoning, reduce the reproduction interval, and place watchpoints on the first damaged metadata or guard byte rather than the later allocator failure.
- **Cause:** A buffer overrun, use-after-free, or wrong-size copy corrupts heap metadata earlier than the allocator detects it.
- **Fix:** Repair the earliest invalid access and validate ownership and bounds; avoid treating allocator resets or heap enlargement as a root-cause fix.
- **Prevent:** Keep heap guards in test builds and run boundary-pattern tests around all variable-length buffers.

## 10. Heap and stack overlap or use the wrong memory region
- **Issue:** Allocation fails at startup or task creation overwrites globals only after changing linker or memory settings.
- **Debug:** Inspect linker map boundaries, startup stack pointer, heap start/end symbols, MPU regions, and actual allocation range at runtime.
- **Cause:** Heap/stack reservations overlap, memory regions have incompatible attributes, or linker symbols do not match startup allocation code.
- **Fix:** Correct linker and runtime boundaries, reserve explicit non-overlapping regions, and enforce alignment and MPU permissions for each pool.
- **Prevent:** Add build-time map checks and startup assertions for stack, heap, and region boundaries on every supported memory layout.
