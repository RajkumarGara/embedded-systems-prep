# Power Rails

## 1. Rail ripple exceeds limit
- **Issue:** Sensitive analog or clock circuits fail while DC voltage appears correct.
- **Debug:** Scope ripple at source and load with bandwidth and load pattern controlled.
- **Cause:** Switching loop, decoupling, layout, or load transient is producing excessive AC content.
- **Fix:** Improve layout/filtering/decoupling and regulator compensation or slew as appropriate.
- **Prevent:** Set ripple limits at each rail and characterize peak load spectra.

## 2. Rail margin fails across temperature or voltage
- **Issue:** Device passes nominal supply but fails at a process corner.
- **Debug:** Run minimum/maximum input and temperature; log rail/load and component status.
- **Cause:** Reference/load regulation or component tolerance is outside operating margin.
- **Fix:** Resize source/filter/load or narrow allowed operating range and derate components.
- **Prevent:** Build rail margin tests into qualification and production sampling.

## 3. Ground shift separates signal from reference
- **Issue:** Voltage readings or digital thresholds differ at connector versus local IC.
- **Debug:** Measure ground potential and signal at both ends while peak current switches.
- **Cause:** Ground impedance/return path or split-ground/reconnect topology is introducing offset.
- **Fix:** Improve ground plane/return routing and sensing location; isolate or suppress switching return currents.
- **Prevent:** Review ground return and sensing layout before board release.

## 4. Rail startup fails in a combined sequence
- **Issue:** A device or regulator fails only when rails are enabled in combination, although each rail appears correct when tested by itself.
- **Debug:** Record rail ramp, enable, reset, and PGOOD timing under minimum and maximum load.
- **Cause:** Ordering, ramp rate, PGOOD, or load current violates converter/device sequencing constraints.
- **Fix:** Correct enable/PGOOD delays and sequence, and decouple or stagger loads.
- **Prevent:** Maintain a rail-sequence table and test first power-on and reset.

## 5. Rail passes DC test but saturates during transient load
- **Issue:** A short load pulse drops voltage or triggers a reset while steady-state current is acceptable.
- **Debug:** Scope output with di/dt matching the real load and trigger on minimum voltage; log regulator current limit and PGOOD.
- **Cause:** Output capacitance/ESR or regulator loop bandwidth is insufficient for the measured transient; layout return noise is a separate waveform branch.
- **Fix:** Add the smallest effective local capacitance/hold-up, tune compensation or regulator mode, and stage or slew the load if possible.
- **Prevent:** Characterize step-load transient margin and include the peak waveform in rail qualification.

## 6. Rail noise couples into a reference or clock
- **Issue:** ADC, PLL, or sensitive logic drifts or faults when another rail switches.
- **Debug:** Scope affected reference/signal and rail simultaneously in frequency and time domains, with all switching states isolated.
- **Cause:** Shared return impedance, insufficient filtering, or poor plane/decoupling couples noise; an unrelated clock-source fault is a separate branch.
- **Fix:** Separate returns where design permits, add local and targeted filtering, improve decoupling placement, and sequence noisy loads away from sensitive references.
- **Prevent:** Set rail-noise budgets at sensitive pins and regression-test at full load and fastest switching.

## 7. Rail sequencing passes power-on but fails reset or brownout recovery in a combined state
- **Issue:** A board boots with a normal cold reset but faults or leaves rails/POR states inconsistent after reset, update, or sleep recovery.
- **Debug:** Trace rail voltage, reset/enable sequencing, reset reason, and peripheral reset state for cold, warm, brownout, and wake sources.
- **Cause:** Sequencing assumes a full rail discharge or POR state that warm/reset recovery does not provide.
- **Fix:** Make sequencing independent of previous state, hold reset through rail validity, and reset affected peripherals explicitly after recovery.
- **Prevent:** Test cold/warm reset and reset-after-low-voltage matrix with scope traces and complete rail timing limits.

## 8. A regulator overheats or enters current limit below its nominal load rating
- **Issue:** Rail voltage collapses or the regulator shuts down after sustained operation, even though the average load appears within its current rating.
- **Debug:** Measure regulator temperature, input/output current, switching behavior, airflow, and board copper temperature over time; compare thermal derating and dissipation with the actual input/output voltage difference.
- **Cause:** Thermal dissipation, poor layout/thermal path, high ripple current, or peak load exceeds the regulator's usable limit under the installed conditions.
- **Fix:** Reduce dissipation or peak demand, improve thermal spreading and layout, or select a regulator with adequate derated capacity and verified stability.
- **Prevent:** Run thermal soak at maximum input voltage and load in the final enclosure and monitor junction-temperature margin.

## 9. Rail overshoots when a load is disconnected
- **Issue:** Removing a motor, radio, or other load causes a voltage spike that resets or damages downstream components.
- **Debug:** Capture the rail at the load and regulator during fast disconnect; inspect inductor current, output capacitance, reverse-current path, and regulator transient response.
- **Cause:** Stored energy and control-loop response drive the rail above its limit when load current suddenly falls, or the regulator cannot sink reverse current.
- **Fix:** Add a designed clamp or discharge path, tune the regulator response, and control load disconnect if safe; size protection for the measured energy.
- **Prevent:** Test worst-case load release and fault disconnect at maximum input and temperature with overshoot limits enforced.

## 10. A rail measures correctly at the regulator but is low at the load
- **Issue:** The regulator output is in tolerance, yet a distant IC or connector experiences undervoltage during operation.
- **Debug:** Measure both ends of the distribution path during peak current and map voltage drop across planes, vias, connectors, fuses, and return paths.
- **Cause:** Trace/connector resistance, current crowding, or shared return impedance consumes the load's voltage margin.
- **Fix:** Improve conductor and return-path sizing, move remote sensing where supported, or distribute power closer to the load while maintaining stability.
- **Prevent:** Verify voltage at the most remote load under peak current and include connector/contact aging in the margin budget.
