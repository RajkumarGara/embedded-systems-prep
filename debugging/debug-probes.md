# Debug Probe Issues

## 1. Probe cannot connect
- **Issue:** SWD/JTAG reports target not found or access denied.
- **Debug:** Measure VTREF, GND, reset, clock, and target power while checking debug connector orientation and pinout.
- **Cause:** Pin/wiring mismatch, wrong voltage reference, target reset, or security lock is blocking probe access.
- **Fix:** Correct the connector and strap, supply a valid VTREF, release reset, and restore debug access through the supported recovery path.
- **Prevent:** Label debug pins and verify access in factory bring-up.

## 2. Probe affects target behavior
- **Issue:** Target works with the probe attached but fails after disconnect.
- **Debug:** Compare pull states, trace power, reset/clock, and timing with and without the probe.
- **Cause:** Probe supply, pull, or trace/peripheral activity is changing board state or loading signals.
- **Fix:** Remove external probe loads, use isolated or passive modes, and initialize peripherals independently of debugger state.
- **Prevent:** Use a production-like interposer and test both powered and unpowered probe states.

## 3. Flash or memory access fails
- **Issue:** Read/write, erase, or breakpoint operations time out or fault.
- **Debug:** Capture target reset state, clock speed, security, and memory protection before and after access.
- **Cause:** Clock disabled, region is protected, core is held/reset, or a peripheral is blocking the bus.
- **Fix:** Lower probe clock, halt safely, unlock only where authorized, and restore target clocks/reset state.
- **Prevent:** Document access prerequisites and provide a known recovery image.

## 4. Breakpoints or watchpoints do not hit
- **Issue:** Execution passes the location or data watch has no event.
- **Debug:** Inspect PC/map, optimization, breakpoint type, address, and core stop state.
- **Cause:** Wrong address, code not executing, inlined/code patched, or watchpoint is observing the wrong width/type.
- **Fix:** Use the map to set the correct source location, disable optimization for diagnosis, and configure watchpoint width/address correctly.
- **Prevent:** Test debug symbols and watchpoints after toolchain and linker changes.

## 5. Probe operation corrupts flash or protected state
- **Issue:** Erase/write, reset, or option-byte state changes unexpectedly during debug.
- **Debug:** Snapshot flash protection, option bytes, reset/clock state, and tool erase/program/attach profile before and after the operation.
- **Cause:** A full-erase or sector-select profile targets the wrong region, or attach/reset behavior runs protected-application hooks.
- **Fix:** Use a verified mass/sector erase profile, preserve approved option bytes, and attach under reset only when the supported sequence requires it.
- **Prevent:** Gate debug scripts with image/region/option-byte checks and require a recovery profile in CI.

## 6. Probe reconnect leaves the MCU or trace state changed
- **Issue:** Debugging initially works, but reconnect or resume leaves clocks, pinmux, trace, or peripheral state different from a normal reset.
- **Debug:** Compare register snapshots and reset/clock state before and after attach, detach, halt, step, and reconnect.
- **Cause:** Emulator hold/reset behavior or firmware debug hooks leave one-time configuration or peripheral state behind.
- **Fix:** Add a clean detach/reset sequence and restore or reload all externally visible debug-sensitive state.
- **Prevent:** Test attach/detach under run, halt, suspend, and wake states on each supported target and probe firmware.

## 7. Breakpoint coverage differs by optimization or flash cache state
- **Issue:** A breakpoint hits in a debug build or after erase but disappears after release build, cache warm-up, or flash remap.
- **Debug:** Inspect address-to-source mapping, map/PDB data, cache and remap settings, and breakpoint patch/readback results.
- **Cause:** Optimized code has no stable source line, flash cache or remap hides writes, or breakpoint space conflicts with protection/read-only regions.
- **Fix:** Use hardware watchpoints and symbol/address mapping for release builds; flush/remap caches and validate the patch location.
- **Prevent:** Qualify probe features against all build profiles and flash/execute partitions in automated target benches.

## 8. Target is visible only when connected under reset
- **Issue:** Normal attach fails or loses the connection during boot, but the probe can halt the core when reset is held.
- **Debug:** Compare reset timing, boot-stage duration, target voltage, SWD/JTAG clock, and security configuration; attempt a slower connect-under-reset sequence before changing firmware.
- **Cause:** Firmware quickly disables or repurposes debug pins, enters a low-power state, or crashes before the probe can attach.
- **Fix:** Use the supported connect-under-reset recovery procedure, restore debug pin access only through authorized mechanisms, and correct the early boot fault or pin configuration.
- **Prevent:** Keep a documented recovery path and verify attach both during normal boot and with reset held on production-like units.

## 9. Debugger single-step changes timing-sensitive behavior
- **Issue:** A race or timeout disappears when stepping, but returns during free-running execution.
- **Debug:** Compare free-run and halted timing with trace or hardware timestamps; inspect whether peripherals, watchdogs, and other cores continue while the CPU is stopped.
- **Cause:** Breakpoints and single-step alter scheduling and peripheral timing, or only one core is halted while another continues to access shared state.
- **Fix:** Use nonintrusive trace, watchpoints, or GPIO timing probes for timing-sensitive faults, and configure multicore halt behavior deliberately.
- **Prevent:** Include a free-running reproduction path in debug procedures and test probe halt behavior against watchdog and peripheral requirements.

## 10. Probe cannot program a signed or locked production image
- **Issue:** Development firmware programs normally, but production units reject erase, attach, or debug access.
- **Debug:** Check the documented lifecycle state, authenticated-debug policy, image signature, option bytes, and exact probe error without attempting to bypass protection.
- **Cause:** Production security policy intentionally restricts debug access, or the image and provisioning state do not match the authorized programming process.
- **Fix:** Use the approved authenticated service or recovery procedure and correctly signed image; do not weaken security fuses or erase protected data as a diagnostic shortcut.
- **Prevent:** Validate the signed production programming and authorized service workflow on representative devices before manufacturing release.
