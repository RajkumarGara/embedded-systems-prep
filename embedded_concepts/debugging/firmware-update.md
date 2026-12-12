# Firmware Update Failures

## 1. Update cannot begin
- **Issue:** Downloader reports no bootloader, signature, or media error.
- **Debug:** Check boot mode, transport, version policy, available space, and update logs.
- **Cause:** Mode, signing/key, version gate, or storage/transport prerequisite is rejecting the image.
- **Fix:** Enter the supported update mode and prepare a compatible, signed, complete image with enough free space.
- **Prevent:** Validate update prerequisites and provide recovery mode in production builds.

## 2. Power loss interrupts update
- **Issue:** Device reboots with a missing or corrupt application.
- **Debug:** Capture reset timing, image validity, active partition, and write progress.
- **Cause:** Update writes in place or lacks atomic commit/rollback handling.
- **Fix:** Use A/B or backup images, write and validate inactive data, then switch and commit safely.
- **Prevent:** Test power-loss at every update phase and retain a known-good image.

## 3. Update applies but service fails
- **Issue:** New image boots but startup or a critical feature fails.
- **Debug:** Compare logs, app compatibility, configuration migration, and rollback counters.
- **Cause:** Configuration/data or dependency compatibility changed without a valid migration or rollback.
- **Fix:** Migrate configuration safely, repair dependencies, and roll back if acceptance criteria fail.
- **Prevent:** Run upgrade tests across every supported prior version and data schema.

## 4. Only some units update successfully
- **Issue:** Failure correlates with model, revision, storage type, or region.
- **Debug:** Compare board ID, partition layout, hardware capabilities, image variant, and transport logs.
- **Cause:** Variant mapping or hardware-specific package assumptions are mismatched.
- **Fix:** Select the image and partition layout by verified hardware identity and reject unsupported combinations.
- **Prevent:** Test package-to-board identity and distribution coverage in manufacturing and lab fleets.

## 5. Update rolls back even though validation passed
- **Issue:** The bootloader or health monitor rejects a valid new image after the first run.
- **Debug:** Read acceptance counter, boot timeout, watchdog/reset, service health, and rollback reason across the activation cycle.
- **Cause:** Commit criteria are too generic or the health gate cannot distinguish a real app fault from startup timing/config compatibility.
- **Fix:** Define narrow startup acceptance checks, commit only after stable health and configuration, and restore a known-good image for failed gates.
- **Prevent:** Exercise update acceptance and rollback under cold, warm, reset, watchdog, and dependency-failure conditions.

## 6. Resume or recovery leaves a partial update record
- **Issue:** The device alternates partitions or reenters an interrupted update after reset.
- **Debug:** Compare update state, generation/sequence, partition validity, boot counter, and last committed block.
- **Cause:** State and image versions are committed separately or recovery chooses fallback by a non-monotonic flag.
- **Fix:** Commit image and state atomically, advance generation only after validation, and resume or resume-from-fallback deterministically.
- **Prevent:** Test power loss at metadata, payload, activation, and acceptance boundaries with a full state trace.

## 7. Update is accepted but device configuration or model identity is not migrated
- **Issue:** The new image boots and updates its code, but calibration, feature flags, or model-specific limits remain from an incompatible old layout.
- **Debug:** Log schema/version, migration result, effective configuration, board/model identity, and boot state before and after activation.
- **Cause:** Firmware assumes a new layout or key set, while update payloads preserve old unversioned records or miss device-specific migration.
- **Fix:** Validate compatibility before commit and run deterministic, backed-up migration only after activation health checks pass.
- **Prevent:** Test update matrices across old/new schema and model/revision combinations, including abort and rollback.
