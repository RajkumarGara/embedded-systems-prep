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
- **Issue:** Fault or reset events are missing from the record when the logging queue, network, or storage is under peak load.
- **Debug:** Measure queue depth, write latency, packet loss, and event counters around the issue.
- **Cause:** Logging competes with the fault path or uses an undersized synchronous/buffered transport.
- **Fix:** Split critical from verbose logs, use bounded queues, and avoid blocking in interrupt/fault context.
- **Prevent:** Load-test telemetry and reserve rate for reset, fault, and safety events.

## 4. Reported state does not match device behavior
- **Issue:** Logged counters, timestamps, or firmware versions conflict with a scope trace, reset history, or the image actually running on the device.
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

## 8. Crash dump is truncated at the stack boundary
- **Issue:** The saved program counter is plausible, but local variables and the preceding call chain are missing or corrupted.
- **Debug:** Record stack bounds, stack pointer, fault status, and dump length before copying; inspect whether the fault was stack overflow or an invalid frame rather than assuming transport truncation.
- **Cause:** The fault handler uses the damaged stack, the dump buffer is too small, or the unwinder assumes frames that compiler optimization removed.
- **Fix:** Capture a bounded register/context record using reserved storage and validate stack bounds before walking frames; use matching symbols and unwind metadata for the exact build.
- **Prevent:** Deliberately trigger stack overflow and nested faults in tests and verify the minimum useful crash record survives.

## 9. Device stops reporting telemetry after reconnect or network loss
- **Issue:** Local operation continues, but events created during an outage are missing or arrive duplicated after connectivity returns.
- **Debug:** Track local sequence numbers, queue occupancy, acknowledgements, retry state, and backend deduplication across disconnect/reconnect cycles.
- **Cause:** The local spool overflows, acknowledgements are applied before durable storage, or retries resend records without stable event identifiers.
- **Fix:** Use a bounded durable queue with explicit overflow policy and stable sequence/event IDs; acknowledge only after the chosen persistence or delivery guarantee is met.
- **Prevent:** Test long outages, full storage, power loss during upload, and repeated acknowledgements, then verify no silent gaps or uncontrolled duplicates.

## 10. Fault telemetry is too large or sensitive to upload safely
- **Issue:** A dump exceeds storage/network limits or contains memory regions that should not leave the device.
- **Debug:** Inspect dump sections, compression ratio, upload size limits, retention policy, and data classification for every captured region.
- **Cause:** Capture includes unrestricted RAM or verbose logs, and privacy/security filtering is not part of the dump format or upload path.
- **Fix:** Use an explicit allowlist of registers and memory ranges, redact sensitive data, and split or compress records within bounded resource limits.
- **Prevent:** Scan crash artifacts for secret test patterns and validate size, retention, and access controls before release.
