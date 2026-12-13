# Watchdogs

## 1. Watchdog resets a healthy system
- **Issue:** The device periodically resets during apparently healthy operation, with no matching crash or reported task failure before reboot.
- **Debug:** Record reset reason, feed timestamp, watchdog window, task stalls, and low-power/clock state.
- **Cause:** Feed logic, clock/window, task starvation, or watchdog configuration is too aggressive.
- **Fix:** Feed from a verified liveness path, widen only to a measured safe budget, and stop feeds during suspend where required.
- **Prevent:** Log first missed feed and test startup/load/reset transitions.

## 2. Watchdog never resets or resets too late
- **Issue:** Hung software continues or reset arrives outside the recovery target.
- **Debug:** Stop or force liveness paths and inspect watchdog enable/lock, clock, window, and reset routing.
- **Cause:** Watchdog disabled/locked wrong, wrong clock/window, or reset routed to a domain that does not restore app state.
- **Fix:** Enable and lock the correct watchdog, configure its reset domain/window, and test a forced timeout.
- **Prevent:** Add watchdog timeout coverage to power-on and production self-test.

## 3. Multiple watchdog owners conflict
- **Issue:** Feed occurs under one state while another subsystem is hung.
- **Debug:** Map every feed, owner, subsystem, and window in a timing trace.
- **Cause:** A global feed hides a hung critical task or separate watchdog owners share the wrong window.
- **Fix:** Assign liveness to critical services or use independent watchdogs; stop global implicit feeding.
- **Prevent:** Assign one documented owner and measurable progress condition to every watchdog feed path.

## 4. Post-reset state does not recover
- **Issue:** Device reboots but remains stuck or repeats the watchdog reset.
- **Debug:** Capture reset flags and first boot stage, and test a single forced watchdog timeout.
- **Cause:** Reset does not initialize a dependent subsystem or a latched bad state persists.
- **Fix:** Clear stale state, set a safe boot mode, and bound recovery; use a fallback image/config if needed.
- **Prevent:** Test repeated watchdog resets and verify reset diagnostics plus last-known-good recovery state survive each reboot.

## 5. Window watchdog rejects every valid short/long cycle
- **Issue:** Healthy software trips or cannot feed because feed events fall outside a sliding window.
- **Debug:** Timestamp feed and reset events; compare configured open/closed window, clock, and feed jitter.
- **Cause:** Window units, clock source, or delayed startup differ from software timing; an always-on independent watchdog is a separate owner branch.
- **Fix:** Configure window units and clock from measured tick time, reduce feed jitter, and allow only a measured startup feed schedule.
- **Prevent:** Characterize feed interval at worst load and clock variation and regression-test window settings.

## 6. External or independent watchdog stays active across firmware update or recovery
- **Issue:** Update/recovery stalls or reboots because watchdog servicing differs between bootloader and application states.
- **Debug:** Log watchdog source, feed owner, boot stage, reset reason, and elapsed time through normal boot, update, rollback, and recovery.
- **Cause:** Bootloader/application use incompatible timeout policies or an external watchdog is enabled before firmware establishes the correct service owner.
- **Fix:** Define one transition policy, extend or hold watchdog only in known boot phases, and assign servicing ownership explicitly across handoff.
- **Prevent:** Test update/recovery timeouts and repeated handoff under cold/warm reset and minimum supply.

## 7. Watchdog reset is caused by temporary load but masks a deeper starvation/liveness issue
- **Issue:** Feed misses correlate with high CPU/bus/interrupt load or a blocked task, and disabling watchdog exposes or changes the fault.
- **Debug:** Capture task/interrupt timing, lock/queue state, CPU/bus utilization, and feed misses before reset across repeated peak-load runs.
- **Cause:** A broad watchdog masks a task/liveness or lock bottleneck instead of isolating the missed subsystem and deadline.
- **Fix:** Partition watchdog ownership or liveness proofs and fix starvation/deadlock, preserving reset as the last-resort recovery.
- **Prevent:** Soak under peak load and fault-inject each feed owner to verify isolation and bounded reset recovery.

## 8. Watchdog is fed even though a critical task has stopped making progress
- **Issue:** A task is deadlocked or no longer producing output, but the device never resets because another context continues feeding the watchdog.
- **Debug:** Trace who feeds the watchdog and compare each feed with task progress, such as completed work or queue consumption. A heartbeat that only proves scheduling may hide a stuck task.
- **Cause:** The watchdog feed proves only that some code is running, not that safety-critical tasks are meeting their liveness requirements.
- **Fix:** Feed from a supervisor only after checking bounded progress from each critical task; stop feeding and record the missing owner when a deadline is exceeded.
- **Prevent:** Fault-inject a blocked or starved task and verify that the watchdog resets within the specified recovery time while preserving the task identity in diagnostics.

## 9. Watchdog repeatedly resets the device before useful diagnostics are saved
- **Issue:** The device enters a rapid reboot loop and each boot erases or overwrites the evidence needed to identify the original hang.
- **Debug:** Check reset-cause flags, boot count, retained memory, and whether startup code clears diagnostic storage before copying it to nonvolatile memory. Distinguish a repeated watchdog reset from a power-on reset or brownout.
- **Cause:** Crash data is not persisted across reset, or recovery work takes longer than the watchdog timeout and triggers another reset before the system reaches a safe mode.
- **Fix:** Preserve reset reason and a compact crash record in retained storage, use a bounded recovery boot path, and enter a safe mode after a configured number of consecutive failures.
- **Prevent:** Test repeated forced hangs and power cycles to confirm that the first-failure record survives and recovery does not destroy it.

## 10. Watchdog timing changes unexpectedly after a clock or low-power transition
- **Issue:** The same feed interval is accepted during normal operation but causes a timeout or window violation after clock changes or sleep.
- **Debug:** Measure the watchdog's actual clock source and tick rate before and after each transition; compare elapsed wall time with the configured reload/window values and sleep behavior.
- **Cause:** The watchdog uses an independent or low-speed clock that is not recalibrated with the CPU clock, or the selected low-power mode pauses or changes its source.
- **Fix:** Derive timeout calculations from the watchdog clock, not CPU frequency, and explicitly define whether the watchdog runs, pauses, or is serviced during each sleep state.
- **Prevent:** Measure timeout bounds across clock changes, sleep modes, and oscillator tolerances, then test both the shortest and longest valid feed intervals.
