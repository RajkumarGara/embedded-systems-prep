# Signal Integrity

## 1. Digital edge is noisy or double sampled
- **Issue:** Logic level glitches, false interrupts, or setup/hold errors appear.
- **Debug:** Scope the source and receiver; inspect rise/fall, overshoot, ringing, reflection, ground bounce, and terminations.
- **Cause:** Reflection, crosstalk, ground impedance, or insufficient slew/termination margin is corrupting transitions.
- **Fix:** Terminate or damp source/load, improve routing/ground return, reduce slew where valid, and add filtering if appropriate.
- **Prevent:** Perform SI margin tests and preserve routing/termination rules.

## 2. Differential pair is skewed or distorted
- **Issue:** Eye/jitter or receiver BER fails while DC levels look correct.
- **Debug:** Measure P/N differential mode, skew, common mode, impedance, and equalization/link status.
- **Cause:** Length mismatch, connector/cable loss, impedance discontinuity, or EMI is degrading the pair.
- **Fix:** Match routing length/impedance, repair connector/cable, and tune equalization/pre-emphasis if supported.
- **Prevent:** Check differential impedance, skew, and eye margin in PCB validation.

## 3. High-speed signal crosses a split or slot
- **Issue:** Radiated noise or link loss occurs near plane breaks or connectors.
- **Debug:** Scope source/receiver and near the discontinuity; inspect return path and spectrum.
- **Cause:** Return current detours across a plane split, slot, or connector gap, adding impedance and EMI.
- **Fix:** Route across continuous reference planes or add stitching/return structures.
- **Prevent:** Review reference continuity in layout and run EMI/link margin tests.

## 4. Suspect grounding makes thresholds drift
- **Issue:** Logic threshold or analog offset changes with load or cable state.
- **Debug:** Measure ground shift and reference/signal together under worst-case switching.
- **Cause:** Ground impedance or shared current return is modulating reference levels.
- **Fix:** Separate noisy and sensitive returns, improve plane/trace, and sense at the correct local reference.
- **Prevent:** Reserve ground/return budgets in schematics and layout review.

## 5. EMI or jitter appears only at a connector or cable state
- **Issue:** A link, threshold, or clock margin fails only with an attached cable, enclosure, or connector motion.
- **Debug:** Capture source/destination waveform and spectrum while cable or connector is moved; measure shield/ground and ESD path continuity.
- **Cause:** Connector/cable discontinuity or shield/ground bonding introduces reflection/EMI; an internally marginal eye remains a separate silicon/layout branch.
- **Fix:** Repair connector/cable, bond shield/ground at the approved point, add filtering/termination, and secure strain without changing impedance.
- **Prevent:** Run cable-movement, touch, enclosure, and spectrum qualification on production assemblies.

## 6. Margin fails only after fixture or enclosure assembly, despite naked-board eye/logic tests
- **Issue:** The interface passes on a bench board or fixture but fails after shield, enclosure, connector, or product assembly.
- **Debug:** Measure eye/logic margin, impedance, and EMI with and without each final assembly item and with mechanical motion.
- **Cause:** Ground/shield path, connector transition, cable routing, or enclosure resonance changes termination and return currents.
- **Fix:** Rework return/shield and connector routing, add termination/protection, and preserve controlled impedance through the assembly.
- **Prevent:** Qualify final enclosure, cable, connector, and ground configuration rather than only the naked PCB.

## 7. Random errors follow adjacent subsystem switching rather than continuous traffic rate
- **Issue:** A stable link passes at constant load but errors appear when motors, radios, clocks, or switching regulators change state.
- **Debug:** Capture the link and adjacent subsystem events with scope/logic timing and correlate errors to switching edges or inrush.
- **Cause:** Ground bounce, supply droop, coupled switching noise, or timing-cross-domain interference exceeds the link margin.
- **Fix:** Increase supply and ground margin, isolate noisy domains, adjust shielding/route/clock timing, or add link retries with bounded latency.
- **Prevent:** Stress link receive/transmit together with every adjacent switching load and worst supply/temperature profile.
