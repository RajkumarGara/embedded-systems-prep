# UART

## 1. UART data is corrupted
- **Issue:** Bytes or lines contain framing, parity, or overrun errors.
- **Debug:** Scope TX/RX and ground; verify baud, format, clock, voltage, and peripheral FIFO/error flags.
- **Cause:** Baud/format mismatch, clock margin, noise, or FIFO overflow is corrupting bytes.
- **Fix:** Match baud/format/voltage, improve wiring, and process FIFO fast enough with bounded buffering.
- **Prevent:** Test with worst-case baud/load and report error counters.

## 2. UART receives nothing or echoes wrong device
- **Issue:** RX/TX stays idle or loopback only sees local data.
- **Debug:** Trace TX pin and RX pin at both devices; check TX/RX swap, route, and direction control.
- **Cause:** Pin swap, wrong port, GPIO direction, or cable/RS-232/485 transceiver state is invalid.
- **Fix:** Correct route/transceiver and direction, and set GPIO/alternate function explicitly.
- **Prevent:** Include cross-connect and level-voltage checks in board test.

## 3. Output drops at high throughput
- **Issue:** Bytes disappear or queue fills under sustained traffic.
- **Debug:** Measure TX/RX FIFO, data transfer or IRQ service, queue depth, and CPU load.
- **Cause:** Polling/interrupt throughput or buffer size cannot keep up with the configured baud.
- **Fix:** Enable FIFO/accelerator where appropriate, prioritize receive handling, and add back-pressure.
- **Prevent:** Load-test sustained traffic and monitor overrun/queue counters.

## 4. UART works in loopback but not link
- **Issue:** Local loopback passes while remote exchange fails.
- **Debug:** Scope both ends and verify ground, polarity, transceiver mode, termination, and protocol framing.
- **Cause:** Cable/level/duplex/transceiver or remote protocol mismatch remains outside the local UART.
- **Fix:** Repair link, correct external transceiver mode/termination, and match framing and line protocol.
- **Prevent:** Validate the complete cable/transceiver link in production test.

## 5. Framing errors occur only in one line direction
- **Issue:** TX reaches the remote but remote RX/TX returns bad or no data.
- **Debug:** Scope both local and remote pins and decode line idle, start/stop, voltage, and each stop/error flag by direction.
- **Cause:** A transmit voltage/polarity/ground fault is directional; local baud/format mismatch affects both directions and must be excluded first.
- **Fix:** Match voltage/level/ground/transceiver and baud/format on the failing direction, and verify RS-232/485 polarity or termination.
- **Prevent:** Run bidirectional waveform and error-counter test with both products and harness variants.

## 6. Characters merge or disappear after line inactivity
- **Issue:** Idle timeout, line discipline, or protocol parser waits/combines frames inconsistently.
- **Debug:** Timestamp bytes and idle gaps at the wire and application; compare inter-character, frame, and line-control settings.
- **Cause:** Timeout or buffering interprets idle differently, or driver/software strips control bytes/escape sequences.
- **Fix:** Choose one framing contract (length, delimiter, or timeout), preserve control bytes, and flush/process partial frames according to that contract.
- **Prevent:** Regression-test minimum/maximum inter-byte and idle gaps with binary and text payloads.

## 7. UART works but protocol checksum or control flow fails
- **Issue:** Bytes are readable but packets are rejected or flow control stalls.
- **Debug:** Capture raw bytes, packet boundaries, checksum, RTS/CTS state, and parser error/counts.
- **Cause:** Endianness/escape/checksum or flow-control routing differs; a byte corruption branch should be excluded by wire capture.
- **Fix:** Implement the exact wire protocol, range/escape/checksum rules, and pause the producer on CTS or bounded buffer pressure.
- **Prevent:** Exchange protocol conformance vectors and sustain traffic at maximum queue/flow-control pressure.
