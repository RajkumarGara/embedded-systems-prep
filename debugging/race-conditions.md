# Race Conditions

## 1. Shared state has intermittent incorrect values
- **Issue:** Read/modify/write sequence or flag produces impossible state.
- **Debug:** Capture task/ISR interleavings, lock ownership, shared variables, and stress events.
- **Cause:** A read-modify-write or lifecycle is missing atomicity or synchronization.
- **Fix:** Use atomic operations or locks/queues and minimize shared mutable state.
- **Prevent:** Add concurrency stress tests and targeted static/race analysis.

## 2. Initialization and use overlap
- **Issue:** A worker starts before configuration or hardware is ready.
- **Debug:** Trace startup order and readiness flags across threads/tasks/ISRs.
- **Cause:** Asynchronous initialization or an optional dependency lacks a completion barrier.
- **Fix:** Publish initialized state only after setup and gate dependent work on readiness.
- **Prevent:** Document initialization dependencies and test delayed, reordered, and repeated startup events.

## 3. Callback runs after object is removed
- **Issue:** A callback accesses an object after teardown or hot-unplug has freed it, causing stale actions, corruption, or a crash.
- **Debug:** Log object lifetime, callback registration/unregistration, IRQ state, and lock path.
- **Cause:** Teardown returns before pending callbacks are canceled or synchronized, leaving them with a stale object reference.
- **Fix:** Unregister first, synchronize callbacks, then free; use reference lifetime or deferral.
- **Prevent:** Pair every callback registration with a synchronized unregister and stress removal during active events.

## 4. Two operations are serialized in the wrong order
- **Issue:** The same operations produce different final data or hardware state when task scheduling or callback completion order changes.
- **Debug:** Log operation sequence and hardware/queue state at both producer and consumer.
- **Cause:** Missing ordering barrier or an assumption of FIFO/completion timing is invalid.
- **Fix:** Define a version/generation or completion order and enforce it explicitly.
- **Prevent:** Specify the required event order and test delayed, duplicated, and out-of-order completions.

## 5. Check-then-act uses stale state
- **Issue:** Two tasks validate a condition, then both perform an operation that should be exclusive.
- **Debug:** Trace condition read, resource state, lock owner, and state change for the conflicting operations.
- **Cause:** Validation and mutation are separate unlocked operations or a resource flag is published before completion.
- **Fix:** Move check and mutation inside the same lock/atomic/claim protocol and mark ownership with a monotonic generation or ticket.
- **Prevent:** Stress check-act pairs and assert one owner/claim invariant in unit and system tests.

## 6. Callback order changes an operation's result
- **Issue:** Same events produce different state depending on callback or interrupt order.
- **Debug:** Timestamp event production, callback entry/completion, queue order, and shared-state generation.
- **Cause:** Event handlers assume FIFO/completion order or mutate state with no generation/order rule.
- **Fix:** Use sequence numbers, generation checks, or a serialized state-machine event queue and reject stale or duplicate events.
- **Prevent:** Inject callbacks/out-of-order completions and retain event ordering logs in stress tests.

## 7. Partial teardown leaves a live resource
- **Issue:** A subsystem appears removed but receives a later callback or stale operation.
- **Debug:** Trace registration, reference count, cancel, callback pending, and object lifetime across teardown.
- **Cause:** Teardown unregisters only one owner or returns before callbacks/work complete.
- **Fix:** Quiesce producers/interrupts, cancel and drain work, synchronize callbacks, then clear references and free in one owner lifecycle.
- **Prevent:** Add lifecycle stress, leak/reference counters, and teardown under active I/O.

## 8. A lock-free flag changes back but the update is still lost
- **Issue:** A producer and consumer both act on a state that appears free, or one update disappears under rapid reuse of the same slot.
- **Debug:** Trace the full state transition and generation value rather than the flag alone; reproduce with forced preemption between load, compare, and update.
- **Cause:** An ABA-style reuse makes a compare-and-swap succeed on a value that changed away and back, or a flag is updated without coupling it to the associated data generation.
- **Fix:** Pair state with a version or use a lock/queue whose ownership semantics fit the data; do not rely on a boolean as a complete lifecycle marker.
- **Prevent:** Stress rapid acquire/release and slot reuse with sequence assertions and race instrumentation.

## 9. A multi-field structure is observed half updated
- **Issue:** Consumers see a new status with old data, or fields from two different sensor/control updates appear together.
- **Debug:** Add one generation counter around publication and log producer and consumer snapshots; force task switches during each field update.
- **Cause:** Individual fields are written separately without an atomic snapshot or synchronization boundary.
- **Fix:** Publish a complete copy under a short lock, use a sequence-lock pattern with retry, or pass immutable messages through a queue.
- **Prevent:** Assert that every consumed structure has matching generation values and stress readers during maximum-rate updates.

## 10. Race occurs only on a multicore or weakly ordered processor
- **Issue:** Code is stable on one core or in simulation but shows stale values or impossible ordering on target hardware.
- **Debug:** Trace ownership, cache-line sharing, atomic widths, and memory barriers; compare with a single-core run without changing the synchronization logic.
- **Cause:** The implementation assumes coherent caches or strong memory ordering that the target architecture does not provide.
- **Fix:** Use the platform's atomics and barriers, establish cache coherence for shared memory, and avoid sharing mutable data without a defined protocol.
- **Prevent:** Run multicore stress tests with race detection where available and review shared memory against the target's memory model.
