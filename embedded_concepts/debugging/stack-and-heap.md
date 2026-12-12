# Stack And Heap Faults

## 1. Stack overflow corrupts execution
- **Issue:** Canary fault, reset, or nearby variable corruption appears.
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
- **Prevent:** Define allocator API context and audit allocation calls.

## 4. Memory is valid until lifetime boundary
- **Issue:** Object becomes stale or invalid after owner/scope change.
- **Debug:** Trace allocation, ownership, free, and all references with lifetime instrumentation.
- **Cause:** Use-after-free or ownership rule is violated by one component.
- **Fix:** Fix ownership or reference lifecycle and free only after all users complete.
- **Prevent:** Use ownership documentation and lifetime/sanitizer tests.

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
