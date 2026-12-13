# PCB Bring-Up

## 1. Board has no rail or rail is wrong
- **Issue:** Supply regulator output is absent or outside specification.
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
- **Issue:** Device remains held, undetected, or has wrong frequency.
- **Debug:** Scope reset and clock at source and destination; check straps, enable, and oscillator bias.
- **Cause:** Loading, missing source/enable, pull state, or routing fault prevents the required signal.
- **Fix:** Repair routing/loading and set reset/strap/source correctly; delay startup until ready.
- **Prevent:** Record net-level clock/reset checks in bring-up and fixture test.

## 4. Board passes but one net is marginal
- **Issue:** Occasional threshold, timing, or communication failure occurs.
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
