# RTOS Issues

## 1. Task does not run
- **Issue:** Ready task never enters or runs less than expected.
- **Debug:** Inspect state, priority, scheduler, stack, pending signal/mutex, and watchdog trace.
- **Cause:** Blocked/deleted state, priority issue, scheduler pause, or resource wait is preventing dispatch.
- **Fix:** Correct unblock/state/resource handling and restart scheduler in the appropriate context.
- **Prevent:** Monitor task state and enforce bounded waits so blocked tasks cannot remain stuck indefinitely.

## 2. Heap or stack allocation fails
- **Issue:** Task, queue, or object creation returns an allocation error, or a running task corrupts memory after exceeding its stack.
- **Debug:** Read alloc counters, peak stack, heap/partition size, and allocation call context.
- **Cause:** Fragmentation, leak, oversized statics, or wrong memory pool is exhausting capacity.
- **Fix:** Resize or preallocate, free lifecycle objects, and move work outside constrained pools.
- **Prevent:** Set allocation limits and test peak load over extended runtime.

## 3. Scheduling latency spikes
- **Issue:** Tasks miss ticks or deadlines during burst/lock activity.
- **Debug:** Timestamp scheduler entry/exit and trace ticks, interrupts, lock hold, and CPU load.
- **Cause:** Long critical section, interrupt storm, priority issue, or CPU contention is blocking scheduling.
- **Fix:** Shorten critical sections, defer work, balance priorities/affinity, and throttle bursts.
- **Prevent:** Measure worst-case task latency under peak interrupt and CPU load, and alert on budget violations.

## 4. RTOS object is used in the wrong context
- **Issue:** Call from ISR or callback faults, hangs, or reports invalid state.
- **Debug:** Check call stack, API variant, object owner, and RTOS/interrupt mode diagnostics.
- **Cause:** Blocking API or ISR-unsafe object use occurs in interrupt/context with no timeout.
- **Fix:** Use ISR-safe/nonblocking APIs or defer work to a task; replace invalid object use.
- **Prevent:** Document API context constraints and add static/runtime misuse checks.

## 5. Priority inversion blocks a critical task
- **Issue:** High-priority work waits on a low-priority owner or mutex while medium work runs.
- **Debug:** Trace lock owner/waiter, priority inheritance, CPU, and critical-section hold time.
- **Cause:** Mutex ownership or priority inheritance is disabled/misconfigured or a lock spans slow I/O.
- **Fix:** Use priority inheritance if supported, shorten lock scope, preallocate/partition resources, and move slow work outside the lock.
- **Prevent:** Stress mixed priorities and alert on long lock hold/wait duration.

## 6. Deadlock occurs in a shutdown or error path
- **Issue:** Tasks stop at teardown, resource cleanup, or fault handling instead of recovering.
- **Debug:** Capture task states, lock/mutex/signal ownership, and call stack for every blocked owner.
- **Cause:** Lock acquisition order or cancel/cleanup path creates a cycle or waits for work that holds a lock.
- **Fix:** Establish one lock order, use bounded waits/timeouts, and unwind/cancel resources in the reverse or owner context.
- **Prevent:** Run shutdown/error-path stress with lock-order and timeout assertions.

## 7. Tick or scheduler clock stalls in low power
- **Issue:** Delay, timeout, or task scheduling differs after sleep/resume or clock switch.
- **Debug:** Compare tick source, counter, interrupt wake, RTC compensation, and task timeout state before/after transition.
- **Cause:** Tick clock is stopped/not retained or software uses the wrong elapsed-time source across low-power wake.
- **Fix:** Configure a reliable wake/tick source, compensate elapsed ticks, and reinitialize/advance scheduler time without double-counting.
- **Prevent:** Test every low-power and clock-transition mode with deadline/tick soak coverage.

## 8. Queue or semaphore remains full or unavailable
- **Issue:** Producers stop making progress even though consumers appear active, or sends fail after a burst.
- **Debug:** Record queue depth, send/receive result, wait timeout, producer rate, and consumer service time; check whether the object is used from task or ISR context.
- **Cause:** The consumer cannot keep up, failed sends are ignored, or a blocking call is used from a context that cannot wait.
- **Fix:** Define a bounded full-queue policy, service data at the required rate, and use the correct ISR-safe API with explicit loss/back-pressure behavior.
- **Prevent:** Load-test empty/full boundaries and assert that every rejected send is counted and handled.

## 9. Task priorities cause starvation after adding a new service
- **Issue:** Existing tasks met deadlines before a new task was introduced, but one or more now receive little or no CPU time.
- **Debug:** Capture ready/running states and CPU budget by task, then vary the new task's priority and blocking behavior independently.
- **Cause:** A high-priority task runs continuously or blocks only on infrequent events, leaving lower-priority work no scheduling opportunity.
- **Fix:** Make periodic work block or yield, assign priorities from deadlines and criticality, and bound execution per activation.
- **Prevent:** Add CPU-budget and starvation thresholds for the full task set under peak event rates.

## 10. RTOS API call fails only from a particular task or ISR priority
- **Issue:** A queue, semaphore, or notification operation asserts or returns an error only at certain interrupt priorities.
- **Debug:** Check the calling context, configured maximum syscall interrupt priority, task handle, and exact API variant; capture the assert site and effective priority encoding.
- **Cause:** The interrupt priority is above the RTOS-safe syscall threshold or the code uses a task-only API from interrupt context.
- **Fix:** Use the documented ISR variant at an allowed priority, defer work when necessary, and configure priority grouping consistently with the RTOS port.
- **Prevent:** Validate interrupt priorities at startup and test every RTOS API caller in its real execution context.
