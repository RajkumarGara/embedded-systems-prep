# Interrupt Failures

## 1. Interrupt never fires
- **Issue:** Expected handler counter or event remains unchanged.
- **Debug:** Check source enable, controller mask/priority, route, GPIO/peripheral signal, and interrupt pending/active state.
- **Cause:** Source, routing, mask, edge/level, or hardware reset is preventing event delivery.
- **Fix:** Enable and route the source, configure trigger, clear only source flags, and service pending status.
- **Prevent:** Add startup checks for interrupt enable and pending state.

## 2. Interrupt fires repeatedly
- **Issue:** Handler loops or system stalls in one interrupt.
- **Debug:** Read source status and pending/active registers around repeated entry; scope the physical source.
- **Cause:** Source flag is not cleared, level-triggered input remains active, or edge bounces are interpreted as repeated events.
- **Fix:** Clear the correct source flag in the correct order, filter/debounce input, and add bounded work.
- **Prevent:** Document level/edge clearing and test with rapid source transitions.

## 3. Handler misses deadlines
- **Issue:** Work is late or lower-priority tasks starve.
- **Debug:** Measure entry-to-work latency, nesting, disable/lock duration, CPU load, and handler time.
- **Cause:** Priority inversion, large critical sections, heavy handler work, or RTOS preemption is delaying completion.
- **Fix:** Move work out of handler, shorten locks, use a suitable priority, and wake deferred work.
- **Prevent:** Set latency budgets and verify handler time under peak load.

## 4. Interrupt is lost during sleep or reset
- **Issue:** Wake source does not wake, or wake works only before reconfiguration.
- **Debug:** Capture wake source, clock/power domain, GPIO wake map, and low-power entry/exit state.
- **Cause:** Wake pin/source is not retained across mode or peripheral clock/power is disabled.
- **Fix:** Configure wake source in the retained domain and reinitialize peripheral state after resume.
- **Prevent:** Test every wake source across sleep and reset states.

## 5. Interrupt data races with task or callback context
- **Issue:** Shared counters/objects are corrupt or one context observes an inconsistent state.
- **Debug:** Trace ISR/task lock, shared variable, allocation/lifetime, and memory barrier; enable race or lock diagnostics if available.
- **Cause:** ISR writes are non-atomic or task teardown/free races with callback entry; missing barriers or lock scope is the separate concurrency branch.
- **Fix:** Use atomics/lockless bounded queues or ISR-safe locks, copy data and wake deferred work, and synchronize teardown before free.
- **Prevent:** Stress shared structures and teardown at peak scheduling/interrupt load; run static race and lifetime analysis.

## 6. Interrupt is lost during a priority or nesting change
- **Issue:** One interrupt works alone but misses events when nested or when priorities switch.
- **Debug:** Capture active/priority/mask and pending state for all sources; inject nested events and log entry/exit ordering.
- **Cause:** Priority is misconfigured or critical sections disable an IRQ that can preempt; nested controller state is the separate hardware branch.
- **Fix:** Assign unique supported priorities, keep critical sections short, preserve nesting state, and acknowledge pending source exactly once.
- **Prevent:** Verify nested-source injection and effective priority at every startup/reset configuration.

## 7. Interrupt source ownership changes after a peripheral or clock reconfiguration
- **Issue:** A handler stops firing or starts firing from the wrong event after clock, power, pinmux, or peripheral remapping changes.
- **Debug:** Log enable masks, route/trigger selection, clock/power state, and raw versus pending interrupt status after reconfiguration.
- **Cause:** Dynamic setup resets routing or ownership, or multiple drivers/halves of the peripheral enable or clear the same source.
- **Fix:** Centralize interrupt ownership and route setup, order clock/pin/peripheral enable, and clear only the source owned by the handler.
- **Prevent:** Run a reconfiguration matrix and assert single-owner routing in startup and suspend/resume diagnostics.
