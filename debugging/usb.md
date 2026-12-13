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

## 8. USB works at full speed but fails at high speed
- **Issue:** Enumeration or transfers succeed at a lower USB rate, but high-speed negotiation fails or produces repeated CRC and retry errors.
- **Debug:** Compare negotiated speed, eye/signal quality, trace and connector path, PHY reference clock, termination, and host captures across known-good cables and ports.
- **Cause:** High-speed signal-integrity margin, PHY clocking, termination, or board routing is inadequate even though basic connectivity works.
- **Fix:** Correct the PHY clock/termination and signal path, remove stubs, and validate the design against the applicable USB electrical requirements.
- **Prevent:** Qualify high-speed operation with compliance measurements and production cable/connector variants, not enumeration alone.

## 9. USB bulk transfers stall after a short burst
- **Issue:** Initial data transfers complete, then the host and device repeatedly NAK, halt, or wait indefinitely.
- **Debug:** Inspect endpoint state, transfer sizes, buffer ownership, short-packet/ZLP handling, queue depth, and host completion status at the first stalled transfer.
- **Cause:** The device or host disagrees about transfer termination or buffer reuse, or endpoint state is not advanced after completion.
- **Fix:** Implement the endpoint's packet and transfer-length rules, release buffers only after completion, and recover stalls with the defined clear-halt/reset sequence.
- **Prevent:** Test exact-multiple and non-multiple packet lengths, short packets, zero-length packets, and back-to-back queueing on multiple hosts.

## 10. USB device fails after VBUS disconnect and reconnect
- **Issue:** The first connection enumerates, but reconnect leaves the device absent or stuck until a full board reset.
- **Debug:** Observe VBUS detect, pull-up state, PHY reset, endpoint state, and firmware reinitialization across unplug/replug with different discharge intervals.
- **Cause:** The device does not fully reset its USB state machine on disconnect, stale endpoint state remains, or VBUS detection is missed during a fast reconnect.
- **Fix:** Detect disconnect reliably, reset and reinitialize endpoints/PHY in order, and wait for valid VBUS and clock readiness before reconnecting.
- **Prevent:** Exercise fast and slow reconnects, host suspend, and cable removal during active transfers while checking for clean re-enumeration.
