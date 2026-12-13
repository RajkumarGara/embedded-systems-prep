# External Memory

## 1. Memory read/write fails at startup
- **Issue:** Initial external-memory reads or writes time out, raise ECC faults, or return values different from the test pattern.
- **Debug:** Capture clocks, reset, pin state, bus timing, and memory ID/status registers.
- **Cause:** Clock/timing, voltage/IO mode, pinmux, or memory initialization sequence is invalid.
- **Fix:** Correct initialization, timing and drive strength; confirm device voltage and ready state before access.
- **Prevent:** Characterize timing and validate memory type/size in board bring-up.

## 2. Random corruption appears after long operation
- **Issue:** Data that passed an earlier comparison changes after extended runtime, often during temperature, refresh, or sustained-load stress.
- **Debug:** Run checker patterns and compare bus scope, temperature, ECC, refresh, and retention conditions.
- **Cause:** Signal integrity, timing margin, power droop, or refresh/ECC configuration is corrupting data.
- **Fix:** Improve routing or termination, adjust timing/refresh, and enable ECC/bit recovery where supported.
- **Prevent:** Stress memory across temperature/voltage and run periodic integrity tests.

## 3. Memory works in debug but fails standalone
- **Issue:** Target passes with debugger connected but fails on reset or release.
- **Debug:** Compare reset/clock timing, pin state, cache configuration, and wait states with and without debug.
- **Cause:** Startup order or runtime cache/peripheral state depends on the debugger or missing initialization.
- **Fix:** Initialize memory controller, cache, voltage and pins before use; remove debugger-only setup.
- **Prevent:** Boot-test from reset and power-on with all debug interfaces disconnected.

## 4. Addressed region returns wrong or stale data
- **Issue:** Code reads old values or data changes across mappings.
- **Debug:** Check address translation, cache, MPU/MMU, bank, and chip-select configuration.
- **Cause:** Remapping, cache coherency, aliasing, or bus width configuration is mismatching addresses.
- **Fix:** Correct mapping/bank/width, flush or bypass cache at critical boundaries, and align MPU regions.
- **Prevent:** Test all address ranges and mapping modes against a known pattern.

## 5. ECC correction rises only in selected address or voltage regions
- **Issue:** Correctable or uncorrectable errors cluster around one bank, temperature, or supply state.
- **Debug:** Log ECC address, count, voltage, temperature, refresh/bank state, and a single-vs-multi-bit result.
- **Cause:** Margin, refresh, row/column, or supply droop is hardware/electrical; an address-width or ECC mapping bug points to software/firmware.
- **Fix:** Improve timing/drive/power margin, repair signal/connector integrity, correct ECC mapping, and quarantine failing ranks/banks if the device supports it.
- **Prevent:** Run ECC stress across voltage/temperature and reserve bank/rank margin in the memory map.

## 6. Cache or transfer mapping makes memory appear stale or wrong
- **Issue:** CPU readback differs from the device/controller view of the same external buffer.
- **Debug:** Compare CPU virtual/physical address, cache attributes, ownership flags, MPU/MMU region, and transfer completion counter.
- **Cause:** Cache coherence, direction, or ordering is missing at transfer boundaries; wrong aliasing or address mapping is the separate memory branch.
- **Fix:** Flush/invalidate in the correct ownership direction, use coherent uncached attributes where appropriate, and align and barrier the transfer.
- **Prevent:** Add a CPU/device exchange test and verify cache attribute, alignment, and completion ordering for every mapped region.

## 7. Memory initialization depends on boot mode or revision
- **Issue:** One boot, board revision, or configuration uses external memory while another fails.
- **Debug:** Log board/SoC revision, boot strap, memory type/size/ID, registers, and initialization readiness per mode.
- **Cause:** A memory-part variant or board mux/strap differs from the assumed controller profile.
- **Fix:** Detect supported memory variants and apply one validated timing/pin/voltage profile; reject unsupported combinations before use.
- **Prevent:** Add board/revision and memory-ID coverage to bring-up and recovery boot tests.

## 8. External RAM passes basic tests but fails at high bandwidth
- **Issue:** Simple reads and writes work, but corruption or bus faults appear with CPU, display, or DMA traffic at higher rates.
- **Debug:** Run address and data patterns while measuring memory clock and inspecting controller wait states, bus arbitration, read/write turnaround, and error counters under concurrent traffic.
- **Cause:** Timing margin, bus contention, drive strength, or controller turnaround settings are insufficient for the combined bandwidth demand.
- **Fix:** Recalculate timing from the actual memory clock and device limits, tune drive/termination where supported, and budget concurrent clients explicitly.
- **Prevent:** Stress maximum mixed CPU/DMA/display traffic across voltage and temperature while checking full-memory patterns and ECC status.

## 9. External memory loses contents after sleep or self-refresh
- **Issue:** Data is valid before low power but corrupted or unavailable after resume.
- **Debug:** Verify self-refresh entry/exit, clock and power retention, refresh timing, controller state, and cache flush/invalidation across the transition.
- **Cause:** The memory was not placed into the required retention mode, refresh stopped too early, or the controller/cache resumed with stale state.
- **Fix:** Follow the device's self-refresh sequence, preserve required rails and timing, and restore controller and cache state before accessing retained contents.
- **Prevent:** Test every sleep depth and wake source with patterned data at multiple temperatures and the longest supported retention interval.

## 10. Memory capacity or address lines are misconfigured
- **Issue:** Lower addresses work while upper regions alias, wrap, or return the contents of another address.
- **Debug:** Write distinct patterns to addresses around suspected capacity and bank boundaries, then read them back in reverse order; inspect address width and chip-select/bank configuration.
- **Cause:** The controller is configured for the wrong device density or address mapping, or a board address line is unconnected or swapped.
- **Fix:** Match geometry and address mapping to the exact memory part and repair the physical address path before relying on the region.
- **Prevent:** Run address-alias tests across the full declared range during bring-up and every memory configuration change.
