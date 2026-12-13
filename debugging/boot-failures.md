# Boot Failures

## 1. Device stops before kernel or operating system output
- **Issue:** No console output or boot loader prompt appears after reset.
- **Debug:** Capture reset reason, early UART output, boot source, and storage read activity.
- **Cause:** Boot ROM did not select or read a valid boot image, or clock/power sequencing failed before board code ran.
- **Fix:** Set the correct boot source and strap, repair media/power faults, and restore a known-valid boot image.
- **Prevent:** Verify boot-strap map and recovery image during board bring-up and manufacturing test.

## 2. Boot works intermittently from reset
- **Issue:** Cold reset sometimes fails but warm reset or a retry succeeds.
- **Debug:** Compare reset reason, rail voltage, clock, storage response, and timing at 1 KHz or slower until the delay is visible.
- **Cause:** Supply or clock stabilization is too short, storage is late, or reset release is not consistently sequenced.
- **Fix:** Add release margins, extend stabilization, and wait for device-ready signals before access.
- **Prevent:** Define reset timing budgets and test cold/warm/reset cycling across voltage and temperature.

## 3. Kernel boots but application or service does not start
- **Issue:** Console login works while an application or service remains missing.
- **Debug:** Read journal/system logs, service status, mounts, environment, permissions, and dependency readiness.
- **Cause:** A dependency, missing file, invalid configuration, permission, or mount failure is stopping startup.
- **Fix:** Repair the artifact or configuration, add correct dependencies and ordering, and use fail-fast startup logs.
- **Prevent:** Use staged boot checks and test every required service in a clean, repeated boot cycle.

## 4. Boot succeeds with stale or wrong configuration
- **Issue:** Device runs an old partition, feature set, or device configuration.
- **Debug:** Record partition/boot arguments, environment variables, checksums, and the active device-tree or configuration source.
- **Cause:** A bootloader variable, fallback partition, cache, or merge step is overriding the intended image.
- **Fix:** Restore canonical variables, invalidate stale data, and make selection deterministic and reversible.
- **Prevent:** Audit boot variables and configuration after updates and recovery tests.

## 5. Device boots only after a manual retry or power cycle
- **Issue:** One reset or update leaves no OS, but a second reset succeeds.
- **Debug:** Capture each reset reason, boot source, storage ready, clock/rail state, and bootloader stage time before and after the retry.
- **Cause:** Startup is issued before delayed clock/storage/rail readiness or one boot state is retained after a partial update.
- **Fix:** Add ready-state waits and bounded fallback/recovery, and validate boot variables/partition state before selecting an image.
- **Prevent:** Cycle cold/warm/reset/power-loss starts across voltage and temperature and require one deterministic boot result.

## 6. Kernel starts but essential hardware never comes up
- **Issue:** Console and services work, but storage, network, or a peripheral is absent.
- **Debug:** Compare kernel log probe deferrals/errors, DT/firmware node, dependency state, and hardware reset/clock/rail readiness.
- **Cause:** Probe dependency timing or resource configuration is wrong; a physical reset/clock/rail fault is a separate branch.
- **Fix:** Correct DT/resources and dependency ordering, wait for readiness, and restore the affected rail/reset/clock before probe.
- **Prevent:** Boot-test board variants and remove one required dependency at a time in a startup fault matrix.

## 7. Recovery or maintenance boot becomes the normal boot
- **Issue:** The device repeatedly enters rescue, fallback, or recovery mode.
- **Debug:** Read boot counter, mode/fallback variables, image validity, watchdog/reset history, and service acceptance logs.
- **Cause:** Acceptance or health state never commits or reset/recovery variables are not cleared after success.
- **Fix:** Commit only after explicit acceptance, clear one-shot recovery mode after a successful/approved recovery, and retain fallback for real failure.
- **Prevent:** Test update, timeout, watchdog, service-health, and manual recovery combinations end to end.

## 8. Kernel starts but panics before mounting the root filesystem
- **Issue:** Bootloader output is normal and kernel messages appear, but the system panics or reports that no usable root device exists.
- **Debug:** Capture the full early console, `root=` argument, initramfs contents, storage-driver probe order, and partition identifiers; confirm the root device is visible before mount.
- **Cause:** The kernel command line selects the wrong device, the required storage/filesystem driver is unavailable early enough, or the root image is missing or incompatible.
- **Fix:** Correct the boot argument and image pairing, include required early drivers in the kernel or initramfs, and verify the selected partition has a valid filesystem.
- **Prevent:** Test kernel and root-image combinations from a clean flash and preserve early-console logs in automated boot tests.

## 9. Bootloader cannot find the expected image after an update
- **Issue:** An update completes, but the next boot falls back, reports an invalid image, or selects an older slot.
- **Debug:** Compare slot metadata, image length/hash/signature, bootloader environment, and update commit markers before and after the first reboot.
- **Cause:** Image data and slot metadata are committed in the wrong order, the bootloader rejects a format/security version, or a power loss left a partial update marked active.
- **Fix:** Write and verify the inactive image first, commit slot metadata atomically only after validation, and preserve a known-good fallback until acceptance.
- **Prevent:** Interrupt power at each update stage and verify recovery, slot selection, and rollback on every supported bootloader version.

## 10. Boot console stops at a repeatable point with no later output
- **Issue:** Every boot ends at the same message or silence, making it unclear whether the system is hung or output moved to another console.
- **Debug:** Check console device and baud, kernel log level, early-console configuration, boot arguments, and progress through the next boot stage using a second signal such as a GPIO or watchdog trace.
- **Cause:** The system may be blocked in a driver/init stage, but a console handoff, disabled log level, or wrong serial route can create the same apparent symptom.
- **Fix:** Restore the correct early and runtime console settings, add stage markers around the suspected transition, and bound waits in the blocking initialization path.
- **Prevent:** Validate console handoff across bootloader, kernel, and userspace and retain a non-console progress indicator for early-boot failures.
