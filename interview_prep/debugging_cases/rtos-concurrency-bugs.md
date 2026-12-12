# RTOS and Concurrency Debugging

## 1. High-priority work is blocked by priority inversion
- **Issue:** A critical task misses deadlines only while a medium-priority task runs.
- **Debug:** Trace task states, scheduler intervals, mutex owners, and wait durations. Isolate the high/medium/low combination; if the low-priority owner delays while the medium-priority task runs, the evidence separates inversion from CPU starvation or slow hardware.
- **Cause:** A low-priority task holds a mutex needed by the high-priority task, and a medium-priority task repeatedly preempts the owner.
- **Fix:**

```c
SemaphoreHandle_t mutex = xSemaphoreCreateMutex();
```

Use priority inheritance or a priority ceiling and keep the critical section short.
- **Prevent:** Reserve mutexes for short exclusions and stress-test high/medium/low scheduling combinations.

## 2. Tasks deadlock on circular mutex waits
- **Issue:** Tasks remain blocked while unrelated interrupts and watchdog activity continue.
- **Debug:** Inspect task states and `uxTaskGetSystemState()` for blocked mutex takes; map every held and requested mutex. A closed wait cycle proves ownership/deadlock; blocked-on-I/O only points to separate progress or timeout problems.
- **Cause:** Two or more tasks acquire shared mutexes in incompatible orders and retain a lock needed by another.
- **Fix:**

```c
xSemaphoreTake(mutex_a, timeout);
xSemaphoreTake(mutex_b, timeout);
// work
xSemaphoreGive(mutex_b);
xSemaphoreGive(mutex_a);
```

Every task uses the same lock order, and bounded waits release already held resources before retry.
- **Prevent:** Publish lock order, require bounded waits, and test lock combinations under trace.

## 3. Producer and consumer observe inconsistent state
- **Issue:** Data changes randomly under task switching or interrupt pressure, and adding debug output changes the result.
- **Debug:** Trace every access and repeat with scheduling and interrupt rates varied independently. Sequence mismatches with low interrupt load point to task ownership; mismatches only under interrupts point to ISR/task synchronization or atomicity.
- **Cause:** A shared variable has no synchronization, or an update spans several native or logical fields.
- **Fix:**

```c
QueueHandle_t sensor_queue = xQueueCreate(5, sizeof(sensor_sample_t));

void publish_sample(sensor_sample_t *sample) {
    xQueueSend(sensor_queue, sample, portMAX_DELAY);
}
```

Use queues for ownership handoff and mutexes only for genuinely shared mutable state.
- **Prevent:** Prefer message ownership transfer, document shared state, and test maximum task-switch and interrupt rates.

## 4. A task overruns its stack
- **Issue:** A task corrupts locals or another task's region and faults appear at unrelated locations.
- **Debug:** Query `uxTaskGetStackHighWaterMark(NULL)`, enable overflow checking, and capture the task name in `vApplicationStackOverflowHook`. Compare depth/maximum-payload runs against a shallow run; a reserve that disappears on the same task separates software stack growth from a peripheral or heap fault.
- **Cause:** Large locals, deep calls, interrupts, or library functions exceed the task allocation.
- **Fix:**

```c
#define configCHECK_FOR_STACK_OVERFLOW 2
UBaseType_t remaining = uxTaskGetStackHighWaterMark(NULL);
```

Increase the stack, move burst buffers to static storage, and include interrupt/library frames in the worst-case reserve.
- **Prevent:** Measure high-water marks in CI, fail at a reserve threshold, and test deep-call and maximum-payload paths.

## 5. Interrupt handlers spend too long in ISR context
- **Issue:** Events are missed, interrupts become late, or tasks starve while peripheral activity is high.
- **Debug:** Measure ISR entry-to-return duration and interrupt latency, then trace queue depth and overrun counters. A long ISR with stable queue depth separates handler work from scheduler starvation; growing queue depth separates insufficient downstream processing from source overload.
- **Cause:** The ISR parses packets, performs blocking I/O, or runs policy work instead of acknowledging and handing off bounded work.
- **Fix:**

```c
void UART_RX_ISR(void) {
    BaseType_t wake = pdFALSE;
    uint8_t byte = UART->DR;
    xQueueSendFromISR(rx_queue, &byte, &wake);
    clear_rx_flag();
    portYIELD_FROM_ISR(wake);
}
```

Move parsing and policy to a task and retain only capture/acknowledge/handoff in the ISR.
- **Prevent:** Budget worst-case ISR time and monitor queue depth or overrun loss under maximum event rate.

## 6. A queue or mailbox loses or duplicates an item
- **Issue:** A task receives fewer events than the source produced or processes the same sequence twice.
- **Debug:** Add source sequence numbers and receive sequence numbers, then compare queue length, sends, receives, and overrun counters. If source and send sequence differ, use lost-send evidence; if send and receive differ, separate consumer bugs from queue capacity.
- **Cause:** Sends use the wrong timeout/full-queue policy, consumers copy but do not consume correctly, or an item is reused after ownership transfer.
- **Fix:**

```c
sensor_sample_t sample;
if (xQueueSend(queue, &sample, pdMS_TO_TICKS(100)) != pdPASS) {
    record_queue_full();
}
```

Publish copied value data or enforce ownership transfer, then define and count a single loss policy.
- **Prevent:** Test full, empty, and timeout transitions and expose queue depth/total-send/total-receive telemetry.

## 7. A task spins or starves under load
- **Issue:** CPU usage is always concentrated in one task or higher-priority work progresses but lower-priority work never gets scheduled.
- **Debug:** Trace ready/running/blocked states and CPU time per task. A running zero-delay task is distinguishable from blocked tasks, mutex waits, or repeated preemption by a ready higher-priority task.
- **Cause:** Polling uses no blocking delay, the task never reaches a wait state, or priorities are assigned by interrupt frequency rather than real deadline.
- **Fix:** Replace busy polling with event/notification/queue waits and bound event batching; add a delay or suspend point to periodic maintenance work.
- **Prevent:** Require blocking waits in runnable loops, define priority by deadline and criticality, and enforce CPU-budget tests.

## 8. Memory corruption appears only after task or subsystem churn
- **Issue:** Crashes follow repeated create/delete, suspend/resume, or mode transitions rather than normal steady-state operation.
- **Debug:** Log object lifecycle and ownership, then reproduce create/delete alone before stressing the scheduler. A deterministic crash tied to teardown separates stale references and double release from timing-independent corruption or hardware faults.
- **Cause:** A task or callback continues using deleted objects, a buffer is returned while still referenced, or initialization/destroy paths are repeated without symmetry.
- **Fix:** Serialize shutdown, cancel callbacks, join or flag task exit, invalidate references, and release resources only after no owner can use them.
- **Prevent:** Use explicit lifecycle state machines, static objects where practical, leak/lifetime checks, and repeated start-stop stress tests.
