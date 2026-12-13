# Noise And Calibration

## 1. Sensor reading drifts over time
- **Issue:** Baseline or scale changes without a physical change.
- **Debug:** Log temperature, supply, warm-up, reference, and baseline at fixed conditions.
- **Cause:** Temperature, aging, reference drift, settling, or calibration state is shifting the reading.
- **Fix:** Add temperature/reference compensation, enforce warm-up, and recalculate or restore calibration.
- **Prevent:** Characterize drift and age calibration data by validated interval.

## 2. Calibration makes one point better and another worse
- **Issue:** Nonlinear error remains after affine calibration.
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
- **Issue:** Sensor uses factory or invalid values after reset.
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
- **Issue:** Sensor noise or threshold errors appear with attached cables or while equipment is in a enclosure, then vary with movement or fan speed.
- **Debug:** Use FFT/long-record analysis while moving cable, opening enclosure, switching loads, and varying fan or PWM activity.
- **Cause:** Cable/ground coupling, switching supply harmonics, shielding, or mechanical vibration injects narrowband or impulsive noise.
- **Fix:** Improve grounding/shield termination, route analog and digital paths separately, and add input filtering only for the identified band.
- **Prevent:** Qualify with production cables, enclosure, load switching, fan/PWM modes, and vibration profiles.
