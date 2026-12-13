# Motors And Actuators

## 1. Motor stalls or reverses unexpectedly
- **Issue:** The motor fails to start, stops under load, or moves opposite to the commanded direction despite a valid control request.
- **Debug:** Measure supply, phase/wire voltage, hall/encoder, current, temperature, and command polarity.
- **Cause:** Mechanical load, driver fault, wiring/phasing, sensor, or command polarity is invalid.
- **Fix:** Correct wiring and phase, remove mechanical binding, set current limits, and validate feedback.
- **Prevent:** Add stall/current/temperature monitoring and safe stop behavior.

## 2. Motor oscillates around target position
- **Issue:** Position or speed repeatedly overshoots and reverses near its target instead of settling within the allowed tolerance.
- **Debug:** Log command, position/velocity, PID terms, timing, backlash, and load.
- **Cause:** Gain, feedback scale/delay, mechanical resonance, or control rate is unstable.
- **Fix:** Retune, lower bandwidth, add filtering or feed-forward, and correct feedback scale.
- **Prevent:** Characterize load and resonance; store and verify tuning by actuator variant.

## 3. Actuator is hot or current trips
- **Issue:** Motor current exceeds its limit or the driver overheats during motion, acceleration, or a sustained mechanical load.
- **Debug:** Record phase current, duty, voltage, temperature, stall, and fault status.
- **Cause:** Mechanical binding, low voltage, wrong winding/gear, or insufficient cooling is overloading the driver.
- **Fix:** Remove binding, derate or resize, improve cooling, and set safe current/temperature limits.
- **Prevent:** Test stall, start, and temperature limits across supply and load ranges.

## 4. Encoder or position feedback is wrong
- **Issue:** Reported position jumps, counts in the wrong direction, or drifts from the actuator's measured physical position.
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

## 8. Motor driver faults during deceleration or direction reversal
- **Issue:** Overvoltage, overcurrent, or reset occurs when the motor slows rapidly or reverses, although forward steady-state operation is stable.
- **Debug:** Capture DC-bus voltage, phase current, brake/chopper state, speed command, and fault flags through acceleration, deceleration, and reversal.
- **Cause:** Regenerative energy returns to a supply that cannot absorb it, or braking current exceeds the driver and power-path limits.
- **Fix:** Limit deceleration and reversal rate, provide a validated energy sink or braking path, and size the supply and protection for worst-case regeneration.
- **Prevent:** Test repeated reversals at maximum inertia and supply voltage while recording bus overvoltage and thermal margin.

## 9. Motor runs in the wrong direction or commutates roughly
- **Issue:** The motor spins backward, vibrates, or draws excess current after motor, sensor, or controller replacement.
- **Debug:** Compare phase wiring, Hall/encoder sequence, electrical angle, direction setting, and current waveform at low speed with a safe current limit.
- **Cause:** Phase order or feedback sequence does not match the controller's commutation assumptions, or direction inversion is applied twice.
- **Fix:** Correct phase/feedback mapping and electrical offset using the manufacturer's calibration procedure before raising current or speed.
- **Prevent:** Validate direction and phase sequence at low energy for every motor/controller combination and record the approved mapping.

## 10. Actuator produces audible vibration or resonance at particular speeds
- **Issue:** Noise or vibration appears in a narrow speed/load range and may trigger position errors or mechanical wear.
- **Debug:** Correlate accelerometer or microphone spectrum with PWM frequency, motor speed, control-loop response, mounting, and load resonance.
- **Cause:** Mechanical resonance, PWM/commutation harmonics, or a control-loop gain peak excites the actuator structure.
- **Fix:** Avoid the resonant operating band where allowed, adjust PWM/control bandwidth, and improve mounting or damping without compromising torque margins.
- **Prevent:** Sweep speed and load on the assembled mechanism and verify resonance, noise, and stability across temperature and wear.
