# Flash Programming

## 1. Erase or write fails
- **Issue:** Programming tool reports timeout, verification error, or no response.
- **Debug:** Check supply/clock/reset, flash option bytes/security, range alignment, and tool/progress logs.
- **Cause:** Voltage/clock, protection, invalid range/alignment, or erase/write policy is blocking programming.
- **Fix:** Restore safe rail/reset, unlock only authorized regions, and align erase/write operations to flash rules.
- **Prevent:** Package memory maps and option-byte requirements with every programmer profile.

## 2. Verification passes but application is wrong
- **Issue:** Uploaded bytes match yet boot or behavior differs.
- **Debug:** Compare image, load address, boot headers, option bytes, and vector table; reset and read back after power cycle.
- **Cause:** Wrong address/format or runtime relocation/execution setting is using a different image.
- **Fix:** Fix mapping and image format, set the correct boot/entry address, and restore option bytes.
- **Prevent:** Automate hash, entry, and option-byte verification after programming.

## 3. Flash becomes unreliable over time
- **Issue:** Reads change or writes fail after many cycles or heat exposure.
- **Debug:** Count erase cycles, temperature, ECC/status, and read/retention margins.
- **Cause:** Endurance/retention limit, wear imbalance, or voltage/temperature is degrading flash.
- **Fix:** Replace or reprogram as supported, improve wear leveling, and reduce write frequency.
- **Prevent:** Track cycles and temperature; reserve margins and lifecycle telemetry.

## 4. Debug or field update restores protected state unexpectedly
- **Issue:** Security, option, or lock state differs after programming.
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
