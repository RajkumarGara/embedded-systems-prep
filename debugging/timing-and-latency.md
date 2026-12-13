# Timing And Latency

## 1. One operation misses deadline consistently
- **Issue:** The same operation repeatedly completes after its specified deadline, even when the triggering conditions are controlled.
- **Debug:** Timestamp start/end, scheduler/lock/interrupt/IO state, and CPU load.
- **Cause:** The operation is blocked or serialized by a known resource and not scheduled in time.
- **Fix:** Remove blocking, preallocate, prioritize or isolate work, and enforce bounded queues.
- **Prevent:** Measure deadline misses and high-percentile completion time under the maximum supported workload.

## 2. Latency is intermittent
- **Issue:** Most operations meet the timing target, but occasional long pauses cause missed deadlines or delayed responses.
- **Debug:** Capture a rolling histogram and correlate events with interrupts, caches, flash, GC/allocator, or thermal throttling.
- **Cause:** A burst or rare maintenance operation is monopolizing the timing path.
- **Fix:** Throttle or defer bursts, increase cache/headroom, and use preallocation or nonblocking I/O.
- **Prevent:** Run stress and soak tests that exercise rare maintenance paths.

## 3. Clock or elapsed time jumps
- **Issue:** Elapsed-time calculations or timeouts jump, move backward, or change unexpectedly across clock adjustment, rollover, or sleep.
- **Debug:** Compare monotonic and wall clocks, NTP/PTP, sleep/resume, and rollover state.
- **Cause:** Wall-clock adjustment or rollover/wraparound is being used for elapsed intervals.
- **Fix:** Use monotonic elapsed time and explicit 32/64-bit rollover-safe arithmetic.
- **Prevent:** Exercise clock changes, suspend/resume, and counter rollover while checking elapsed-time and timeout calculations.

## 4. Timestamp stream is misleading
- **Issue:** Events appear out of order or two cores disagree.
- **Debug:** Check clock source, sync/barrier, ordering, core affinity, and capture transport.
- **Cause:** Independent clocks or asynchronous logger transport lacks a common ordering/sync protocol.
- **Fix:** Define a trace clock and sequence numbers; serialize captures or apply a synchronization correction.
- **Prevent:** Validate timestamp ordering in the test harness and production telemetry.

## 5. Timeout differs across CPU or low-power state
- **Issue:** The same delay expires early/late after clock or mode changes.
- **Debug:** Log timer source, tick, RTC/monotonic source, suspend elapsed time, and timeout deadline across transitions.
- **Cause:** Tick or wall clock is stopped/adjusted or timeout arithmetic is not rollover-safe; CPU scheduling delay is a separate runtime branch.
- **Fix:** Use a monotonic/low-power elapsed source with compensation and explicit rollover, and separate scheduling delay from hardware timeout.
- **Prevent:** Test timeout in normal, idle, suspended, clock-switched, and rollover states.

## 6. Latency bounds pass once but fail after reset, update, or configuration change
- **Issue:** A previously qualified operation becomes slower after restart or feature/configuration update even though steady-state code is unchanged.
- **Debug:** Record startup/calibration work, queue depth, cache state, firmware/config identity, and operation start/end across repeated lifecycle cycles.
- **Cause:** Cold-cache initialization, migration, logging, or a new feature runs synchronously in the measured path without an accounting budget.
- **Fix:** Move optional work out of the deadline path or explicitly include startup/migration phases in the state transition and latency budget.
- **Prevent:** Test latency from cold/warm reset and after update/config changes, not only in a long-running steady state.

## 7. Cross-core or bus load makes shared latency non-isolated
- **Issue:** One core or peripheral passes local deadlines while a competing core/bus/interrupt stream causes shared queue or memory latency spikes.
- **Debug:** Synchronize timestamps and trace CPU, bus, cache, lock, transfer-engine, and queue occupancy across cores and peripherals.
- **Cause:** Shared memory, cache, bus arbitration, lock contention, or priority inversion is missing from the single-core timing model.
- **Fix:** Partition traffic, use bounded queues/locking, raise the required priority only when justified, or isolate the critical data path.
- **Prevent:** Add worst-contention tests and report latency under each subsystem's maximum sustained and burst load.

## 8. Periodic task slowly drifts away from its intended schedule
- **Issue:** A periodic sensor, control, or communication task starts on time but gradually runs later after many cycles.
- **Debug:** Record scheduled deadline and actual start time for each cycle; compare relative-delay scheduling with an absolute monotonic deadline and check for missed-tick accumulation.
- **Cause:** The task sleeps for a full period after completing work, so execution time is added to every interval, or timer conversion introduces rounding error.
- **Fix:** Schedule against absolute deadlines, account for missed periods explicitly, and use a timer source with sufficient resolution for the required cadence.
- **Prevent:** Run long-duration drift tests under variable workload and verify both short-term jitter and accumulated phase error.

## 9. Timeout fires even though the operation eventually completes
- **Issue:** A transaction reports timeout near its expected limit, but the device or peripheral later completes successfully.
- **Debug:** Timestamp request submission, hardware completion, interrupt delivery, and timeout handling on the same monotonic clock; inspect race ordering at the deadline.
- **Cause:** Timeout units or clock source are wrong, scheduling delays postpone completion handling, or completion and timeout paths race without a single terminal state.
- **Fix:** Use one monotonic deadline, make completion/timeout transitions atomic, and distinguish a late interrupt from a truly incomplete hardware operation.
- **Prevent:** Test completion just before, at, and just after the timeout boundary with injected scheduler and interrupt delays.

## 10. Timing measurements change when debug logging is enabled
- **Issue:** A deadline miss appears only with tracing enabled, or disappears when diagnostic output is removed.
- **Debug:** Compare GPIO or hardware-timer measurements with instrumented and uninstrumented builds; record log volume, lock waits, and transport blocking on the measured path.
- **Cause:** Logging adds synchronous I/O, formatting, locks, or interrupts that materially change execution time and scheduling.
- **Fix:** Use low-overhead timestamps or buffered tracing, move formatting and transport outside the critical path, and retain measurements that expose instrumentation overhead.
- **Prevent:** Establish measurement overhead for each debug mode and repeat deadline qualification with production-equivalent instrumentation settings.
