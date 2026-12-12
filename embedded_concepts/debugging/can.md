# CAN

## 1. No frames are received between nodes
- **Issue:** Bus is silent or only receive/transmit counters increase.
- **Debug:** Scope CAN_H/CAN_L and verify bitrate, sample point, termination, transceiver, and clock.
- **Cause:** Wiring/polarity, bitrate, clock, standby state, or termination is preventing valid arbitration/bits.
- **Fix:** Correct wiring and termination, configure bitrate and clock, and enable/enter normal transceiver mode.
- **Prevent:** Validate node participation and bitrate with an oscilloscope or bus-analyzer fixture.

## 2. Bus is in bus-off or high error state
- **Issue:** Controller stops transmitting after many errors.
- **Debug:** Read TEC/REC, error passive/bus-off flags, error frames, and time of first fault.
- **Cause:** Wiring, sample point, ACK, mismatch, or repeated collisions are generating the error counters.
- **Fix:** Fix physical or configuration faults, then reinitialize and rate-limit recovery; do not merely clear bus-off.
- **Prevent:** Log error counters and alert on sustained active/passive transitions.

## 3. CAN frames arrive late or are lost
- **Issue:** Producer data is stale or expected IDs are missing.
- **Debug:** Trace timestamps, queue depth, RX/TX logs, and interrupt or RTOS latency.
- **Cause:** Queue overflow, priority starvation, polling delay, or a bad filter mask is dropping work.
- **Fix:** Increase queue appropriately, prioritize receive work, coalesce only permitted data, and correct filters.
- **Prevent:** Load-test with worst-case traffic and monitor queue and overrun counters.

## 4. Valid data contains wrong fields or DLC
- **Issue:** One node interprets another node's payload differently.
- **Debug:** Capture raw IDs, DLC, bytes, and endianness alongside sender/receiver definitions.
- **Cause:** Message schema, packing, or endianness/version mismatch is decoding the payload incorrectly.
- **Fix:** Use a shared CAN database/schema and explicit range/signal conversion checks.
- **Prevent:** Checksum schema versions and run cross-node integration tests after protocol changes.

## 5. ACK or arbitration differs from one node to another
- **Issue:** One node reports ACK/TE processing but another sees no frame or repeated arbitration loss.
- **Debug:** Capture bus differential and both controllers' TEC/REC, arbitration/ACK flags, and interrupt counters for the same frame.
- **Cause:** Missing ACK transmitter/termination or controller filter/config mismatch causes one node branch; wiring or bitrate causes all nodes to fail.
- **Fix:** Provide one ACK participant and valid termination/wiring, match bitrate/sample point, and verify RX filters before clearing counters.
- **Prevent:** Test node join/leave, listen-only, and arbitration with a bus analyzer and production harness.

## 6. Sleeping or wake node misses network traffic
- **Issue:** A node does not wake or wakes after a state is already stale.
- **Debug:** Log wake source, bus activity, wake filter/mask, node clock/reset, and first RX/TX event through sleep.
- **Cause:** Wake-frame mask/bit timing or low-power clock state is wrong; controller reset or wake pin state is a separate branch.
- **Fix:** Configure and validate wake frame/level in the controller, preserve bus wake state, and reinitialize/flush stale queues after resume.
- **Prevent:** Test periodic and wildcard wake frames across every low-power mode and cold/warm reset.

## 7. Error counters rise only on one harness or node
- **Issue:** One revision or cable cluster reports repeated passive or bus-off faults without complete bus failure.
- **Debug:** Compare TEC/REC, differential voltage, termination, stub length, connector resistance, and error-frame direction at that node.
- **Cause:** Local termination, ground shift, stub/cable impedance, or transceiver supply fault dominates; controller bitrate mismatch affects all nodes on that segment.
- **Fix:** Repair termination/cable/transceiver/ground and configure one verified bitrate/sample point across all nodes.
- **Prevent:** Capture bus margin and error-counter baselines with the production harness and temperature/voltage corners.
