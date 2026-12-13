# Battery And Charging

## 1. Charging never starts or stops immediately
- **Issue:** Charger reports absent battery or complete without replenishing charge.
- **Debug:** Measure adapter, battery, charge-enable, thermistor, connector voltage/current, and charger status registers.
- **Cause:** Missing input/current capability or thermistor/presence fault branches to protection; wrong power-path state branches to firmware/configuration.
- **Fix:** Restore a rated input and valid power-path state, correct charge-enable/register settings, and repair detection or thermistor wiring.
- **Prevent:** Log charger state transitions and reject startup unless input, battery, and temperature prerequisites pass.

## 2. Charge current is far below target
- **Issue:** Charging is slow or remains in a low-current mode for normal temperature and voltage.
- **Debug:** Record input voltage/current, battery voltage, temperature, charger mode, and register limit over time.
- **Cause:** Adapter/cable limit or thermal throttle branches to external/power; wrong current register or negotiation branch points to firmware.
- **Fix:** Use a verified source/cable, correct registers and thermal derating, improve heat removal, and enforce advertised charger status.
- **Prevent:** Characterize current over input voltage, temperature, and cable variants; make cable and thermal limits explicit.

## 3. Fuel gauge reports empty or full incorrectly
- **Issue:** Gauge percentage or voltage thresholds disagree with rested battery voltage.
- **Debug:** Rest the battery, then compare open-circuit voltage, temperature, current, impedance, and gauge counters.
- **Cause:** Noisy voltage/current sensing or stale capacity/impedance model shifts estimates; wrong chemistry limits are a separate configuration branch.
- **Fix:** Calibrate current/voltage channels, apply the correct chemistry model, and relearn only through an approved capacity procedure.
- **Prevent:** Age and temperature-characterize the gauge; run update/reboot/power-loss tests against a calibrated load profile.

## 4. Device resets during charging or high burst load
- **Issue:** Brownout or restart occurs when charge current rises or radio/load starts.
- **Debug:** Scope battery and rail at the source and load while charging with a step load; correlate UVLO/reset and charger flags.
- **Cause:** Source droop, battery/connector impedance, or undersized load sharing creates a hardware voltage branch; power-path timing creates a software branch.
- **Fix:** Increase input/battery margin, reduce transient load or stagger startup, improve connector/bus impedance, and sequence load sharing safely.
- **Prevent:** Run worst-case charge plus load tests across battery age and temperature and enforce reset margin on the design.

## 5. Battery charges at the wrong voltage or stops early
- **Issue:** Pack voltage saturates below or above the intended full-charge point.
- **Debug:** Measure cell/pack voltage, current taper, charger setting, NTC temperature, and cell balancing state.
- **Cause:** Incorrect battery type, divider/cell count, NTC scaling, or balancing window is software/calibration; pack loss or regulator drift is hardware.
- **Fix:** Correct chemistry/cell-count configuration and sensor calibration, repair the balancing or sensing path, and verify charger voltage at the pack terminals.
- **Prevent:** Lock a supported battery list and validate charge endpoint, taper, and temperature limits in factory test.

## 6. Charging mode changes unexpectedly across temperature
- **Issue:** Charger throttles or faults at a valid-looking ambient temperature.
- **Debug:** Log NTC resistance/ADC and ambient/battery temperatures against thermal time; compare JEITA thresholds and hysteresis.
- **Cause:** Sensor placement/resistance scaling or threshold hysteresis is wrong; actual battery temperature lag is a placement branch.
- **Fix:** Calibrate NTC encoding and threshold units, move sensing if necessary, and add hysteresis/time filtering without masking real faults.
- **Prevent:** Characterize NTC and threshold behavior across temperature and battery heat-up/ramp conditions.

## 7. Charging recovery retries leave the battery or fuel gauge inconsistent
- **Issue:** After charge fault recovery or hot-plug, voltage, status, and reported charge state disagree until a long reboot or reconnect.
- **Debug:** Log charger state machine, fault bits, battery voltage/current, NTC data, and gauge counters across unplug/plug and fault-clear cycles.
- **Cause:** Charger reinitialization, gauge SOC, and fuel-integrator state are restored separately, or stale fault state is not cleared.
- **Fix:** Reconcile status after re-enable, reset or reload the gauge only in a documented recovery path, and require stable voltage before resuming full charge.
- **Prevent:** Test hot-plug, brownout, fault-clear, and repeated charge start/stop sequences from all operating states.

## 8. Battery percentage drops sharply when a load turns on
- **Issue:** State of charge appears healthy at rest but falls rapidly under a burst load and may recover when the load stops.
- **Debug:** Record pack voltage, current, temperature, and gauge state at the battery terminals during the load step; compare instantaneous voltage sag with rested voltage and the gauge's impedance estimate.
- **Cause:** A high-resistance or aged cell, weak connector, or inaccurate impedance model exaggerates load-related voltage sag and causes an early low-battery estimate.
- **Fix:** Repair the current path or replace an out-of-spec battery, then recalibrate the gauge using the approved chemistry and capacity procedure rather than masking the sag with a lower cutoff.
- **Prevent:** Test end-of-life battery impedance at temperature and verify both load-step voltage and reported state of charge against a controlled profile.

## 9. Battery temperature reading does not match the cell during charging
- **Issue:** Charging throttles too early or continues when the battery is already outside its allowed temperature range.
- **Debug:** Compare the thermistor reading with a calibrated probe attached to the cell through charge and discharge cycles; inspect sensor placement, ADC conversion, and thermal lag.
- **Cause:** The thermistor is poorly coupled to the cell, its resistance table or wiring is wrong, or charger decisions use enclosure temperature instead of cell temperature.
- **Fix:** Correct thermistor placement and conversion, validate open/short detection, and inhibit charging when the cell temperature cannot be trusted.
- **Prevent:** Verify charge limits with a calibrated cell-temperature reference during cold start, self-heating, and high-current operation.

## 10. Battery never reaches full charge despite a stable adapter
- **Issue:** The charger remains in precharge or constant-current mode, or terminates early, even though input power is sufficient.
- **Debug:** Trend cell voltage, charge current, termination current, timer, temperature, and charger state bits until termination; compare measurements at the cell and charger sense pins.
- **Cause:** A weak cell, voltage-sense drop, incorrect termination setting, safety timer, or balancing activity is preventing the expected transition to charge-complete.
- **Fix:** Identify whether the limiting condition is cell health, sense wiring, configuration, or balancing, then correct that condition and confirm the charger follows the documented termination criteria.
- **Prevent:** Factory-test charge completion and safety-timer behavior using known-good and fault-injected battery packs.
