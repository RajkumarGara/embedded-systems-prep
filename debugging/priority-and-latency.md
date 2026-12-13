# Priority And Latency

## 1. High-priority work is late
- **Issue:** A task or interrupt that meets its deadline at idle responds late once CPU, I/O, or competing interrupt load increases.
- **Debug:** Measure scheduling/ISR latency, lock hold, priority, CPU affinity, and blocking calls.
- **Cause:** Priority inversion, CPU saturation, lock contention, or a long critical section is delaying work.
- **Fix:** Raise or inherit priority safely, shorten locks, isolate or defer work, and bound blocking.
- **Prevent:** Set worst-case latency budgets and verify with peak load.

## 2. Lower-priority task starves
- **Issue:** A ready lower-priority task runs rarely or not at all while higher-priority work remains continuously runnable.
- **Debug:** Record ready state, run time, preemption count, priority, and mutex owner.
- **Cause:** Priority ceiling, non-preemptible work, or starvation-prone scheduling is monopolizing CPU.
- **Fix:** Use preemptible chunks, inheritance, fair scheduling, and bounded service loops.
- **Prevent:** Stress mixed-priority workloads and monitor each task's ready time, CPU share, and longest wait.

## 3. Latency varies widely
- **Issue:** Typical response time is within budget, but occasional long-tail delays exceed the deadline and disrupt dependent work.
- **Debug:** Histogram latency and correlate with interrupts, cache, I/O, GC/allocator, and thermal throttling.
- **Cause:** Rare blocking calls or bursts of shared-resource contention create long delays hidden by the average response time.
- **Fix:** Remove burst sources, preallocate, isolate work, and add back-pressure.
- **Prevent:** Track high-percentile latency under peak load and fail tests when the required tail bound is exceeded.

## 4. Priority change has no effect
- **Issue:** Raising a task or interrupt's configured priority does not improve its measured dispatch or completion latency.
- **Debug:** Inspect effective RTOS/IRQ/thread priority and affinity plus inherited locks.
- **Cause:** Actual priority is clamped, inherited, or migration/affinity is moving work away from the expected core.
- **Fix:** Set effective priority and affinity explicitly and remove conflicting policy.
- **Prevent:** Expose effective priority and schedule policy in runtime diagnostics.

## 5. ISR or task work is blocked behind an inherited lock
- **Issue:** A high-priority path waits on a lower-priority task or ISR after an unrelated operation.
- **Debug:** Trace lock owner, wait time, priority inheritance, and critical-section entry/exit for the first missed deadline.
- **Cause:** Priority inversion or a lock scope spanning I/O/API work holds the shared resource too long.
- **Fix:** Copy/share immutable state instead, shorten and isolate locks, use priority inheritance if supported, and defer blocking work out of high-priority context.
- **Prevent:** Run lock-contention and priority-inversion stress tests and alert on inherited/held lock duration.

## 6. CPU migration or affinity changes the latency bound
- **Issue:** A deadline passes only on one core or after a scheduler changes affinity.
- **Debug:** Log core, migration, cache misses, interrupt affinity, CPU quota, and latency samples by core.
- **Cause:** Work crosses cache/NUMA/domain boundaries or shares a core with contention; affinity settings may be silently overridden.
- **Fix:** Pin latency-critical work and its IRQ/I/O dependencies to a validated core, or distribute with explicit partition budgets.
- **Prevent:** Benchmark all allowed affinity and core-fallback states at peak load.

## 7. Deadline recovery makes the tail worse
- **Issue:** Dropping/retrying missed work creates bursts that eventually miss every deadline.
- **Debug:** Measure request age, queue depth, retry count, drop count, and CPU/load after one missed deadline.
- **Cause:** Retry/backlog policy creates positive feedback instead of shedding or coalescing work safely.
- **Fix:** Bound queues, discard stale work, coalesce permitted updates, and apply explicit back-pressure to producers.
- **Prevent:** Soak-test overload and recovery and verify that age and queue depth stay bounded.

## 8. Interrupt latency increases after enabling another interrupt source
- **Issue:** A critical ISR was consistently prompt, but its response time grows after a timer, DMA, or communication interrupt is enabled.
- **Debug:** Measure interrupt arrival and handler entry with a hardware pin; inspect priority grouping, masking duration, nesting, and the execution time of higher-priority handlers.
- **Cause:** A higher-priority ISR or long critical section masks the critical event, or the priority encoding differs from the assumed RTOS/NVIC convention.
- **Fix:** Reduce high-priority ISR work, correct priority grouping and masks, and defer noncritical processing to tasks without violating the required ordering.
- **Prevent:** Measure worst-case interrupt response with all production interrupt sources active and assert a maximum masking interval.

## 9. Priority inheritance fails to prevent inversion
- **Issue:** A high-priority task still misses deadlines while waiting for a mutex held by low-priority work, despite inheritance being enabled.
- **Debug:** Trace mutex owner and effective priority through nested locks; verify the exact mutex implementation and whether inheritance is supported for that object.
- **Cause:** A semaphore or nested lock does not propagate inheritance, the owner blocks on another resource, or the lock is held across slow I/O.
- **Fix:** Use an inheritance-capable mutex, avoid nested lock chains where possible, and move blocking I/O outside the protected section.
- **Prevent:** Add a three-task inversion test with nested resource contention and verify the owner is boosted until the critical lock is released.

## 10. Scheduler tick or timer interrupt consumes too much CPU
- **Issue:** System utilization rises sharply with task count or tick rate, and useful low-priority work falls behind.
- **Debug:** Measure tick-handler duration and frequency, context-switch rate, and time spent in timer callbacks during representative load.
- **Cause:** A high-frequency tick, excessive periodic wakeups, or heavy callbacks in timer context are creating avoidable scheduling overhead.
- **Fix:** Lower the tick frequency when deadlines permit, use tickless or event-driven waits where supported, and defer timer callbacks to bounded task context.
- **Prevent:** Track scheduler overhead as the number of tasks and timers grows, and verify deadline behavior at the supported maximum configuration.
