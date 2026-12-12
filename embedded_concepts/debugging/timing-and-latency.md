# Timing And Latency

## 1. One operation misses deadline consistently
- **Issue:** Latency exceeds the required bound in repeated runs.
- **Debug:** Timestamp start/end, scheduler/lock/interrupt/IO state, and CPU load.
- **Cause:** The operation is blocked or serialized by a known resource and not scheduled in time.
- **Fix:** Remove blocking, preallocate, prioritize or isolate work, and enforce bounded queues.
- **Prevent:** Track percentile deadline misses under representative load.

## 2. Latency is intermittent
- **Issue:** Rare long delays exceed otherwise normal timing.
- **Debug:** Capture a rolling histogram and correlate events with interrupts, caches, flash, GC/allocator, or thermal throttling.
- **Cause:** A burst or rare maintenance operation is monopolizing the timing path.
- **Fix:** Throttle or defer bursts, increase cache/headroom, and use preallocation or nonblocking I/O.
- **Prevent:** Run stress and soak tests that exercise rare maintenance paths.

## 3. Clock or elapsed time jumps
- **Issue:** Timeouts or timestamps move backward/forward or vary.
- **Debug:** Compare monotonic and wall clocks, NTP/PTP, sleep/resume, and rollover state.
- **Cause:** Wall-clock adjustment or rollover/wraparound is being used for elapsed intervals.
- **Fix:** Use monotonic elapsed time and explicit 32/64-bit rollover-safe arithmetic.
- **Prevent:** Test clock adjustment, suspend/resume, and rollover behavior.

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
