# Kernel And Driver Faults

## 1. Driver probe fails
- **Issue:** Device is absent or probe log reports a missing dependency/error.
- **Debug:** Read kernel log, DT/firmware node, resource/clock/regulator dependencies, and probe deferrals.
- **Cause:** Node/resource mismatch or a required clock/regulator/supply dependency is unavailable.
- **Fix:** Correct DT/resource definitions and dependency initialization; defer only when truly unavailable.
- **Prevent:** Boot-test every board variant and required probe dependency.

## 2. I/O request hangs or times out
- **Issue:** Read/write, ioctl, or device open never completes.
- **Debug:** Check process wait state, kernel logs, queue state, hardware status, timeout/retry, and lock ownership.
- **Cause:** Hardware is stalled, work queue/IRQ callback is blocked, or a lock or completion is never released.
- **Fix:** Bound waits, recover hardware, release locks on all paths, and return focused errors.
- **Prevent:** Stress concurrency and power/reset paths; add watchdogs for driver transactions.

## 3. Memory or synchronization fault
- **Issue:** Kernel warning, OOPS, use-after-free, or corruption occurs in driver paths.
- **Debug:** Capture stack, address, lockdep/RCU logs, IOMMU/SMMU, and allocation lifetime.
- **Cause:** Wrong lifetime, missing barrier, locking race, or data transfer mapping error is corrupting state.
- **Fix:** Fix ownership/lifetime, lock protocol, barriers, and mapping/unmap boundaries.
- **Prevent:** Run sanitizer/runtime validation and stress suspend/resume and hot-unplug cases.

## 4. Debug probe or trace changes behavior
- **Issue:** Driver works under tracing or debugger but fails in normal runtime.
- **Debug:** Compare timing, IRQ affinity, throttling, module load order, and kernel instrumentation.
- **Cause:** Timing, scheduling, or initialization ordering was masking or shifting the defect.
- **Fix:** Add explicit initialization and synchronization and use bounded real-time or completion state.
- **Prevent:** Test with tracing disabled and across CPU/IRQ affinity and load.

## 5. Driver works in isolation but fails during suspend/resume
- **Issue:** Resume hangs, devices disappear, or callbacks arrive with no valid hardware state.
- **Debug:** Capture PM callbacks, regulator/clock state, IRQ wake state, link status, and kernel traces across suspend, resume, and runtime PM.
- **Cause:** Callback order or retained clock/regulator state is wrong; hardware itself can remain wake-ineligible as a separate device branch.
- **Fix:** Balance runtime PM references, reinitialize clocks/regulators/resets in callback order, and restore IRQ and transfer state before marking resume complete.
- **Prevent:** Run suspend/resume stress across each wake source and load; assert runtime-PM reference and hardware-state invariants.

## 6. I/O access faults at the wrong address or time
- **Issue:** IOMMU/SMMU fault, incoherent data, or transfer completion mismatch appears.
- **Debug:** Record virtual/physical IOVA, map/unmap, buffer lifetime, cache ownership, completion, and fault address.
- **Cause:** Unmapped I/O address or freed buffer is reused; cache ownership/barrier mismatch creates a separate coherence branch.
- **Fix:** Map a stable owner buffer for the exact transfer, barrier and flush according to ownership, and unmap only after completion and callback synchronization.
- **Prevent:** Run IOMMU fault, repeated transfer, and hot-unplug/lifetime stress with integrity patterns.

## 7. Module unload or hot-unplug races active work
- **Issue:** Kernel warning, hang, or crash occurs during unload or removal.
- **Debug:** Trace work queues, timers, IRQ, references, callback registration, and remove/unbind sequence.
- **Cause:** A callback or work item outlives object ownership or remove waits for work from the wrong context.
- **Fix:** Quiesce IRQ/work/timers, unregister callbacks, drain references, then free state; use asynchronous removal only with owned completion.
- **Prevent:** Stress bind/unbind, module unload, suspend, and active-I/O combinations under load.
