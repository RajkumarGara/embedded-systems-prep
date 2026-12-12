# USB

## 1. Device is not enumerated
- **Issue:** Host reports unknown/no USB device or no VBUS event.
- **Debug:** Measure VBUS, D+/D-, pull-up, clock, reset, PHY state, and host enumeration logs.
- **Cause:** VBUS/pull-up/PHY/clock/reset or connector/pin routing is preventing enumeration.
- **Fix:** Correct supply/pull/PHY/reset and cable/connector routing; expose device mode before enumeration.
- **Prevent:** Test enumeration across ports/cables and cold/warm reset.

## 2. Enumeration succeeds but transfer fails
- **Issue:** Endpoints stall, NAK repeatedly, or application cannot open the device.
- **Debug:** Capture USB descriptor/endpoint config and host logs; inspect transfer length/status and endpoint state.
- **Cause:** Descriptor, endpoint, state machine, or data synchronization mismatch is causing stalls.
- **Fix:** Correct descriptors/endpoints and implement stall/reset/recovery according to USB state rules.
- **Prevent:** Run protocol analyzer/capture tests and descriptor validation in CI.

## 3. Link drops intermittently
- **Issue:** Disconnect/reconnect or suspended device appears under load/cable movement.
- **Debug:** Log VBUS, cable/connector, D+/D-, suspend/resume, and reset counters while moving cable.
- **Cause:** Connector/contact, cable, power droop, EMI, or suspend/wake state is dropping link.
- **Fix:** Repair connector/cable, improve power/EMI, and handle suspend/resume deterministically.
- **Prevent:** Stress cable, port, and suspend/resume conditions in qualification.

## 4. Host sees wrong device or configuration
- **Issue:** VID/PID, serial, class, or descriptor differs from expected.
- **Debug:** Read descriptor strings/serial and provisioning data; compare firmware variant and boot mode.
- **Cause:** Descriptor/provisioning or variant image is wrong or a fallback image is active.
- **Fix:** Correct descriptor/product variant and re-provision serial; rebuild and reinstall matching firmware.
- **Prevent:** Validate USB identity and descriptors during manufacturing and release builds.

## 5. Device suspends or resumes at unexpected times
- **Issue:** Transfers stop after inactivity or resume leaves endpoints stale.
- **Debug:** Capture suspend/resume, remote-wake, VBUS, clock/power state, endpoint state, and first host transfer.
- **Cause:** Device or host policy does not match wake/clock support; a stale endpoint or lock prevents the resume transfer.
- **Fix:** Suspend only after transfers and clocks are quiesced, restore clocks/endpoint state on resume, and implement approved remote-wake behavior.
- **Prevent:** Test suspend/resume under active, idle, and remote-wake traffic on multiple hosts.

## 6. One host or hub behaves differently
- **Issue:** Enumeration or transfer works on a subset of ports/hubs/hosts.
- **Debug:** Capture enumeration/transfer on pass/fail hosts, then compare USB version, hub power, descriptor timing, and PHY state.
- **Cause:** Host stack, hub reset/power, or timing assumption differs; cable/signal margin is the separate electrical branch.
- **Fix:** Follow USB timing and descriptor rules without host-specific workarounds, improve signal/power margin, and handle reset/reconnect deterministically.
- **Prevent:** Qualify representative OS, port, and powered/unpowered hub combinations.

## 7. USB data loss appears only near another radio or load
- **Issue:** Packets or enumeration fail when RF, motor, or switching rail activity starts.
- **Debug:** Capture VBUS/D+/D-, PHY status, and reset/suspend counters while the interferer changes state.
- **Cause:** Supply droop, EMI/ground return, or cable/connector loss reduces link margin; unrelated host-driver policy is checked by the host capture.
- **Fix:** Improve supply/cable/shield/ground, reduce source coupling, and maintain bounded endpoint recovery/reset behavior.
- **Prevent:** Run USB coexistence and cable-movement stress with final enclosure and RF/load conditions.
