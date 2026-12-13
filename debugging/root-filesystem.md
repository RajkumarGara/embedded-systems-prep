# Root Filesystem

## 1. Root mount fails
- **Issue:** The kernel cannot mount the configured root device, or userspace starts without the expected files and enters recovery.
- **Debug:** Read kernel/storage logs, boot arguments, partition UUID/LABEL, mount options, and filesystem device state.
- **Cause:** Wrong device/partition, storage timing, corruption, or filesystem/driver mismatch prevents mount.
- **Fix:** Correct boot/mount identity, wait for storage readiness, repair or restore a valid filesystem.
- **Prevent:** Verify root identity and mount in repeated boot and storage recovery tests.

## 2. Filesystem becomes read-only or full
- **Issue:** Writes fail, journal reports errors, or free space reaches zero.
- **Debug:** Check mount status, df/inodes, kernel messages, storage health, and write location.
- **Cause:** Disk/full inode, I/O error, journal/metadata fault, or remount policy is making storage unwritable.
- **Fix:** Recover logs/data, free bounded state, replace storage if degraded, and remount/repair safely.
- **Prevent:** Reserve filesystem headroom and alert on health/space thresholds.

## 3. Boot alternates between old and new root
- **Issue:** Otherwise identical boots load different root partitions, so service versions or configuration unexpectedly change between restarts.
- **Debug:** Compare UUID/LABEL, partition selection, boot arguments, overlay state, and mount result.
- **Cause:** Ambiguous device naming or fallback/overlay selection is changing the active root.
- **Fix:** Use stable identity and deterministic partition selection; remove stale fallbacks.
- **Prevent:** Validate root selection and update rollback in every boot test.

## 4. System loses logs or configuration during reboot
- **Issue:** A file appears writable during runtime but is missing or reverted after reboot because it was not stored durably.
- **Debug:** Check mount/overlay, filesystem sync, power-loss timing, and storage write logs.
- **Cause:** Data was not synced/committed, landed in volatile/overlay storage, or startup overwrote it.
- **Fix:** Place durable data in the intended persistent volume and sync only when required.
- **Prevent:** Test reboot/power-loss data durability and document volatile versus persistent paths.

## 5. Journal or remount-recovery delays or repeats on boot
- **Issue:** Boot waits during filesystem replay or the same metadata repair repeats every start.
- **Debug:** Read journal/recovery logs, mount timing, storage latency, power-loss sequence, and fsck result.
- **Cause:** Untimed writes or forced stop leaves replay/journal work unresolved; slow storage or large journal adds startup delay.
- **Fix:** Sync/quiesce cleanly before shutdown, repair under controlled maintenance, limit replay recovery scope, and restore storage if degraded.
- **Prevent:** Test power-loss replay and bound journal/repair time in normal boot qualification.

## 6. Overlay upper data hides or overwrites the lower root
- **Issue:** A service sees old/new files inconsistently or updates disappear after a remount/reboot.
- **Debug:** Inspect overlay lower/upper/work mounts, whiteouts, copy-up state, and the exact file path/device.
- **Cause:** Upper state belongs to a different root/boot or copy-on-write/whiteout semantics hide an expected lower file.
- **Fix:** Mount the intended overlay layers, reconcile upper data through a supported migration/cleanup path, and remove stale whiteouts or layers safely.
- **Prevent:** Define overlay lifecycle and test reboot, update, and cleanup from every supported root state.

## 7. Remount or partition resize corrupts availability
- **Issue:** Filesystem becomes read-only or disappears after a resize/remount/storage update.
- **Debug:** Compare partition/table, kernel block-device name, mount state, resize/FS log, and storage health.
- **Cause:** Partition/resize changes do not match filesystem geometry or remount while mounted leaves a live inconsistency.
- **Fix:** Quiesce data, back up, resize offline or through the supported online path, and remount only after a clean/valid state is confirmed.
- **Prevent:** Test resize/update paths in a disposable image and require post-mount metadata and health verification.

## 8. Root filesystem mounts but init cannot start
- **Issue:** The kernel mounts the expected root device, then reports that the init process is missing, not executable, or has an unavailable interpreter.
- **Debug:** Check the selected root path, `/sbin/init` target and permissions, executable architecture, dynamic loader, and required shared libraries from a recovery shell.
- **Cause:** The root image is incomplete, the init symlink or execute permissions are wrong, or the executable/loader does not match the target architecture.
- **Fix:** Restore a compatible init and its runtime dependencies, ensure the root mount is executable where required, and validate the image before activation.
- **Prevent:** Boot-test the exact production root image in an emulator or target and verify init plus critical libraries during image construction.

## 9. Application fails because a required mount is missing or late
- **Issue:** The OS reaches userspace, but services fail to read configuration or write data until a manual remount or restart.
- **Debug:** Inspect mount units/order, filesystem UUIDs, mount timeouts, service dependencies, and the actual path's backing device at service start.
- **Cause:** A service starts before its required filesystem is mounted, or an optional/missing device is treated as a valid empty directory on the root filesystem.
- **Fix:** Declare explicit mount dependencies and bounded device waits, then fail or enter a defined degraded mode if persistent storage is unavailable.
- **Prevent:** Boot-test with slow, missing, and renamed storage and verify services never write persistent state to an unintended root path.

## 10. Filesystem reports corruption after an unclean shutdown
- **Issue:** The next boot replays or repairs metadata, loses recent files, or refuses to mount after power loss.
- **Debug:** Capture storage health, filesystem errors, journal state, write-cache behavior, and shutdown timing; reproduce by removing power during controlled writes.
- **Cause:** Writes were not made durable before power removal, the storage device misreports completion, or the filesystem/device combination lacks the assumed power-loss guarantees.
- **Fix:** Use supported flush/barrier semantics, protect critical writes with transactional records, and replace failing storage rather than repeatedly forcing a mount.
- **Prevent:** Perform power-cut testing during writes and verify both filesystem integrity and application-level data recovery on the production medium.
