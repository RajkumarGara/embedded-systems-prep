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
- **Prevent:** Define startup dependencies and test unordered boot timing.

## 3. Callback runs after object is removed
- **Issue:** Use-after-free or stale behavior occurs during teardown/hot-unplug.
- **Debug:** Log object lifetime, callback registration/unregistration, IRQ state, and lock path.
- **Cause:** Cancellation and teardown do not synchronize callback ownership.
- **Fix:** Unregister first, synchronize callbacks, then free; use reference lifetime or deferral.
- **Prevent:** Review every registration/lifetime pair and stress teardown.

## 4. Two operations are serialized in the wrong order
- **Issue:** Data or hardware state differs depending on scheduling.
- **Debug:** Log operation sequence and hardware/queue state at both producer and consumer.
- **Cause:** Missing ordering barrier or an assumption of FIFO/completion timing is invalid.
- **Fix:** Define a version/generation or completion order and enforce it explicitly.
- **Prevent:** Specify ordering contracts and test out-of-order completion.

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
