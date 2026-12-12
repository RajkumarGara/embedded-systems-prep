# GPIO

## 1. Pin stays wrong during reset or sleep
- **Issue:** A pin is low/high unexpectedly while the MCU resets or enters low power.
- **Debug:** Record reset-state direction, pull, level, alternate function, power domain, and wake/sleep configuration; scope the pin with reset and rail.
- **Cause:** Reset defaults, retained wake state, or the power domain is overriding the application configuration.
- **Fix:** Define reset-safe defaults, initialize critical pins before loads are enabled, and reconfigure/restore wake domains before exit.
- **Prevent:** Add startup pin-state audit and test reset and sleep transitions with the board connected.

## 2. Output toggles but external logic does not react
- **Issue:** Firmware changes the output, but the load or peripheral remains inactive.
- **Debug:** Scope pin voltage and toggling, verify package pin and alternate function, and compare against the schematic net and load supply.
- **Cause:** Wrong package mapping, open/shorted net, insufficient source/sink, level mismatch, or output mode is preventing reaction.
- **Fix:** Correct pin map and net, select push-pull/open-drain as required, and use a suitable buffer, level shifter, or supply.
- **Prevent:** Include net continuity, pull-state, and output-load tests in board validation and production test.

## 3. Input glitch triggers a false event
- **Issue:** A stable input occasionally produces an extra interrupt or state transition.
- **Debug:** Scope the input together with interrupt state and controller edge/level settings; record EXTI status and debounce/filter configuration.
- **Cause:** Mechanical bounce, noise, missing filter/hysteresis, or an incorrect trigger type is exposing false edges.
- **Fix:** Use level-aware debounce or hardware filter, increase minimum pulse width, and prefer a stable edge/level pattern.
- **Prevent:** Characterize the input source and set debounce/filter margins in the hardware and firmware interfaces.

## 4. Pin works in debug but fails after bootloader handoff
- **Issue:** Correct pin behavior before reset, bootloader jump, or application entry changes afterward.
- **Debug:** Compare direction, pull, alternate function, lock state, and peripheral clock in bootloader and application; dump registers at both stages.
- **Cause:** Bootloader or application initialization overwrites a shared pin configuration, or one stage changes clock/reset state.
- **Fix:** Centralize pin ownership, restore required state after handoff, and lock configuration only after startup is complete.
- **Prevent:** Test every boot, recovery, and reset path with critical pin state captured before and after handoff.

## 5. GPIO interrupt fires for a pin that appears electrically idle
- **Issue:** Controller reports an edge or level event but a scope shows no threshold crossing.
- **Debug:** Read raw pin, interrupt status, pending status, alternate function, and port mux; correlate trigger edge and electrical threshold.
- **Cause:** Port bits from the wrong instance, stale pending status, or software-simulated events create false interrupts; ringing or threshold crossing is electrical.
- **Fix:** Read/clear the owning source status in the correct order, reconfigure the trigger, and add hardware or software filtering matched to pulse width.
- **Prevent:** Add raw/latched pin transition tests and assert interrupt-source ownership in startup diagnostics.

## 6. Pin state differs only after sleep resume or low-power wake
- **Issue:** A GPIO or wake pin holds the expected state in normal run mode but changes, glitches, or wakes on resume.
- **Debug:** Capture port/latch/alternate-function and wake state immediately after sleep entry, wake event, and resume; compare to reset startup.
- **Cause:** Sleep power domain, backup state, pad configuration, pull, or wake routing is not restored consistently.
- **Fix:** Save/restore required GPIO and wake configuration or define a post-wake reconfiguration step in one lifecycle owner.
- **Prevent:** Test every sleep/wake mode and reset source with pins and external pull/driver loads connected.

## 7. External load or cabling corrupts GPIO levels despite correct firmware
- **Issue:** Bench GPIO works but a harness, enclosure, or actuator causes false input transitions or cannot pull an output as required.
- **Debug:** Measure pin voltage and source/sink current at the connector under idle, switching, and worst-temperature/load conditions.
- **Cause:** Cable impedance, leakage, loading, termination, or ESD/EMI shifts the pin away from input thresholds or output margin.
- **Fix:** Adjust termination, series resistance, buffers, threshold/Pull configuration, or cable/shielding and clamp external transients.
- **Prevent:** Qualify GPIO with production harnesses and connectors plus worst-load, long-cable, and enclosure tests.
