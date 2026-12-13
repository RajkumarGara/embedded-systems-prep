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

## 8. SPI works without cache but fails when DMA is enabled
- **Issue:** CPU-driven transfers read correctly, while DMA transfers return stale, repeated, or partially updated bytes.
- **Debug:** Check DMA address, alignment, memory accessibility, cache state, and completion/error flags. Verify it writes the expected region and the CPU reads only after completion and required cache maintenance.
- **Cause:** The DMA engine and CPU see different data because cache lines were not cleaned or invalidated, or the buffer is outside DMA-accessible memory.
- **Fix:** Place buffers in DMA-accessible memory, align them as required, apply cache maintenance and memory barriers, and wait for DMA completion before consuming the response.
- **Prevent:** Keep a DMA-specific known-register test and exercise aligned, unaligned, short, and boundary-sized transfers on cache-enabled builds.

## 9. Consecutive register reads return repeated or skipped values
- **Issue:** A burst read succeeds electrically but returns the same register repeatedly or starts at the wrong address.
- **Debug:** Decode command, address, dummy cycles, and each clocked response byte; compare the sequence with the device's auto-increment and page-boundary rules.
- **Cause:** The driver assumes address auto-increment or continuous-CS behavior that the slave does not support, or it crosses a page boundary without issuing a new command.
- **Fix:** Implement the device's documented burst-read sequence, split transfers at page boundaries when required, and validate the first and last register in each burst.
- **Prevent:** Test sequential reads across ordinary addresses and boundary addresses for every supported device revision.

## 10. One device disrupts other devices on the shared SPI bus
- **Issue:** A transfer to one slave fails only after another slave was used, or MISO remains driven when no device is selected.
- **Debug:** Observe every chip-select line and MISO while switching devices, including during timeout and reset paths. Confirm that each slave releases MISO when deselected and that all devices tolerate the selected clock mode and speed.
- **Cause:** A slave's CS is left active after an error, its output is not tri-stated, or shared bus settings are changed without restoring the next device's required mode.
- **Fix:** Guarantee CS deassertion on every exit path, serialize bus ownership, and apply per-device mode and speed before asserting that device's CS.
- **Prevent:** Run alternating-device transfers with injected timeouts and verify exclusive CS assertion and an idle MISO line between transactions.
