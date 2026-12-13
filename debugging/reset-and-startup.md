# Reset And Startup Faults

## 1. Reset source is unclear
- **Issue:** Device reboots without a reliable cause.
- **Debug:** Read reset flags, watchdog, brownout, POR, and reset pin behavior at the first post-reset line.
- **Cause:** Reset flags are not captured early or reset domains have different reasons.
- **Fix:** Capture and clear/reset flags once, and preserve a timestamped reset record.
- **Prevent:** Expose reset reason and counters in telemetry and test every reset source.

## 2. Startup hangs before application
- **Issue:** Boot stops at one hardware or service initialization stage.
- **Debug:** Add stage timestamps; check clocks, memory, watchdog, storage, and dependency readiness.
- **Cause:** A required dependency is unavailable or startup waits without timeout/fallback.
- **Fix:** Sequence dependencies, add bounded waits, and provide safe defaults or recovery.
- **Prevent:** Test reset/restart under missing or delayed peripheral readiness.

## 3. Application starts with stale state
- **Issue:** Data or peripheral behavior differs after warm reset.
- **Debug:** Inspect retention RAM, registers, reset domains, and no-init variables.
- **Cause:** Warm reset does not clear state assumed to be valid only after POR.
- **Fix:** Initialize state with an explicit reset-generation marker and validate persistent values.
- **Prevent:** List retention assumptions per reset type and test every reset source.

## 4. Watchdog reboots before startup completes
- **Issue:** Device repeatedly resets during normal boot.
- **Debug:** Measure startup stage duration and watchdog configuration/feed history.
- **Cause:** Startup budget or watchdog window is too short for first-use media/calibration/inits.
- **Fix:** Use staged watchdog windows or defer enable; ensure each feed is from safe progress, not startup delay alone.
- **Prevent:** Load-test cold and first-use startup and record worst-case boot time.

## 5. Cold boot differs from warm boot state
- **Issue:** A cold power cycle passes or fails where a warm reset behaves differently.
- **Debug:** Capture POR, rail sequence, oscillator/storage readiness, reset flag, and first application state for both paths.
- **Cause:** Warm reset preserves RAM/register/clock state or cold boot lacks a peripheral stabilization period.
- **Fix:** Detect POR versus warm reset, initialize all assumed non-retained state, and use bounded ready checks from actual rail/clock state.
- **Prevent:** Test cold/warm reset matrix across voltage, temperature, and storage readiness.

## 6. Startup dependency is initialized twice or out of order
- **Issue:** Service, bus, or peripheral faults appear only after a boot variant or recovery path adds initialization.
- **Debug:** Log dependency owner/init/ready/release and compare normal, recovery, update, and resume paths.
- **Cause:** Duplicate init assumes one owner or readiness is not an explicit shared state.
- **Fix:** Centralize one init function/state machine and make dependent stages wait for ready or return a retryable error.
- **Prevent:** Model startup dependency graph and test every boot/recovery variant against it.

## 7. A failed startup silently continues
- **Issue:** Boot reports success while one feature or rail is unavailable.
- **Debug:** Check startup stage result, degraded state, logs, and feature-health dependencies after each boot.
- **Cause:** Init errors are logged but not propagated or safe defaults silently replace required production configuration.
- **Fix:** Define required versus degraded modes explicitly, stop or enter recovery for required failure, and publish failed stage/result.
- **Prevent:** Run startup health checks with each dependency removed and assert required/degraded/fallback behavior.
