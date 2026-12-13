# PCB Bring-Up

## 1. Board has no rail or rail is wrong
- **Issue:** A required supply rail is missing, does not reach its target voltage, or falls outside tolerance when the board is powered.
- **Debug:** Inspect continuity, jumper/strap, enable, feedback, inductor/polarity, and input/output voltage safely.
- **Cause:** Short, wrong feedback divider, enable/power-sequence, or assembly defect prevents regulation.
- **Fix:** Remove or isolate fault, correct assembly/value, and then enable the rail in the required sequence.
- **Prevent:** Use a power-on checklist and pre-power checks for shorts and part orientation.

## 2. Part package or pinout is incorrect
- **Issue:** A peripheral or IC behaves unlike the schematic/programming model.
- **Debug:** Compare silkscreen/package, continuity, schematic pin, data sheet, and board markings.
- **Cause:** Wrong footprint, part variant, assembly position, or pinout mismatch is present.
- **Fix:** Remove or replace wrong part and repair/rework traces as needed; update the validated BOM/footprint.
- **Prevent:** Run package and pin-1/continuity verification before population and power-up.

## 3. Clock or reset is not reaching the target
- **Issue:** The target stays in reset, cannot be detected by the probe, or receives a clock whose frequency or amplitude is out of specification.
- **Debug:** Scope reset and clock at source and destination; check straps, enable, and oscillator bias.
- **Cause:** Loading, missing source/enable, pull state, or routing fault prevents the required signal.
- **Fix:** Repair routing/loading and set reset/strap/source correctly; delay startup until ready.
- **Prevent:** Record net-level clock/reset checks in bring-up and fixture test.

## 4. Board passes but one net is marginal
- **Issue:** The net usually works but intermittently violates logic thresholds or timing, especially at voltage, temperature, or load extremes.
- **Debug:** Scope and measure under temperature/voltage and compare net length/loading/connector resistance.
- **Cause:** Margin, crosstalk, termination, or assembly variation is not robust at the worst condition.
- **Fix:** Rework termination/loading/routing or adjust timing; replace suspect connector or solder joint.
- **Prevent:** Add margin characterization and a net-level production test for critical signals.

## 5. A known-good schematic board fails only after rework or assembly
- **Issue:** The same design passes some assemblies but fails with orientation, solder, or rework variation.
- **Debug:** Compare assembly photos, BOM/revision, X-ray/visual joints, continuity, and measured values for pass/fail units.
- **Cause:** Wrong part/lot, solder bridge, lifted pad, or rework damage varies physically while schematic intent remains valid.
- **Fix:** Rework only to approved process, replace suspect parts/joints, and update the BOM/assembly record if a verified compatibility change is needed.
- **Prevent:** Add AOI/X-ray/continuity and post-rework functional checks for critical nets and components.

## 6. Supply or reset fault appears only under connector, fixture, or cable connection
- **Issue:** A bare board is stable, but adding a harness, debug probe, or production fixture changes resets or rail levels.
- **Debug:** Measure rail/reset/pin currents and voltages with and without each external connection and under load switching.
- **Cause:** External pull, leakage, impedance, ground, or inrush exceeds the on-board reset or supply design margin.
- **Fix:** Correct termination/pulls, connector pin routing, ESD protection, decoupling, and external ground/return paths.
- **Prevent:** Bring-up every board with production harnesses and fixture variants and enforce rail/reset minimum margins.

## 7. First-pass board passes until reflash or production configuration is applied
- **Issue:** Empty or bench-programmed firmware works, but the programmed production board fails immediately after programming or reset.
- **Debug:** Compare device/option bytes, provisioning fields, security, clock, pinmux, and flash checksum before and after programming.
- **Cause:** Production programming enables a locked state, wrong fuse/option, mismatched part, or configuration that bench firmware does not exercise.
- **Fix:** Match board hardware and production configuration, then test option/fuse/identity changes in a documented recovery profile.
- **Prevent:** Include final production-image and provisioning injection in the first-article bring-up test matrix.

## 8. High-speed interface fails despite correct continuity
- **Issue:** A digital bus passes pin-to-pin continuity but produces errors at speed or only with a particular cable or peripheral.
- **Debug:** Probe at the receiver and inspect edge rate, ringing, skew, return path, impedance, and setup/hold margin while lowering speed to find the failure threshold.
- **Cause:** Routing, termination, stubs, connector geometry, or layer transitions violate signal-integrity margin even though the net is electrically connected.
- **Fix:** Correct routing/termination and return paths, reduce edge rate or data rate within requirements, and re-measure at the actual receiver pins.
- **Prevent:** Review critical-net constraints before layout and qualify high-speed links with production connectors and worst-case loading.

## 9. First power-on produces excessive current or heats a component
- **Issue:** Current limit engages or a component warms quickly when the board is powered for the first time.
- **Debug:** Remove power, inspect for shorts/orientation, then bring up rails with a current-limited source while measuring each rail and locating the first thermal rise.
- **Cause:** Assembly bridge, reversed component, wrong BOM value, unpopulated isolation, or an unintended power path is drawing current.
- **Fix:** Isolate the affected rail and correct the assembly or design fault before applying full power; never increase current limit to force a shorted board to run.
- **Prevent:** Use unpowered resistance/diode checks and staged current-limited rail bring-up for every first article and reworked assembly.

## 10. Board works on the bench but fails with the production harness or enclosure
- **Issue:** Bring-up passes with short probes and open air, but the assembled product resets, loses communication, or overheats.
- **Debug:** Reproduce with final harnesses, connectors, enclosure, grounding, and airflow; compare rail, reset, critical signal, and temperature at the assembled load.
- **Cause:** Bench setup hides cable impedance, connector drop, grounding/shielding, mechanical pressure, or restricted thermal paths.
- **Fix:** Correct the production interconnect or mechanical/thermal design and verify margin at the board and load rather than adapting firmware to bench-only conditions.
- **Prevent:** Make final enclosure and harness testing a required bring-up gate before design release.
