# Wireless And RF

## 1. Radio never associates or is not detected
- **Issue:** No network/device or firmware reports RF initialization failure.
- **Debug:** Check antenna, supply, reset, clock, firmware/NVRAM, RF registers, and spectrum/scan logs.
- **Cause:** Antenna/routing, power/reset/clock, calibration, or credentials/configuration prevent RF operation.
- **Fix:** Repair antenna/routing, provide stable supply, calibrate/configure, and restore the radio state.
- **Prevent:** Run RF register/scan/antenna tests in bring-up and factory test.

## 2. Range or RSSI is poor
- **Issue:** Link works near the device but fails at distance or with enclosure.
- **Debug:** Measure RSSI/SNR, channel, transmit power, antenna pattern, enclosure, and cable/connector loss.
- **Cause:** Antenna detuning, mismatch, blockage, transmit power, or interference reduces link margin.
- **Fix:** Tune antenna/placement, correct matching and cable, add shielding/filtering, and set approved power.
- **Prevent:** Characterize range/link margin with final enclosure and power/temperature conditions.

## 3. Link is intermittent
- **Issue:** Packets disconnect or latency rises under motion, load, or temperature.
- **Debug:** Log RSSI/SNR/retry/error, temperature/current, channel, and coexistence events.
- **Cause:** Fading/interference, coexistence, thermal/power, or retry/backoff policy is reducing reliability.
- **Fix:** Improve antenna/coexistence and power stability; tune retries/channel and add link-quality fallback.
- **Prevent:** Soak-test interference, coexistence traffic, motion, and temperature extremes while recording retry and link-loss rates.

## 4. RF or calibration changes after update
- **Issue:** Radio returns to defaults or fails regional/compliance checks.
- **Debug:** Compare provisioned/calibration data, region, transmit settings, and update partition/log.
- **Cause:** RF calibration/region data was lost, overwritten, or applied to the wrong variant.
- **Fix:** Restore validated per-unit/region calibration and bind it to model/hardware identity.
- **Prevent:** Package and verify RF calibration as part of every firmware/production update.

## 5. Radio transmit is blocked by coexistence or retry policy
- **Issue:** One radio, interface, or bus monopolizes access or causes repeated packet backoff.
- **Debug:** Log channel, retry/backoff, coexistence signals, bus/RF activity, and interference with one subsystem isolated.
- **Cause:** Timing/power/antenna coexistence is conflicting or a retry policy overloads the radio; supply/clock initialization is a separate branch.
- **Fix:** Coordinate activity windows/power, add RF and bus isolation/filtering, and tune retransmission/backoff to bounded loss/recovery criteria.
- **Prevent:** Run paired coexistence and full-stack traffic tests with final antennas and enclosure.

## 6. Regulatory or region settings change unexpectedly
- **Issue:** Channel/power/compliance configuration differs after reset, update, or factory process.
- **Debug:** Read country/region, channel/power tables, provisioning, calibration, and effective radio registers.
- **Cause:** Region data is missing/mismatched or update maps an unapproved product variant to generic settings.
- **Fix:** Restore validated region/calibration and bind hardware/firmware variant before radio enable; reject unsupported combinations.
- **Prevent:** Test region/variant matrix and hash radio provisioning before shipping.

## 7. RF coexistence faults appear only after sleep, wake, or antenna/cable state change
- **Issue:** Link or coexistence works during steady operation but fails after resume, disconnection, enclosure assembly, or antenna recabling.
- **Debug:** Trace radio state, antenna/PHY mode, neighboring interfaces, clock/power state, and RSSI/error counters across each transition.
- **Cause:** Resume/reconnect restores the wrong coexistence or antenna configuration, or a physical/cable condition changes matching and shielding.
- **Fix:** Reinitialize coexistence and antenna settings explicitly on resume/reconnect and restore the exact production RF profile.
- **Prevent:** Test RF interoperability across sleep/wake, cable/connector, enclosure, coexistence traffic, temperature, and region profiles.

## 8. Transmit power or range changes between production units
- **Issue:** Identical firmware produces different RSSI or link distance across units, despite using the same access point and channel.
- **Debug:** Compare calibrated conducted power, antenna path loss, per-unit calibration records, board revision, and enclosure/antenna assembly; use a controlled RF setup rather than an uncontrolled range test alone.
- **Cause:** Calibration data is missing or bound to the wrong unit, antenna matching varies, or assembly and enclosure tolerances change the RF path.
- **Fix:** Restore unit-specific calibration and correct antenna or matching defects, then verify transmit power within approved regional limits.
- **Prevent:** Measure RF output and receive sensitivity in production fixtures and correlate results with hardware and calibration identity.

## 9. Radio loses packets only when the processor or another radio is busy
- **Issue:** RF signal strength is adequate, but retries and latency rise during CPU-heavy work or simultaneous radio traffic.
- **Debug:** Correlate packet retries, airtime/channel occupancy, coexistence grants, CPU load, interrupt latency, and shared-bus queue depth for the same interval.
- **Cause:** Radio scheduling, host interface servicing, or coexistence signaling cannot keep pace with traffic; a high RSSI alone does not rule out airtime contention.
- **Fix:** Service the radio interface within its latency budget, coordinate radio activity, and tune queue/retry policy based on measured airtime and priority.
- **Prevent:** Run concurrent-radio and CPU-saturation tests with throughput, retry, and latency limits recorded.

## 10. RF performance collapses when the enclosure is closed
- **Issue:** The radio works on an open bench but has poor receive sensitivity or transmit range in the assembled product.
- **Debug:** Compare antenna match, RSSI/sensitivity, cable loss, nearby metal or battery placement, and emissions with the final enclosure assembled.
- **Cause:** The enclosure detunes or blocks the antenna, a cable is routed through a high-field region, or shielding and grounding differ from the qualified configuration.
- **Fix:** Adjust antenna placement/matching and cable routing using RF measurements, and preserve the validated ground and keep-out geometry.
- **Prevent:** Perform final RF qualification with production enclosure, battery, cables, and realistic mounting orientation.
