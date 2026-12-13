# SPI

## 1. SPI transfer times out or returns no data
- **Issue:** A command never completes, MISO stays idle, or the controller reports a timeout.
- **Debug:** Scope SCLK, MOSI, MISO, and CS together; decode clocking and check the peripheral busy/status pin.
- **Cause:** Wrong port or pin mux, disabled peripheral clock, held reset, active-low CS polarity, or bus-owner conflict branches to a driver rather than a hardware fault.
- **Fix:** Enable the controller clock, route MOSI/MISO/SCLK/CS to the package pins, hold CS inactive between transactions, and use the slave's documented timeout sequence.
- **Prevent:** Add a bring-up register-read test that asserts pin mux, controller clock, CS state, and expected device ID before enabling transactions.

## 2. Readback value is wrong in every transfer
- **Issue:** A valid transaction completes but captures the wrong byte count or register value.
- **Debug:** Decode the full waveform and compare mode (CPOL/CPHA), MSB/LSB order, word width, and command/response phase with the device timing diagram.
- **Cause:** A clock phase/polarity or byte-order mismatch changes sampling point or shifts the command, not merely a corrupt value.
- **Fix:** Match the slave's mode and word order, provide the exact command/address width, and keep CS asserted only for the complete frame.
- **Prevent:** Put a known-register read and prohibited-mode assertion in the SPI driver's unit or board test.

## 3. Slave selects or responds in the wrong transaction
- **Issue:** One slave returns another slave's data, or two outputs drive MISO simultaneously.
- **Debug:** Scope all CS lines during a selection sequence and correlate GPIO values with the software selection call.
- **Cause:** CS is mapped to the wrong GPIO, deassert timing overlaps, or MISO tri-state ownership is not enforced.
- **Fix:** Assign the correct GPIO per slave, deassert all slaves before assert, hold CS low through the complete frame, and make MISO release timing explicit.
- **Prevent:** Maintain a CS ownership table and validate an exclusive-slave transfer matrix in hardware-in-the-loop tests.

## 4. Response is shifted or stale by one byte
- **Issue:** Readback matches the previous command or appears offset by one dummy byte.
- **Debug:** Compare MOSI and MISO sample clocks, then count command, address, dummy, and response cycles at the exact response clock.
- **Cause:** The slave uses full-duplex response timing, an added turnaround/dummy phase, or a separate read-status state that the driver omitted.
- **Fix:** Implement the slave's command response cycle exactly, including dummy clocks, turnaround delay, and response MSB; verify one register before treating data valid.
- **Prevent:** Store device timing in a concise driver table and regression-test command-response lengths for every supported SPI variant.

## 5. Transfer corrupts only above a clock threshold
- **Issue:** Short transfers pass at low speed but fail at higher baud near setup/hold limits.
- **Debug:** Scope SCLK, MOSI, and MISO at the peripheral pins with supply and temperature held constant; measure rise time and setup/hold margin.
- **Cause:** Excessive trace/load, weak driver, cable capacitance, or controller slew creates setup/hold failure, versus bus contention or wrong clock if all speeds fail.
- **Fix:** Lower the clock to the measured limit, reduce capacitive load or trace length, increase drive where supported, and tune trace termination only if ringing is present.
- **Prevent:** Characterize maximum reliable baud across voltage, temperature, and harness combinations; gate qualification and release on the measured margin.

## 6. CS pulse violates slave timing or adds a glitch
- **Issue:** A write is ignored or repeated after a short CS deassert/assert or register update glitch.
- **Debug:** Measure CS setup from last clock, minimum high time, and the gap before the next transaction on the peripheral pins.
- **Cause:** CS toggles in software at the same clock edge or is left low by a previous error path, violating required frame boundaries.
- **Fix:** Assert CS after stable clock idle, keep it low for the documented frame, insert the minimum deselect time, and guarantee deassert in every error cleanup path.
- **Prevent:** Centralize CS state transitions in one transaction helper and test minimum/maximum timing plus timeout recovery.

## 7. Intermittent CRC or overrun follows sustained traffic
- **Issue:** Errors appear after several transfers or under CPU/RTOS load even though isolated frames pass.
- **Debug:** Read FIFO underrun/overrun and controller error counters; timestamp service latency against busy-slave polling and CPU load.
- **Cause:** Receive processing or slave polling cannot keep up, or the queue does not enforce back-pressure, rather than a single mode mismatch.
- **Fix:** Prioritize receive service, use larger but bounded FIFO/queues, process or drop one complete frame, and wait for slave-ready status before the next burst.
- **Prevent:** Soak-test maximum sustained throughput with worst-case interrupt/RTOS latency and alert on first overrun or queue high-water mark.
