# Noise And Calibration

## 1. Sensor reading drifts over time
- **Issue:** A fixed physical input produces a baseline or scale that shifts during warm-up, over time, or across temperature changes.
- **Debug:** Log temperature, supply, warm-up, reference, and baseline at fixed conditions.
- **Cause:** Temperature, aging, reference drift, settling, or calibration state is shifting the reading.
- **Fix:** Add temperature/reference compensation, enforce warm-up, and recalculate or restore calibration.
- **Prevent:** Characterize drift and age calibration data by validated interval.

## 2. Calibration makes one point better and another worse
- **Issue:** A two-point gain/offset correction improves one part of the range but leaves other measured points outside accuracy limits.
- **Debug:** Measure at several points across the range and compare raw and compensated values.
- **Cause:** Nonlinear sensor, wrong model, saturation, or endpoints outside operating range are invalid for a one-slope correction.
- **Fix:** Use a supported nonlinear model/table and calibrate inside the required range.
- **Prevent:** Validate at distributed points and reject untrustworthy calibration data.

## 3. Noise changes with cable or load
- **Issue:** Reading worsens when harness length or actuator state changes.
- **Debug:** Scope input, reference, ground, return current, and cable shield while switching loads.
- **Cause:** Ground loops, cable coupling, impedance, or shared return noise is contaminating the measurement.
- **Fix:** Improve grounding/shielding, separate returns, buffer or filter input, and shorten high-impedance wiring.
- **Prevent:** Specify cable, impedance, and load isolation in the hardware design.

## 4. Calibration is lost after update or reboot
- **Issue:** After reboot or firmware update, the sensor falls back to factory coefficients or loads missing, stale, or invalid calibration data.
- **Debug:** Read calibration presence, partition, checksum, migration, and effective in-memory values.
- **Cause:** Retention, schema, path, or write policy does not persist/restore calibration.
- **Fix:** Store in validated protected data and apply it during one controlled startup stage.
- **Prevent:** Test calibration through update, reboot, power loss, and factory reset.

## 5. Compensation changes with sensor or board revision
- **Issue:** One production revision passes but another shifts at the same physical input.
- **Debug:** Record board/sensor revision, coefficients, reference, offset, gain, and raw counts at known points.
- **Cause:** Sensor part, divider/reference, or coefficient model differs from the calibration identity.
- **Fix:** Bind calibration and compensation to verified hardware/sensor identity and use a supported coefficient migration if revision models differ.
- **Prevent:** Qualify each revision and reject missing or mismatched calibration identity before activation.

## 6. Repeated calibration works less well after aging or field repair
- **Issue:** A valid calibration passes initially but accuracy deteriorates after burn-in, thermal cycling, or sensor/module replacement.
- **Debug:** Compare pre/post calibration residuals, aged device temperature, module identity, and reference traceability over the service cycle.
- **Cause:** Calibration is not repeated per aging/repair unit or the compensation model does not include drift, hysteresis, or changed components.
- **Fix:** Establish calibration validity windows and use reference-traceable recalibration or compensated aging models when supported.
- **Prevent:** Add aging, thermal-cycle, module-replacement, and recalibration regression limits to qualification.

## 7. Moving cable or enclosure changes noise only at particular frequencies
- **Issue:** Sensor noise or threshold errors appear with cables attached or the enclosure closed, then vary with cable movement or fan speed.
- **Debug:** Use FFT/long-record analysis while moving cable, opening enclosure, switching loads, and varying fan or PWM activity.
- **Cause:** Cable/ground coupling, switching supply harmonics, shielding, or mechanical vibration injects narrowband or impulsive noise.
- **Fix:** Improve grounding/shield termination, route analog and digital paths separately, and add input filtering only for the identified band.
- **Prevent:** Qualify with production cables, enclosure, load switching, fan/PWM modes, and vibration profiles.

## 8. Calibration coefficients are applied in the wrong order or units
- **Issue:** Raw measurements are plausible but compensated values are consistently far off, especially after changing firmware or sensor range.
- **Debug:** Log raw code, coefficient version, intermediate calculation, units, rounding, and final value; compare each step with a hand-calculated reference vector.
- **Cause:** Gain/offset order, fixed-point scaling, signedness, or unit conversion differs from the calibration format or sensor datasheet.
- **Fix:** Define coefficient units and calculation order explicitly, use sufficient intermediate precision, and validate before narrowing or rounding the result.
- **Prevent:** Keep versioned calibration vectors with expected intermediate values and run them across all supported compiler/build configurations.

## 9. Calibration appears valid but belongs to a different physical sensor
- **Issue:** A board passes calibration checksums but measurements are biased after sensor replacement, rework, or module swap.
- **Debug:** Compare sensor serial/lot identity, calibration record identity, board revision, coefficient timestamp, and raw response at known reference points.
- **Cause:** Calibration is keyed only to the board or product and is reused for a replaced sensor whose offset, gain, or drift differs.
- **Fix:** Bind calibration to the replaceable sensor or module identity and require recalibration or approved coefficient migration when identity changes.
- **Prevent:** Test module replacement and record calibration lineage in manufacturing and service workflows.

## 10. Filtering reduces noise but also hides real events
- **Issue:** Displayed readings look stable, but threshold alarms trigger late or fail to detect short valid events.
- **Debug:** Compare raw and filtered signals with a known transient and measure filter delay, cutoff, sample rate, and threshold-crossing time.
- **Cause:** Averaging or low-pass filtering was selected only for smoothness and adds more latency or attenuation than the event-detection requirement allows.
- **Fix:** Choose filtering from the signal bandwidth and event response budget, retain raw samples for critical detection, and use separate display and safety paths where needed.
- **Prevent:** Test noise rejection and detection latency with representative short pulses, steps, and interference across the operating range.
