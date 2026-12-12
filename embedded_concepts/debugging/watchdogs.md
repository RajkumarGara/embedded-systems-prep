# Watchdogs

## 1. Watchdog resets a healthy system
- **Issue:** Periodic reboot occurs with no handler or fault.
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
- **Prevent:** Document watchdog ownership and liveness criteria.

## 4. Post-reset state does not recover
- **Issue:** Device reboots but remains stuck or repeats the watchdog reset.
- **Debug:** Capture reset flags and first boot stage, and test a single forced watchdog timeout.
- **Cause:** Reset does not initialize a dependent subsystem or a latched bad state persists.
- **Fix:** Clear stale state, set a safe boot mode, and bound recovery; use a fallback image/config if needed.
- **Prevent:** Test repeated watchdog recovery and retain last-known-good state.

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
