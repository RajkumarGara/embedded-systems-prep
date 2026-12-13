# Sensor Initialization

## 1. Sensor probe/initialization fails
- **Issue:** The driver cannot read the expected sensor identity or complete its register setup before the initialization timeout expires.
- **Debug:** Check supply/reset/power-up timing, ID register, bus response, interrupt, and configuration sequence.
- **Cause:** Power/clock/bus timing or wrong part/address/variant is preventing initialization.
- **Fix:** Release reset in the required order, verify ID/address, and apply the correct startup sequence.
- **Prevent:** Add startup readiness and ID checks for every sensor variant.

## 2. Sensor reports invalid data on first sample
- **Issue:** NaN, saturation, stale, or out-of-range value appears after enable.
- **Debug:** Time first valid status/data-ready, warm-up, and configuration writes.
- **Cause:** Sample is read before conversion, calibration, or settling completes.
- **Fix:** Wait for ready/data-valid status and discard or reject samples until valid.
- **Prevent:** Record warm-up/setup time and test cold and rapid re-enable starts.

## 3. Sensor works alone but fails with concurrent devices
- **Issue:** Shared bus or interrupt is wrong when other devices operate.
- **Debug:** Trace bus transactions, reset/enable GPIO, interrupts, power, and timing of each sensor.
- **Cause:** Address/pin collision, shared resource use, or power sequencing is conflicting across devices.
- **Fix:** Assign unique address/route and serialize or sequence startup; isolate shared power/bus faults.
- **Prevent:** Test sensor combinations and system startup in the hardware bring-up plan.

## 4. Sensor restarts with stale configuration
- **Issue:** After sensor reset or suspend/resume, critical range, rate, or interrupt registers no longer match the application's configured values.
- **Debug:** Compare registers, firmware state, reset reason, and reinitialization flags.
- **Cause:** Sensor state is only partly reconfigured or reset-domain/config cache differs.
- **Fix:** Reinitialize from canonical settings after every reset/resume and verify critical registers.
- **Prevent:** Store a sensor setup checksum and validate it during health checks.

## 5. Sensor recovers to unknown state after bus or power fault
- **Issue:** A transient bus/reset/power event leaves the sensor enabled but internally wrong.
- **Debug:** Capture reset/power/ready, ID register, setup checksum, bus status, and first valid sample after the event.
- **Cause:** Recovery only retries the bus or data poll without resetting/revalidating sensor configuration; actual part remains held is the separate hardware branch.
- **Fix:** Reset/release the sensor, wait for the documented ready point, reapply configuration, and reject data until ID/setup/valid status checks pass.
- **Prevent:** Inject bus, reset, and power-fault recovery and require a complete setup checksum before sampling.

## 6. Sensor configuration changes only during manufacturing fixture or board revision variants
- **Issue:** One board revision or fixture supplies the wrong address, supply, enable, or strap value, but firmware reports a healthy device.
- **Debug:** Compare board ID/revision, address pins/strap, enable rail, probe name, fixture data, and actual I/O or register setup.
- **Cause:** Firmware assumes one sensor variant/address/pinmux or fixture wiring differs from the production schematic.
- **Fix:** Add board/variant detection and validate sensor identity and required configuration for that exact hardware profile.
- **Prevent:** Use variant-aware bring-up and fixture tests and reject missing or conflicting sensor identity before calibration.

## 7. Sensor initializes but first valid sample occurs only after a load or clock settling interval
- **Issue:** Startup completes and the first sample is stale or noisy before a later sample becomes valid, creating false alarms.
- **Debug:** Timestamp enable, reset, clock/supply settling, first conversion, and sample validity/status across cold/warm boot and wake.
- **Cause:** Firmware starts sampling before sensor settling, supply stability, PLL lock, or internal self-calibration completes.
- **Fix:** Insert the device-defined settling/calibration interval or gate samples on status and stable supply/clock readiness.
- **Prevent:** Test cold/warm starts, resume, and worst supply/temperature load while verifying first-sample validity.

## 8. Sensor ID is valid but measurements use the wrong units or scale
- **Issue:** Initialization and identity checks pass, yet reported temperature, pressure, or motion differs by a consistent scale or offset.
- **Debug:** Compare raw registers, signedness, bit shifts, sensitivity/scale settings, and conversion formulas with the exact sensor datasheet and configured range.
- **Cause:** The driver uses coefficients for a different variant or range, interprets signed fields as unsigned, or applies conversion twice.
- **Fix:** Select the correct variant and range-specific conversion, preserve signed raw values, and validate units at the interface boundary.
- **Prevent:** Test raw-to-physical conversions with datasheet vectors and known references for every sensor variant and measurement range.

## 9. Sensor interrupt remains asserted and floods the CPU
- **Issue:** Data-ready, threshold, or motion interrupts retrigger continuously or prevent the device from sleeping.
- **Debug:** Read the sensor's interrupt source and latch configuration, observe the pin level, and verify whether reading data or writing a status register clears the condition.
- **Cause:** Latched status is not acknowledged, interrupt polarity/level is misconfigured, or the programmed threshold is continuously true.
- **Fix:** Clear the documented source, configure edge/level and latch behavior consistently, and choose a threshold with appropriate hysteresis.
- **Prevent:** Test interrupt assertion and deassertion for normal, threshold, and fault cases while confirming the line returns inactive.

## 10. Sensor bus works at startup but fails after repeated reads
- **Issue:** Initial register access succeeds, then the sensor stops responding or returns repeated data after many transactions.
- **Debug:** Track transaction count, bus errors, device status, FIFO/data-ready state, and whether the driver observes required inter-read or conversion timing.
- **Cause:** A status/data register has read-to-clear or FIFO semantics, the host outruns conversion, or repeated-start/address behavior differs from the device protocol.
- **Fix:** Follow the register side effects and conversion cadence, drain FIFO data correctly, and recover the bus/device through a bounded reset path.
- **Prevent:** Soak-test repeated reads at minimum and maximum rates and verify sequence counters, data-ready behavior, and error recovery.
