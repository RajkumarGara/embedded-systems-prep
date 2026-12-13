# Power Failures

## 1. Whole board loses power unexpectedly
- **Issue:** Reset, disconnect, or brownout occurs with no load change.
- **Debug:** Scope input and reset across the event; inspect fuse, switch, regulator, source, and reset reason.
- **Cause:** Source capacity, connector/fuse, converter fault, or reset threshold is dropping the supply.
- **Fix:** Correct source/wiring/protection and add sufficient transient/hold-up margin.
- **Prevent:** Test startup, peak load, and connector/source drop across temperature.

## 2. Rail is enabled but never reaches voltage
- **Issue:** Output stays low or oscillates around startup threshold.
- **Debug:** Measure enable, feedback, inductor, phase, input, and load startup conditions.
- **Cause:** Enable sequence, feedback, short/load, or converter soft-start is preventing regulation.
- **Fix:** Correct sequence/feedback and remove excessive load; verify inductor and switching loop.
- **Prevent:** Document rail startup dependencies and include enable/rail checks in self-test.

## 3. Only a subsystem loses power
- **Issue:** One block resets or disappears while other rails remain stable.
- **Debug:** Scope the subsystem rail, enable, reset, and load; inspect switch/fuse and shared ground.
- **Cause:** Switch/rail overcurrent, enable, protection, or local regulator fault is shutting the block down.
- **Fix:** Replace/fix component, adjust current limit, and sequence loads so startup does not trip protection.
- **Prevent:** Log local rail fault and test peak/subsystem startup combinations.

## 4. Power returns to stale state
- **Issue:** Peripherals or data persist incorrectly after input loss.
- **Debug:** Check reset domains, backup/RAM retention, reset flags, and rail ramp/down timing.
- **Cause:** Retention domain or reset sequencing keeps invalid state across power loss.
- **Fix:** Invalidate stale state, reset dependent peripherals, and require valid supply before initialization.
- **Prevent:** Define power-loss invariants and test cold/warm/reset sequences.

## 5. Converter restarts with repeated inrush or hiccup
- **Issue:** Rail toggles on/off during startup or a large load step.
- **Debug:** Scope input, enable, output, PGOOD, switch node, and load current across one hiccup cycle.
- **Cause:** Inrush/overload trips protection or soft-start has insufficient hold-up; supply/source limit is an independent branch.
- **Fix:** Stage inrush with controlled enable/load, reduce startup capacitance or add soft-start/hold-up, and set protection above measured legitimate peak only with margin.
- **Prevent:** Test startup from cold and maximum cable/source impedance with worst-case connected loads.

## 6. Fuse or protection opens without an apparent short
- **Issue:** Repeated reset removes or opens a fuse/switch under normal operation.
- **Debug:** Log trip current/time, rail voltage, load sequence, and temperature; inspect connector and shorted wires with power isolated.
- **Cause:** Peak/inrush exceeds protection curve or cable/contact resistance raises local heat; a real short is distinguished by low resistance or stable low rail.
- **Fix:** Select protection for peak and start duration, slow or stagger startup, repair resistance hotspots, and isolate the real short before reapplication.
- **Prevent:** Characterize peak current/inrush and trip margin across temperature and assembly variation.

## 7. Power loss causes unsafe actuator or output state
- **Issue:** Load energizes or remains active during brownout, disconnect, or resume.
- **Debug:** Record rail ramps, output enable, reset, PGOOD, watchdog, and load state through power loss and return.
- **Cause:** Output-enable or reset domain remains high/retained while the control rail changes, or state data survives a failed supply event.
- **Fix:** Default outputs to deenergized hardware state, hold/disable with PGOOD/reset, discharge or bleed unsafe nodes, and validate state before re-enable.
- **Prevent:** Perform a fail-safe transition test for every rail/connector/reset loss and return sequence.
