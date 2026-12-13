# Manufacturing And Production Test

## 1. Board passes bench bring-up but fails factory test
- **Issue:** A production fixture or automated test reports a fail not seen manually.
- **Debug:** Capture measured values, fixture contacts, unit identity, firmware revision, and fixture calibration.
- **Cause:** Fixture contact, calibration, sequence, or product configuration differs from the bench setup.
- **Fix:** Repair fixture and calibration, correct test sequence/limits, and match firmware configuration.
- **Prevent:** Correlate production limits with engineering characterization and maintain fixture health checks.

## 2. Test rejects a good board intermittently
- **Issue:** Retest passes or failure varies across slots or cycles.
- **Debug:** Compare slot-to-slot readings, repeated test data, cable/connectors, and temperature.
- **Cause:** Contact resistance, timing race, probe noise, or insufficient settling is causing false failure.
- **Fix:** Add settling and continuity checks, improve fixture contact, and debounce/transient-filter measurements.
- **Prevent:** Track false-reject rate and perform gauge repeatability and reproducibility analysis.

## 3. Wrong firmware or calibration is programmed
- **Issue:** Unit identity or board data does not match its hardware variant.
- **Debug:** Read board serial/revision, package identity, programmed firmware/calibration, and provisioning logs.
- **Cause:** Part selection or station mapping is not enforcing a hardware-to-image policy.
- **Fix:** Reject mismatches, reprogram from a verified identity, and quarantine affected units.
- **Prevent:** Use immutable ID/barcode flow and validate package compatibility before writing.

## 4. No traceability for a failed unit
- **Issue:** Field failure cannot be matched to serial, fixture, or station history.
- **Debug:** Check station logs, test result schema, data transfer, and unit identity key.
- **Cause:** Logs are incomplete, overwritten, or keyed to a local ID instead of a serial.
- **Fix:** Create one test record per serial with firmware, calibration, measurements, and station/fixture IDs.
- **Prevent:** Require a complete serial-linked test history, firmware identity, calibration, station, and fixture record before release.

## 5. Calibration or provisioning is good at station but wrong after assembly
- **Issue:** A passed unit fails final assembly or a field-mode reading differs from station calibration.
- **Debug:** Compare station and final values, cable/connector, enclosure, supply, temperature, and calibration target identity.
- **Cause:** Fixture loading or assembly changed the measured interface, or calibration was stored for the wrong unit/revision.
- **Fix:** Rerun calibration with final-load conditions, verify unit identity, and quarantine mismatched or overwritten data.
- **Prevent:** Control final assembly as a calibration step and require fixture/target/revision correlation in the trace record.

## 6. Fixture aging or contact wear creates a retest-dependent pass/fail trend
- **Issue:** Failures cluster by fixture, day, probe count, or retest while each unit can pass in another fixture.
- **Debug:** Trend pass/fail by fixture socket, probe path, contact resistance, temperature, and operator action; compare good/bad readings.
- **Cause:** Worn pins, contamination, drift, software limits, or incomplete clamp/grounding shift measurements over fixture life.
- **Fix:** Quarantine suspect sockets, clean/calibrate contacts, and add fixture self-check and reference-unit limits before test start.
- **Prevent:** Track fixture health and calibration intervals and fail production when measurement uncertainty exceeds the guard band.

## 7. RMA repair is not reproducible because the original provisioning or calibration state is lost
- **Issue:** A repaired unit fails the next station or in the field because repair replaces a module or reprograms only part of its identity.
- **Debug:** Compare original and repaired serial/board/calibration/security records, test history, and replacement-component IDs.
- **Cause:** Repair process overwrites or lacks factory data, or provisioning is coupled to the replaced hardware rather than a signed unit record.
- **Fix:** Restore a complete traceable state from the unit record and perform post-repair equivalence checks before release.
- **Prevent:** Use an RMA record/checklist that requires identity, calibration, secure credential, and firmware verification.

## 8. Production test passes a faulty unit because the test is not independent
- **Issue:** A unit passes automated test but fails immediately in system use, while repeating the same station test continues to pass.
- **Debug:** Compare test stimuli and acceptance checks with the real operating mode; verify that the fixture measures the physical output rather than trusting firmware-reported status alone.
- **Cause:** The test validates configuration or self-reported state without exercising the hardware path that can fail in service.
- **Fix:** Add an independent stimulus/measurement for the critical function and define explicit fault thresholds and recovery behavior.
- **Prevent:** Review each test against field failure modes and periodically challenge the station with known-bad reference units.

## 9. Test limits produce excessive false rejects or escape marginal units
- **Issue:** Units near a limit pass in one station and fail in another, or field failures occur just outside the production guard band.
- **Debug:** Analyze measurement distributions, fixture repeatability, instrument uncertainty, process variation, and field-return data together.
- **Cause:** Limits were copied from nominal design values without accounting for measurement uncertainty, process capability, or required field margin.
- **Fix:** Set guarded limits from validated engineering and gauge data, then separate station error from true product variation before changing acceptance criteria.
- **Prevent:** Reassess limits when fixtures, instruments, components, or field data change and maintain a documented margin rationale.

## 10. Station results are attributed to the wrong unit or test stage
- **Issue:** Records show a pass, but the unit later has missing calibration/provisioning or an incomplete test sequence.
- **Debug:** Trace serial scanning, fixture slot, job state, rework route, and result commit for each station transition; compare physical unit identity with stored record identity.
- **Cause:** A station reuses stale identity, commits results before all tests complete, or allows a unit to skip a required process step.
- **Fix:** Bind every test result to a scanned immutable serial and explicit process state, and prevent release until all mandatory stages are committed.
- **Prevent:** Audit full unit histories across parallel stations, rework, and retest, and test barcode/communication failures deliberately.
