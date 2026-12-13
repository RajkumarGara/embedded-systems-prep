# Clock Configuration

## 1. Peripherals run at the wrong frequency
- **Issue:** UART baud, timer tick, or CPU timing differs from configuration.
- **Debug:** Output a reference clock or scope generated clocks; inspect clock tree, PLL, and prescalers.
- **Cause:** A parent clock, PLL lock, divider, or peripheral clock enable is different from the assumed source.
- **Fix:** Set and verify the actual clock tree, lock PLL before use, and enable the correct source.
- **Prevent:** Freeze clock configuration and test generated output frequencies at boot.

## 2. System starts without PLL lock
- **Issue:** Startup sometimes continues before the PLL is ready, causing boot failures or peripherals to run at the fallback frequency.
- **Debug:** Read lock and status flags during startup and scope reset-to-lock timing.
- **Cause:** PLL feedback/divider is invalid, crystal is unstable, or code starts peripherals before lock.
- **Fix:** Wait for lock or ready status and fallback to a safe clock before downstream initialization.
- **Prevent:** Add startup clock validation and enforce minimum crystal/PLL stabilization time.

## 3. RTC or low-speed clock is inaccurate
- **Issue:** Time drift exceeds specification or wakeups occur early/late.
- **Debug:** Measure low-frequency output over a known interval and inspect load capacitance and temperature.
- **Cause:** Crystal trimming, geometry, load, or calibration interval is incorrect.
- **Fix:** Tune or replace the crystal/load network and apply calibrated RTC correction if supported.
- **Prevent:** Characterize drift across temperature and set calibration with a traceable reference.

## 4. Clock change causes peripheral fault
- **Issue:** USB, UART, timer, or peripheral fails after dynamic frequency switch.
- **Debug:** Correlate peripheral error counters and register state with the clock transition log.
- **Cause:** A peripheral or bus remains on an unavailable source during a switch, or timeout budgets are not updated.
- **Fix:** Sequence clock domains and peripheral disables explicitly, then reconfigure clocks and release devices.
- **Prevent:** Permit only tested clock transitions and validate domain readiness in startup code.

## 5. Peripheral divider produces aliasing or truncated timing
- **Issue:** Timer, bus, or generated clock differs slightly and only certain counts are reproducible.
- **Debug:** Measure output frequency and compare source, integer/fractional divider, prescaler, and rounding in the clock tree.
- **Cause:** Divider rounding or source/target clock ratio is outside the required error band; wrong clock gate appears as zero output.
- **Fix:** Select a valid source/divider combination, enable fractional mode only within specification, and recalculate prescalers from the actual source.
- **Prevent:** Enforce per-peripheral frequency and tolerance budgets in clock configuration validation.

## 6. Clock recovery fails after suspend or reset
- **Issue:** A peripheral stops after resume while the CPU and default clocks appear healthy.
- **Debug:** Capture parent source, gate, reset, ready/lock, and peripheral registers before suspend and immediately after resume.
- **Cause:** Retained clock state or restore order differs from cold startup, while a real loss of PLL lock is a separate source branch.
- **Fix:** Restore lock/source/divider/gate state explicitly before peripheral resume and wait for ready in a bounded sequence.
- **Prevent:** Test cold boot and every suspend/resume/reset source with one clock-tree self-check.

## 7. Clock configuration is valid in firmware but conflicts with board revision straps or oscillators
- **Issue:** Two boards or lots run the wrong clock despite identical firmware, while the MCU clock tree reports configured values.
- **Debug:** Compare board IDs/revisions, crystal or oscillator markings, strap states, measured clocks, and applied clock selection.
- **Cause:** Board revision uses a different oscillator, divider, strap, or pinmux, while firmware assumes a single hardware option.
- **Fix:** Detect installed clock hardware or add an explicit board-variant clock table and pin/strap configuration.
- **Prevent:** Add oscillator/strap variants to bring-up fixtures and verify clock identity in manufacturing test.

## 8. CPU runs too fast for flash or the selected voltage range
- **Issue:** Firmware boots at a low frequency but faults, reads invalid instructions, or behaves intermittently after switching to a higher clock.
- **Debug:** Record the CPU frequency, supply voltage, flash wait-state setting, and voltage-scaling state at the transition. Compare the configured wait states and operating range with the MCU datasheet for that exact frequency and voltage.
- **Cause:** The clock is raised before flash latency or voltage scaling is configured, or the requested frequency exceeds the board's supply and silicon limits.
- **Fix:** Set voltage scaling and flash latency before increasing frequency, switch clocks in the documented order, and fall back to a safe source if readiness checks fail.
- **Prevent:** Test every supported frequency/voltage combination and assert that the flash and power settings are valid before enabling the faster clock.

## 9. Clock security fallback silently changes peripheral timing
- **Issue:** The system remains running after an oscillator fault, but serial links, timers, or sampling rates become incorrect.
- **Debug:** Inspect clock-security and oscillator-failure flags, identify the active system and peripheral sources after the event, and measure output periods against the expected fallback clock.
- **Cause:** The MCU correctly switches to a backup source, but firmware continues using divider values calculated for the failed oscillator.
- **Fix:** Handle the clock-failure event, recalculate dependent peripheral settings from the active source, and move critical functions to a defined safe state if timing cannot be maintained.
- **Prevent:** Inject oscillator failure where supported and verify the fallback path reports the event and restores or disables every clock-dependent function.

## 10. A clock output or oscillator stops only under load
- **Issue:** The board runs normally in a simple test but loses clock stability when peripherals, radios, or high-current loads become active.
- **Debug:** Probe the oscillator and supply during load transitions; check ready status, crystal drive, grounding, and switching noise. Correlation with load rather than average frequency suggests supply or layout margin.
- **Cause:** Supply droop, coupling, poor crystal layout/load, or excessive oscillator loading reduces startup or run-time margin.
- **Fix:** Correct the supply or layout issue, use the specified crystal/load network, and add a bounded readiness/fallback sequence before clock-dependent initialization.
- **Prevent:** Qualify oscillator startup and stability while switching worst-case loads across voltage and temperature corners.
