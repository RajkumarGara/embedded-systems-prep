# Brownout And Undervoltage

## 1. Device resets only during load peaks
- **Issue:** Restart occurs when motors, radios, LEDs, or flash write loads activate.
- **Debug:** Scope rails and reset pin with the trigger load and correlate reset-cause flags.
- **Cause:** Supply impedance or decoupling cannot absorb the transient, or reset threshold is too close to normal operation.
- **Fix:** Improve decoupling and converter transient response, stagger load activation, and select a suitable reset threshold.
- **Prevent:** Test reset margin with peak current, cold supply, and minimum battery voltage.

## 2. Supply reports low voltage but rail is apparently stable
- **Issue:** Monitoring or firmware flags undervoltage without a rail reset.
- **Debug:** Measure rail at the monitor and load, then compare ADC scaling and update timing.
- **Cause:** ADC reference/scale error, probe point difference, or threshold/hysteresis is misconfigured.
- **Fix:** Calibrate the monitor, move sensing close to the rail, and add hysteresis/debounce to warning logic.
- **Prevent:** Include monitor calibration and voltage-margin tests in production test.

## 3. Brownout recovery is unsafe or incomplete
- **Issue:** Device resumes with stale peripherals or an invalid application state.
- **Debug:** Record reset reason and peripheral/flash state across undervoltage and power removal.
- **Cause:** Reset domains, retention flags, or peripheral reinitialization do not cover the low-voltage event.
- **Fix:** Reset affected peripherals, validate persistent state, and block external actions until rail stability is confirmed.
- **Prevent:** Define safe startup state and reset-invariant data before functional testing.

## 4. Battery voltage drops below minimum only in use
- **Issue:** Voltage is acceptable at rest but collapses under load.
- **Debug:** Measure voltage and current at battery terminals during the peak load with temperature recorded.
- **Cause:** Battery impedance, aging, cable/connector resistance, or source capability is reducing delivered voltage.
- **Fix:** Replace or resize the source, reduce transient load, and add headroom or load shedding.
- **Prevent:** Derate battery and connector limits across temperature and end-of-life behavior.

## 5. Warning threshold fires too late or oscillates
- **Issue:** A voltage warning arrives after the board has already reset or alternates rapidly near threshold.
- **Debug:** Scope rail and ADC warning at the same trigger, with temperature/load held constant, and log threshold hysteresis.
- **Cause:** Monitor sense lag or small hysteresis misses the transient; wrong sense point or ADC scale makes the branch appear electrical.
- **Fix:** Sense close to the critical rail/load, tune ADC scale and hysteresis, and trigger load shedding before reset margin is crossed.
- **Prevent:** Validate warning lead time and threshold stability during fast-load and cold-source testing.

## 6. Retained data survives a reset that should erase it
- **Issue:** A warm reset or low-voltage event uses stale state as if power was new.
- **Debug:** Inspect reset domains, retention RAM, no-init variables, and reset reason on POR versus brownout.
- **Cause:** Warm/low-voltage reset does not clear all retention domains or the application lacks a power-cycle generation marker.
- **Fix:** Add explicit POR generation/version state and reinitialize every state not intentionally retained across the lowest reset voltage.
- **Prevent:** Test stale-state invariants for POR, warm reset, watchdog, brownout, and battery disconnect.

## 7. Supply remains within range but high-speed load exposes reset margin
- **Issue:** Random resets appear during wireless bursts or motor switching even though average rails and brownout thresholds look acceptable.
- **Debug:** Trigger the load repeatedly while recording rail voltage, reset reason, current, and reset timing on an oscilloscope.
- **Cause:** Pulse droop, connector resistance, or reset-release delay leaves too little transient margin despite a compliant steady-state measurement.
- **Fix:** Improve decoupling and rail impedance, tune brownout monitoring/hold-up, and stagger load startup or assert reset hold-up.
- **Prevent:** Add load-transient, cable-impedance, temperature, and minimum-battery qualification to brownout regression tests.

## 8. Brownout detector chatters near its threshold
- **Issue:** The processor repeatedly enters and exits reset or a low-voltage handler while the supply hovers near the configured trip point.
- **Debug:** Capture the rail and reset/BOR signal together, then compare the falling and rising thresholds, hysteresis, and recovery delay with the measured rail ripple.
- **Cause:** Ripple or load-induced droop crosses a threshold with insufficient hysteresis, or firmware reacts to every ADC sample without filtering transient noise.
- **Fix:** Correct the supply transient first, then configure a datasheet-compliant threshold and recovery margin; add bounded filtering to warnings without delaying hardware reset protection.
- **Prevent:** Sweep input voltage slowly and apply fast load steps to verify one clean trip and one stable recovery rather than repeated threshold crossings.

## 9. Brownout warning arrives too late to save persistent data
- **Issue:** A low-voltage warning is recorded, but flash writes or critical shutdown work are interrupted before completion.
- **Debug:** Measure warning-to-reset time under the fastest expected rail collapse and compare it with worst-case flash erase/write and shutdown duration.
- **Cause:** The warning threshold is too close to the minimum operating voltage, hold-up energy is insufficient, or the handler performs more work than the available time permits.
- **Fix:** Raise the warning point with margin, reserve sufficient hold-up, and keep the brownout path to bounded actions such as stopping new writes and committing only a small validated record.
- **Prevent:** Test abrupt source removal at multiple loads and verify recovery from an interrupted write using the actual production storage.

## 10. Brownout reset is misreported as a watchdog or software reset
- **Issue:** Field telemetry attributes resets to firmware even though events cluster around load peaks or a weak battery.
- **Debug:** Read and preserve hardware reset-cause flags before startup code clears them; correlate reset timestamps with rail telemetry, load state, and watchdog history.
- **Cause:** Reset flags are overwritten or cleared too early, or multiple reset sources are collapsed into one generic reboot reason.
- **Fix:** Capture all latched causes at the earliest startup point and store a versioned reset record before initializing subsystems that may clear the flags.
- **Prevent:** Inject brownout, watchdog, external reset, and software reset separately and verify telemetry distinguishes each source, including combined causes.
