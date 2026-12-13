# Environmental Faults

## 1. Failure changes only with temperature
- **Issue:** Tests pass near room temperature and fail at hot/cold limits.
- **Debug:** Log temperature and voltage with the first fault; repeat with controlled soak and current load.
- **Cause:** Component drift, oscillator tolerance, solder joint, or thermal derating is crossing a margin.
- **Fix:** Replace or correct the out-of-range component, improve thermal path, and derate thresholds.
- **Prevent:** Run thermal cycling and worst-case bias testing before release.

## 2. Humidity or contamination causes intermittent operation
- **Issue:** Leakage, corrosion, or random logic faults appear after humid exposure.
- **Debug:** Inspect cleanliness, coatings, connectors, leakage paths, and insulation resistance under humidity.
- **Cause:** Dendrites, flux residue, condensation, or contamination create unintended paths.
- **Fix:** Clean to an approved process, restore coating/conformal protection, and isolate or replace damaged parts.
- **Prevent:** Control assembly cleanliness and qualify coatings under humidity, condensation, and contamination exposure.

## 3. Vibration loosens or damages operation
- **Issue:** Intermittent contacts or cracks correlate with motion or impact.
- **Debug:** Tap or vibrate with continuity, rail, and sensor traces recorded; inspect solder and mechanical fixation.
- **Cause:** Connector retention, component solder, cable strain, or PCB support is inadequate.
- **Fix:** Reflow/repair joints, add strain relief and fasteners, and improve PCB support.
- **Prevent:** Run vibration and shock qualification on the production assembly.

## 4. Ingress or condensation causes board damage
- **Issue:** Corrosion, shorts, or reset occurs after exposure to dust or moisture.
- **Debug:** Inspect seals, vents, connector gaskets, coating, and corrosion location.
- **Cause:** Ingress protection or condensation management is failing in the enclosure or cable routing.
- **Fix:** Repair seals, drain/vent safely, clean and recoat if specified, and replace damaged connectors.
- **Prevent:** Validate enclosure IP rating and condensation paths in environmental testing.

## 5. Failure follows altitude or pressure changes
- **Issue:** Insulation leakage, pressure, or cooling behavior changes in a different environment.
- **Debug:** Record altitude/pressure, temperature, humidity, rail, and the first fault; inspect seals and vented conductors.
- **Cause:** Reduced air insulation, fan/cooling change, or sealed-enclosure pressure is crossing a margin not visible at room conditions.
- **Fix:** Derate creepage/clearance or cooling, add sealed or pressure-rated components, and size vent/pressure relief safely.
- **Prevent:** Qualify the complete enclosure and component set across the specified altitude/pressure range.

## 6. Dust or salt contamination creates intermittent faults not seen in clean humidity tests
- **Issue:** Field units show leakage, corrosion, or resets after exposure to dust, salt spray, or polluted air.
- **Debug:** Inspect resistance/insulation leakage at connectors and high-impedance nets and correlate defects with contamination location.
- **Cause:** Deposits bridge creepage paths or salts absorb moisture and lower insulation resistance after ordinary humidity exposure.
- **Fix:** Clean and conformally coat/reseal as appropriate, improve creepage/clearance, and replace contaminated connectors or boards.
- **Prevent:** Add pollution and salt/dust exposure qualification plus post-exposure insulation and functional tests.

## 7. Thermal cycling opens an assembly joint or connector without a vibration event
- **Issue:** Intermittent reset or data corruption follows hot/cold cycling and disappears after the assembly warms or is reseated.
- **Debug:** Thermal-cycle the fixture and probe continuity, connector retention, solder joints, and high-speed margin while cycling temperature.
- **Cause:** Differential expansion, cold solder, cracked via/barrel, or connector fatigue opens or marginalizes the connection.
- **Fix:** Repair/reflow or replace the defective assembly and correct material, strain-relief, or solder design margins.
- **Prevent:** Use combined thermal-cycle and vibration qualification with continuity or in-circuit diagnostics.

## 8. ESD or nearby switching equipment causes resets or corrupted data
- **Issue:** The device resets or reports communication faults during contact discharge, cable handling, or operation near motors and switching loads.
- **Debug:** Correlate fault time with external discharge or switching events, capture reset and error counters, and inspect current return paths and protection-device placement.
- **Cause:** Transient energy couples through exposed I/O, enclosure seams, or cable shields and exceeds the board's protection or grounding margin.
- **Fix:** Improve the discharge path and connector/enclosure bonding, place correctly rated protection at the interface, and filter only after identifying the coupled path.
- **Prevent:** Perform applicable ESD and transient-immunity tests on the final enclosure with all production cables attached.

## 9. Condensation creates a temporary fault that disappears after drying
- **Issue:** A device fails after cold storage or rapid temperature change, then recovers without repair once it warms or dries.
- **Debug:** Log internal dew point and humidity, inspect high-impedance nets and connectors immediately after exposure, and reproduce with the specified temperature transition.
- **Cause:** Moisture condenses on surfaces or inside the enclosure and creates leakage paths before the assembly reaches ambient equilibrium.
- **Fix:** Improve sealing, drainage, conformal protection, or controlled ventilation while avoiding trapped moisture and preserving safe pressure equalization.
- **Prevent:** Test temperature transitions with humidity present and confirm internal surfaces remain above the dew point or recover within the allowed time.

## 10. Environmental failures cluster by installation site rather than product revision
- **Issue:** Multiple units fail only at one location or installation despite passing factory and laboratory qualification.
- **Debug:** Compare site temperature, vibration, supply quality, grounding, cable routing, nearby transmitters, and failure timing with a control installation.
- **Cause:** A site-specific external stressor such as conducted noise, poor grounding, airflow restriction, or mounting resonance is outside the tested environment.
- **Fix:** Correct the installation or add a validated filter, mount, grounding, or thermal change based on measured evidence.
- **Prevent:** Include representative site surveys and worst-case installation configurations in deployment qualification and field monitoring.
