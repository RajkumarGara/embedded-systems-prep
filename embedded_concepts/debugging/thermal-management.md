# Thermal Management

## 1. Device trips or throttles unexpectedly
- **Issue:** Temperature shutdown or clock/power reduction occurs in normal use.
- **Debug:** Log die/ambient temperature, load, airflow, fault threshold, and first shutdown time.
- **Cause:** Heat source, airflow, thermal path, or threshold budget is outside design limits.
- **Fix:** Reduce load, improve cooling/heatsink/contact, and adjust workload or threshold only with validated margin.
- **Prevent:** Run worst-case thermal soak and monitor temperature/load telemetry.

## 2. Sensor reports temperature but board differs
- **Issue:** One location indicates safe while another burns or faults.
- **Debug:** Measure locations with a thermal camera/probe and correlate heat source/load.
- **Cause:** Sensor placement or thermal lag does not represent the critical component.
- **Fix:** Move or add sensors and model the critical zone; rate-limit or guard the real risk.
- **Prevent:** Calibrate placement against thermal characterization.

## 3. Thermal behavior changes after enclosure/revision
- **Issue:** Same board passes bare but fails in production enclosure or one revision.
- **Debug:** Compare airflow, enclosure, thermal interface, board orientation, and revision parts.
- **Cause:** Mechanical/variant thermal resistance or airflow change altered heat removal.
- **Fix:** Improve interface, add vent/heat spreader, or derate and verify revision-specific limits.
- **Prevent:** Qualify each enclosure and board revision under worst-case load.

## 4. Temperature threshold oscillates
- **Issue:** Device repeatedly warms, throttles, cools, and resumes.
- **Debug:** Log temperature, hysteresis, control state, and thermal time constant.
- **Cause:** Threshold/hysteresis or control loop is too fast for thermal lag.
- **Fix:** Add hysteresis/filtering and stage derating or fan control with a stable deadband.
- **Prevent:** Tune thermal control against the full thermal time constant.

## 5. A fan or cooling stage cycles but temperature keeps rising
- **Issue:** Cooling control runs yet die/heat source crosses shutdown or derates.
- **Debug:** Log fan/sensor state, airflow, temperatures, supply, PWM, and thermal resistance under the same load ramp.
- **Cause:** Fan/heat sink/interface/airflow capacity is insufficient or control reacts after critical thermal lag.
- **Fix:** Improve the thermal path/airflow/interface, pre-act on predicted load, and use staged derating while preserving shutdown margin.
- **Prevent:** Qualify cooling loop gain and airflow with final enclosure and worst-case heat ramp.

## 6. Thermal policy ignores a transient hotspot because sensors are sampled too slowly
- **Issue:** Average temperature is safe but a die, regulator, or motor hotspot faults or derates without a correlated sensor rise.
- **Debug:** Co-measure hotspot and board sensors during bursts and compare sampling, filtering, and event latency.
- **Cause:** Sensor placement or sample/low-pass filtering is too slow or distant to represent the fast transient heat source.
- **Fix:** Move/add a fast sensor near the hotspot, shorten control response, or derate known burst loads conservatively.
- **Prevent:** Qualify hotspot ramps and worst-duty bursts against sensor latency and thermal cutoff margins.

## 7. Cooling recovery never restores full performance after a thermal trip
- **Issue:** Temperature cools and the trip clears, but fan, clock, power, or output remains reduced until reset or manual restart.
- **Debug:** Log trip state, hysteresis, current sensor, cooling stage, clock/power limits, and recovery action across repeated trips.
- **Cause:** Independent controllers retain stale throttle state or hysteresis/recovery requirements are not satisfied after trip clearance.
- **Fix:** Implement one defined recovery sequence that clears all local derates only after sensors and load return to safe stable bands.
- **Prevent:** Test repeated thermal trips and recovery across every power/clock/performance mode.
