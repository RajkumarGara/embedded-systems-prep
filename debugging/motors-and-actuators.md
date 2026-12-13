# Motors And Actuators

## 1. Motor stalls or reverses unexpectedly
- **Issue:** Commanded motion does not occur or direction changes.
- **Debug:** Measure supply, phase/wire voltage, hall/encoder, current, temperature, and command polarity.
- **Cause:** Mechanical load, driver fault, wiring/phasing, sensor, or command polarity is invalid.
- **Fix:** Correct wiring and phase, remove mechanical binding, set current limits, and validate feedback.
- **Prevent:** Add stall/current/temperature monitoring and safe stop behavior.

## 2. Motor oscillates around target position
- **Issue:** Position or speed dither grows or never settles.
- **Debug:** Log command, position/velocity, PID terms, timing, backlash, and load.
- **Cause:** Gain, feedback scale/delay, mechanical resonance, or control rate is unstable.
- **Fix:** Retune, lower bandwidth, add filtering or feed-forward, and correct feedback scale.
- **Prevent:** Characterize load and resonance; store and verify tuning by actuator variant.

## 3. Actuator is hot or current trips
- **Issue:** Overcurrent, thermal, or supply faults occur under load.
- **Debug:** Record phase current, duty, voltage, temperature, stall, and fault status.
- **Cause:** Mechanical binding, low voltage, wrong winding/gear, or insufficient cooling is overloading the driver.
- **Fix:** Remove binding, derate or resize, improve cooling, and set safe current/temperature limits.
- **Prevent:** Test stall, start, and temperature limits across supply and load ranges.

## 4. Encoder or position feedback is wrong
- **Issue:** Position jumps, reverses, or drifts.
- **Debug:** Scope A/B/index or read absolute position, supply, ground, count, and direction.
- **Cause:** Noise, missed edges, index alignment, polarity, or mechanical backlash is corrupting feedback.
- **Fix:** Improve filtering/shielding, align index, invert as needed, and calibrate counts per revolution.
- **Prevent:** Add plausibility and sequence checks and production-test feedback endpoints.

## 5. Actuator only fails at the mechanical end stop or a new load
- **Issue:** Motion stalls, contacts collide, or position saturates only at one range or product load.
- **Debug:** Record command, position, velocity, current, limit switch/encoder, and mechanical force while approaching the endpoint.
- **Cause:** Limit calibration, backlash, gear geometry, or load-dependent friction exceeds the assumed range; control gain can worsen oscillation.
- **Fix:** Set calibrated software/end-stop limits, add motion de-rate near the endpoint, and tune gains for the actual load and backlash.
- **Prevent:** Run end-stop, load, and polarity tests across temperature and mechanical wear.

## 6. Motor current or temperature rises only during direction reversals or acceleration bursts
- **Issue:** Continuous operation passes but reversing or fast acceleration trips overcurrent or thermal shutdown.
- **Debug:** Log commanded trajectory, speed/position, rail voltage, phase current, temperature, and protection events in synchronized traces.
- **Cause:** Excessive acceleration, low supply margin, phase timing, or braking/regen energy exceeds the drive or protection limits.
- **Fix:** Tune acceleration/current limits and braking/energy handling and increase supply or drive margin for the maximum burst profile.
- **Prevent:** Qualify full trajectory and repeated reversal cycles across temperature and supply conditions.

## 7. Intermittent feedback loss makes the actuator home or reverse incorrectly
- **Issue:** Encoder or limit status occasionally disappears and the actuator moves to a wrong position or keeps retrying.
- **Debug:** Capture feedback raw edges/state, cable/wiring resistance, power sequence, EMI events, and reset reason during failures.
- **Cause:** Connector/cable discontinuity, supply glitch, noise, or missing pull/termination corrupts encoder or limit signals.
- **Fix:** Add robust filtering/state validation, use defined fail-safe motion limits, and repair or shield the feedback path.
- **Prevent:** Run feedback-disconnect/reconnect and cable-movement tests with motion emergency-stop checks.
