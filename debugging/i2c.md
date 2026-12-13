# I2C

## 1. No device ACK
- **Issue:** The controller sends an address but receives no ACK, so the target cannot be read or written on the bus.
- **Debug:** Scope SDA/SCL and read pullups, address/width, voltage, clock, reset, and bus timeout.
- **Cause:** Address, voltage, pull-up, bus hold, clock, or reset state is preventing a valid transaction.
- **Fix:** Correct address and pull-up/level, release reset, and initialize clock and GPIO.
- **Prevent:** Verify pull-up voltage and address response for every fitted device during manufacturing test.

## 2. Bus remains low or stuck
- **Issue:** SDA or SCL never returns high after a failed transaction.
- **Debug:** Scope both lines and identify which device can drive low; test stop/reset sequences.
- **Cause:** Slave held clock/data low, no pull-up, or controller did not issue recovery/stop.
- **Fix:** Cycle target power/reset, use controller bus recovery, and repair a stuck slave or missing pull-up.
- **Prevent:** Implement bounded retries and recovery, then record which line or device kept the bus asserted.

## 3. Intermittent data or CRC errors
- **Issue:** Reads vary or writes are applied incorrectly at higher clock rates.
- **Debug:** Scope full transaction, sample setup/hold, rise time, voltage, and arbitration/error flags.
- **Cause:** Rise-time/capacitance, noise, weak pull-up, or clock/data timing violation is corrupting bits.
- **Fix:** Lower clock, tune pull-up, improve routing/shielding, and add repeated-read validation.
- **Prevent:** Calculate rise-time and bus margin; stress-test with cable and temperature variation.

## 4. Two devices respond to the wrong address
- **Issue:** An address scan finds devices at unexpected addresses or two targets appear to answer the same address.
- **Debug:** Verify address straps, aliases, and 7-bit versus 10-bit/address-expanded representations.
- **Cause:** Address configuration or software conversion is incorrect or the bus contains duplicate devices.
- **Fix:** Set unique straps and use the protocol's exact address format.
- **Prevent:** Document address map and collision-check it in hardware and software bring-up.

## 5. Transaction ACKs but a later read or write is wrong
- **Issue:** Address ACK succeeds, yet a register or page write does not change state.
- **Debug:** Decode complete address/register/data sequences and compare slave timing, page/auto-increment rules, and status/busy before readback.
- **Cause:** Invalid register/subaddress, write-protect/page mode, or required delay/status is ignored after the address ACK.
- **Fix:** Implement the device register protocol and wait for busy/write-complete status before the next operation.
- **Prevent:** Regression-test one representative register in every supported device variant and validate status after writes.

## 6. Arbitration or repeated-start is lost
- **Issue:** Concurrent bus requests are interleaved, arbitration is lost without a valid retry, or a combined register read stops at its repeated-start condition.
- **Debug:** Scope SCL/SDA and controller busy/ARBLOST/repeated-start flags across concurrent transfers.
- **Cause:** Controller or software does not support the required arbitration/repeated-start sequence or releases ownership incorrectly.
- **Fix:** Serialize I2C owners with one bus mutex, implement controller-supported arbitration/repeated start, and retry only according to protocol rules.
- **Prevent:** Stress concurrent transactions and repeated-start recovery under maximum bus traffic.

## 7. Bus works immediately after reset but fails after sleep/resume
- **Issue:** I2C is absent or SDA/SCL are not restored after low-power operation.
- **Debug:** Capture pin mux/pull state, controller clock/gate/reset, GPIO wake state, and slave reset/status before and after resume.
- **Cause:** State or clock/pin ownership is lost across power domain transitions; a slave remains held after reset is a separate branch.
- **Fix:** Restore pinmux/pull, controller clock, slave reset/ready state, and run a bounded bus recovery before normal transactions.
- **Prevent:** Test every sleep/resume/reset path with a known-register read and line-release check.

## 8. I2C works at low speed but fails with a longer cable or more devices
- **Issue:** ACKs and data errors increase as devices or cable length are added, even though addresses and software remain unchanged.
- **Debug:** Measure rise time and low-level voltage at the farthest device; estimate total bus capacitance and verify the pull-up current against every device's sink limit.
- **Cause:** Bus capacitance and pull-up resistance exceed timing margin, or the combined sink current prevents a valid logic-low level.
- **Fix:** Select pull-ups and bus speed from measured capacitance and device limits, shorten or segment the bus, or use a suitable buffer.
- **Prevent:** Qualify the maximum device count and cable configuration at temperature and supply corners with waveform measurements.

## 9. Reads return the previous register or wrong bytes
- **Issue:** A transaction ACKs but reads consistently return a prior register value, shifted data, or one extra byte.
- **Debug:** Decode the address-write, register pointer, repeated-start, read address, and returned byte sequence; compare ACK/NACK placement with the device protocol.
- **Cause:** The driver sends a stop instead of a required repeated start, uses the wrong register width, or terminates the read at the wrong byte.
- **Fix:** Implement the exact combined-transfer sequence and byte count, including the final NACK/stop behavior required by the controller and target.
- **Prevent:** Test register reads with a bus analyzer and use patterns that reveal byte order, pointer increment, and transaction-boundary mistakes.

## 10. I2C errors appear only when two tasks access the same bus
- **Issue:** Individual sensor reads pass, but concurrent clients corrupt transactions or return data from the wrong device.
- **Debug:** Timestamp bus ownership and complete transaction boundaries; inspect whether address/register/write/read sequences are interleaved between clients.
- **Cause:** Locking protects individual transfers rather than the complete multi-part transaction, or a retry runs while another client owns the controller.
- **Fix:** Serialize each complete logical transaction with one bus owner or mutex, and release ownership only after stop/error recovery completes.
- **Prevent:** Stress concurrent clients with injected NACK/timeouts and verify every transaction remains atomic and each client receives its own response.
