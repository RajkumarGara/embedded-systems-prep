# Flash Programming

## 1. Erase or write fails
- **Issue:** Programming tool reports timeout, verification error, or no response.
- **Debug:** Check supply/clock/reset, flash option bytes/security, range alignment, and tool/progress logs.
- **Cause:** Voltage/clock, protection, invalid range/alignment, or erase/write policy is blocking programming.
- **Fix:** Restore safe rail/reset, unlock only authorized regions, and align erase/write operations to flash rules.
- **Prevent:** Package memory maps and option-byte requirements with every programmer profile.

## 2. Verification passes but application is wrong
- **Issue:** The programmer reports a matching write checksum, but the target boots another image, faults at startup, or behaves like a different firmware version.
- **Debug:** Compare image, load address, boot headers, option bytes, and vector table; reset and read back after power cycle.
- **Cause:** Wrong address/format or runtime relocation/execution setting is using a different image.
- **Fix:** Fix mapping and image format, set the correct boot/entry address, and restore option bytes.
- **Prevent:** After programming and a power cycle, verify the image hash, reset vector, boot selection, and option bytes against the intended release manifest.

## 3. Flash becomes unreliable over time
- **Issue:** Reads change or writes fail after many cycles or heat exposure.
- **Debug:** Count erase cycles, temperature, ECC/status, and read/retention margins.
- **Cause:** Endurance/retention limit, wear imbalance, or voltage/temperature is degrading flash.
- **Fix:** Replace or reprogram as supported, improve wear leveling, and reduce write frequency.
- **Prevent:** Track cycles and temperature; reserve margins and lifecycle telemetry.

## 4. Debug or field update restores protected state unexpectedly
- **Issue:** Security fuses, option bytes, or flash locks have different values after a debug session or field update than before programming.
- **Debug:** Dump option bytes and security status before/after each programming phase.
- **Cause:** Programming scripts or update tools are overwriting protection fields or erasing user data.
- **Fix:** Restore only approved settings and use a signed/provisioned image that preserves required locks.
- **Prevent:** Review and hash programmer scripts; test all protected and unprotected update paths.

## 5. Readback differs from the programmer's final checksum
- **Issue:** Verification passes only before reset or shows a changed image after power cycle.
- **Debug:** Read back exact addresses while halted and running, then compare reset vector, option bytes, ECC/status, and image hash.
- **Cause:** The wrong execution region, relocation, ECC marking, or post-reset transform differs from direct programmer verification.
- **Fix:** Verify the exact runtime address and final boot state, reset option bytes, and ECC/transform settings to the approved manifest.
- **Prevent:** Make post-power-cycle hash/entry verification part of every programmer profile.

## 6. Programming works at the fixture bench but fails only for one station or cable lot
- **Issue:** A specific fixture, cable, programmer, or physical slot corrupts/loses programming while other units pass.
- **Debug:** Correlate failure by station, slot, programmer serial, cable lot, reset mode, and VREF/target rail waveform.
- **Cause:** Poor fixture contact, ground loop, programmer firmware, undervoltage, or excessive reset/waveform variance causes unreliable writes.
- **Fix:** Repair or recalibrate the fixture, isolate ground/level issues, and enforce verified programming profiles per programmer and board revision.
- **Prevent:** Audit fixture/cable revisions and add station health, continuity, and sample readback checks before production runs.

## 7. Protect operations leave a unit unusable after an update or recovery retry
- **Issue:** Repeated recovery or partial programming changes lock, option-byte, or credential state and prevents normal boot or debug recovery.
- **Debug:** Snapshot protection, option bytes, secure boot state, and lock history before and after each retry or recovery image.
- **Cause:** Recovery scripts overwrite one-time state or attempt programming in the wrong security mode without restoring fail-safe configuration.
- **Fix:** Reject protected or mismatched targets, use a signed recovery profile, and preserve/restore all security state explicitly.
- **Prevent:** Test one-time state, abort, retry, and recovery paths in a hardware matrix with no direct access to production secrets.

## 8. Programming fails at a sector or page boundary
- **Issue:** Most of the image verifies, but bytes near a boundary remain erased, retain old data, or fail on repeated programming.
- **Debug:** Compare requested address/length with erase-sector and program-page geometry, alignment rules, and the exact readback at both sides of the boundary.
- **Cause:** The programmer assumes byte-granular erase/write behavior, crosses a protected or differently sized sector, or does not preserve neighboring data during a partial-sector update.
- **Fix:** Align operations to the device geometry, use read-modify-erase-write only where safe, and verify that no unrelated region is erased.
- **Prevent:** Test exact boundary, one-byte-before, and one-byte-after cases against each supported flash device and programmer profile.

## 9. Flash programming succeeds but data is corrupted after a later erase/write
- **Issue:** A previously programmed region changes when an adjacent sector is updated or an erase operation runs.
- **Debug:** Snapshot neighboring sectors and protection boundaries before and after the operation; inspect erase command address, bank mapping, and device-specific aliasing.
- **Cause:** The erase range is calculated incorrectly, bank/sector numbering differs from the programmer's assumption, or adjacent data was not preserved during a sector rewrite.
- **Fix:** Correct the physical sector map and update procedure, preserve required neighboring contents, and verify the entire affected erase unit after programming.
- **Prevent:** Add erase-range checks and destructive boundary tests on representative hardware before releasing programming scripts.

## 10. Flash write appears successful but fails after reset
- **Issue:** Immediate verification passes, but the programmed value or image is invalid after power cycle.
- **Debug:** Confirm the device reports program-complete/ECC status, issue required readback/barriers, and verify data after a full power cycle at the actual execution address.
- **Cause:** The write was not fully committed, supply voltage dropped during programming, or the immediate read used a cache or programming buffer rather than nonvolatile contents.
- **Fix:** Respect program/erase timing and voltage requirements, wait for hardware completion, invalidate caches, and verify from flash after reset before marking the operation complete.
- **Prevent:** Test programming at minimum voltage and temperature corners with power interruption around completion and post-reset readback.
