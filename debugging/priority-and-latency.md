# Priority And Latency

## 1. High-priority work is late
- **Issue:** Deadline or interrupt latency grows under load.
- **Debug:** Measure scheduling/ISR latency, lock hold, priority, CPU affinity, and blocking calls.
- **Cause:** Priority inversion, CPU saturation, lock contention, or a long critical section is delaying work.
- **Fix:** Raise or inherit priority safely, shorten locks, isolate or defer work, and bound blocking.
- **Prevent:** Set worst-case latency budgets and verify with peak load.

## 2. Lower-priority task starves
- **Issue:** Task never reaches or rarely regains execution.
- **Debug:** Record ready state, run time, preemption count, priority, and mutex owner.
- **Cause:** Priority ceiling, non-preemptible work, or starvation-prone scheduling is monopolizing CPU.
- **Fix:** Use preemptible chunks, inheritance, fair scheduling, and bounded service loops.
- **Prevent:** Stress mixed workload and monitor per-task starvation counters.

## 3. Latency varies widely
- **Issue:** Average response is acceptable but tails miss deadlines.
- **Debug:** Histogram latency and correlate with interrupts, cache, I/O, GC/allocator, and thermal throttling.
- **Cause:** Bursty blocking or resource contention dominates tail latency.
- **Fix:** Remove burst sources, preallocate, isolate work, and add back-pressure.
- **Prevent:** Monitor percentile latency and enforce tail-latency tests.

## 4. Priority change has no effect
- **Issue:** Task or IRQ remains slow after assigning priority.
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
