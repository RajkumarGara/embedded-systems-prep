# Crash Dumps And Telemetry

## 1. Crash log is missing or incomplete
- **Issue:** Reset occurs without a dump or with a partial trace.
- **Debug:** Verify reset reason, retention region, storage write path, and dump capture code.
- **Cause:** Reset or power state destroys storage, capture is too late, or flash/partition access is unavailable.
- **Fix:** Capture in available RAM/retention, defer to a safe boot stage, and use atomic dump storage.
- **Prevent:** Reserve dump storage and test every reset path, including watchdog and brownout.

## 2. Telemetry cannot identify the faulting code
- **Issue:** Logs contain addresses or reset codes but no source context.
- **Debug:** Record build ID, PC, LR, stack, fault registers, and symbol files matching that build.
- **Cause:** Symbols or build metadata do not match the running artifact, or the trace is truncated.
- **Fix:** Package matching symbols and automate address decoding; increase or prioritize relevant log fields.
- **Prevent:** Make build ID and debug artifacts mandatory release inputs.

## 3. Telemetry is dropped under load
- **Issue:** Critical events disappear during faults or high traffic.
- **Debug:** Measure queue depth, write latency, packet loss, and event counters around the issue.
- **Cause:** Logging competes with the fault path or uses an undersized synchronous/buffered transport.
- **Fix:** Split critical from verbose logs, use bounded queues, and avoid blocking in interrupt/fault context.
- **Prevent:** Load-test telemetry and reserve rate for reset, fault, and safety events.

## 4. Reported state does not match device behavior
- **Issue:** Counters, timestamps, or versions disagree with physical evidence.
- **Debug:** Compare monotonic clock, wall clock, boot counter, and capture path with an independent reference.
- **Cause:** Clock rollover, wraparound, lost timestamps, or misaligned aggregation is corrupting the record.
- **Fix:** Use monotonic/epoch fields explicitly and include sequence numbers and reset context.
- **Prevent:** Define telemetry data contracts and test rollover, reboot, and clock adjustment cases.

## 5. Dump is available but cannot be decoded
- **Issue:** Stack/register data is stored, yet symbols or source context remain unknown.
- **Debug:** Match build ID, ELF hash, PC/LR/address map, relocation mode, and symbol package to the running binary.
- **Cause:** Firmware/debug artifacts differ or addresses use a runtime/load offset that the decoder omitted.
- **Fix:** Package matching symbol files and build IDs, record load/relocation offset, and automate a decode step with a strict artifact match.
- **Prevent:** Reject a release if crash artifacts cannot decode and require build-ID metadata in every upload.

## 6. Telemetry affects the fault it is meant to report
- **Issue:** Logging changes timing, memory use, watchdog behavior, or interrupt latency around faults.
- **Debug:** Compare runs with instrumentation on/off and record stack/heap, locks, queue, and latency around the first fault.
- **Cause:** Synchronous logging or allocation in fault/interrupt context perturbs timing or deadlocks; sampling overload is a separate branch.
- **Fix:** Use preallocated bounded critical logging, defer detail to task context, and cap trace rates around fault state.
- **Prevent:** Regression-test fault behavior with and without telemetry and include worst-case log pressure in soak tests.

## 7. Telemetry identity is stale after update or unit replacement
- **Issue:** Dump streams merge under another serial, build, board, or tenant identity after update or field repair.
- **Debug:** Correlate raw record identity, provisioning data, boot image metadata, MAC/serial, and backend asset records.
- **Cause:** One identity source is retained across reflash/replacement or firmware and backend do not share a stable device/build schema.
- **Fix:** Define trusted identity precedence and stamp each record at source with immutable unit/build/update context.
- **Prevent:** Test reflash, module replacement, tenant transfer, and update handoff against backend identity reconciliation.
