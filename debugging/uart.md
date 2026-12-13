# UART

## 1. UART data is corrupted
- **Issue:** Bytes or lines contain framing, parity, or overrun errors.
- **Debug:** Scope TX/RX and ground; verify baud, format, clock, voltage, and peripheral FIFO/error flags.
- **Cause:** Baud/format mismatch, clock margin, noise, or FIFO overflow is corrupting bytes.
- **Fix:** Match baud/format/voltage, improve wiring, and process FIFO fast enough with bounded buffering.
- **Prevent:** Test with worst-case baud/load and report error counters.

## 2. UART receives nothing or echoes wrong device
- **Issue:** No signal appears at the expected UART pins, or local loopback works while the connected device receives nothing.
- **Debug:** Trace TX pin and RX pin at both devices; check TX/RX swap, route, and direction control.
- **Cause:** Pin swap, wrong port, GPIO direction, or cable/RS-232/485 transceiver state is invalid.
- **Fix:** Correct route/transceiver and direction, and set GPIO/alternate function explicitly.
- **Prevent:** Verify TX/RX routing, ground, and voltage levels at both ends of the production cable during board test.

## 3. Output drops at high throughput
- **Issue:** The receiver loses bytes or its queue reaches capacity during sustained traffic, although short messages pass correctly.
- **Debug:** Measure TX/RX FIFO, data transfer or IRQ service, queue depth, and CPU load.
- **Cause:** Polling/interrupt throughput or buffer size cannot keep up with the configured baud.
- **Fix:** Enable FIFO/accelerator where appropriate, prioritize receive handling, and add back-pressure.
- **Prevent:** Soak-test maximum-rate bidirectional traffic and monitor FIFO overruns, queue high-water marks, and dropped-byte counters.

## 4. UART works in loopback but not link
- **Issue:** Local TX-to-RX loopback succeeds, but communication with the external device fails over the cable or transceiver.
- **Debug:** Scope both ends and verify ground, polarity, transceiver mode, termination, and protocol framing.
- **Cause:** Local UART logic is working, but cable wiring, voltage levels, transceiver mode, duplex configuration, or the remote protocol prevents communication across the link.
- **Fix:** Repair link, correct external transceiver mode/termination, and match framing and line protocol.
- **Prevent:** Validate the complete cable/transceiver link in production test.

## 5. Framing errors occur only in one line direction
- **Issue:** Data reaches the remote in one direction, but the return path is missing bytes or reports framing errors.
- **Debug:** Scope both local and remote pins and decode line idle, start/stop, voltage, and each stop/error flag by direction.
- **Cause:** A transmit voltage/polarity/ground fault is directional; local baud/format mismatch affects both directions and must be excluded first.
- **Fix:** Match voltage/level/ground/transceiver and baud/format on the failing direction, and verify RS-232/485 polarity or termination.
- **Prevent:** Run bidirectional waveform and error-counter test with both products and harness variants.

## 6. Characters merge or disappear after line inactivity
- **Issue:** After an idle gap, the receiver combines separate frames, waits indefinitely for more bytes, or discards part of a message.
- **Debug:** Timestamp bytes and idle gaps at the wire and application; compare inter-character, frame, and line-control settings.
- **Cause:** Timeout or buffering interprets idle differently, or driver/software strips control bytes/escape sequences.
- **Fix:** Choose one framing contract (length, delimiter, or timeout), preserve control bytes, and flush/process partial frames according to that contract.
- **Prevent:** Regression-test minimum/maximum inter-byte and idle gaps with binary and text payloads.

## 7. UART works but protocol checksum or control flow fails
- **Issue:** Bytes are readable but packets are rejected or flow control stalls.
- **Debug:** Capture raw bytes, packet boundaries, checksum, RTS/CTS state, and parser error/counts.
- **Cause:** The wire bytes may be intact while sender and receiver disagree on byte order, escaping, checksum coverage, or RTS/CTS wiring; confirm corruption on the wire before changing the parser.
- **Fix:** Implement the exact wire protocol, range/escape/checksum rules, and pause the producer on CTS or bounded buffer pressure.
- **Prevent:** Exchange protocol conformance vectors and sustain traffic at maximum queue/flow-control pressure.

## 8. UART receive interrupt fires once and then stops
- **Issue:** The first byte is received, but later bytes remain unread or the UART repeatedly enters its default handler.
- **Debug:** Check UART status/data registers and NVIC pending state before and after the handler. Verify the chip-specific overrun/receive clear sequence; some MCUs require both status and data reads.
- **Cause:** The interrupt source is not acknowledged correctly, the handler reads data too late, or an overrun condition remains uncleared and blocks subsequent receive events.
- **Fix:** Follow the reference manual's flag-clear sequence, drain the FIFO while data is available, and record framing/overrun errors without blocking inside the handler.
- **Prevent:** Test single-byte and back-to-back receive bursts, including deliberate overrun, and assert that the handler both drains data and clears each error condition.

## 9. DMA-based UART receive loses data at the buffer boundary
- **Issue:** Short messages work, but bytes disappear or repeat when a circular DMA buffer wraps while the application is parsing it.
- **Debug:** Track DMA producer position, application consumer position, and sequence numbers over multiple wraps. Check whether cache invalidation and memory barriers are required before the CPU reads DMA-written data.
- **Cause:** The consumer mistakes a wrapped position for no new data, processes a region while DMA is overwriting it, or sees stale cache lines rather than the latest bytes.
- **Fix:** Use a monotonic producer/consumer scheme or half/full-transfer events, copy complete regions before parsing, and apply the platform's DMA cache-coherency rules.
- **Prevent:** Stress the receiver with continuous traffic across many wraps while delaying the consumer; assert that sequence numbers remain continuous and overrun is reported explicitly.

## 10. RS-485 response is truncated at the start or end
- **Issue:** The first response byte is missing or the final transmitted byte is cut off on a half-duplex RS-485 link.
- **Debug:** Scope UART TX, driver-enable (DE), and the differential bus together. Compare DE assertion to the first start bit and DE deassertion to the UART's transmission-complete flag, not merely the transmit-data-empty flag.
- **Cause:** DE is enabled too late to settle the transceiver or disabled while the shift register is still sending the last byte; bus turnaround may also be shorter than the remote device's response delay.
- **Fix:** Assert DE before transmission, wait for the final stop bit to leave the pin before releasing the bus, then observe the protocol's required turnaround interval before receiving.
- **Prevent:** Test minimum and maximum packet lengths with back-to-back requests and verify DE timing at the connector under worst-case interrupt latency.
