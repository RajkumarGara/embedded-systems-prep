# Device Tree

## 1. Linux board does not enumerate a peripheral
- **Issue:** Driver loads but device is absent or probe returns ENODEV.
- **Debug:** Inspect DT source, resolved DT, boot logs, compatible strings, status, and resource properties.
- **Cause:** Node name/status, compatible, bus address, or dependency is inconsistent with the driver or hardware.
- **Fix:** Correct the node and properties, preserve required dependencies, and rebuild/install the matching DTB.
- **Prevent:** Keep DTS and DTB generated together and boot-test every board variant.

## 2. Wrong pin, clock, or interrupt is assigned
- **Issue:** Peripheral uses a pin or resource owned by another device.
- **Debug:** Decode DT pinctrl, clocks, IRQ, and bus resource maps; compare with the schematic.
- **Cause:** Pinmux/clock/interrupt numbers or phandle references in DT do not match hardware or SoC bindings.
- **Fix:** Correct cells and phandles and disable conflicting default state; reboot and recheck ownership.
- **Prevent:** Validate DT resources with pinmux and interrupt tools against schematic maps.

## 3. DT change has no effect
- **Issue:** Running system shows old properties or nodes.
- **Debug:** Compare installed DTB, kernel DTB path/boot argument, hardware revision, and overlays.
- **Cause:** Wrong artifact, bootloader handoff, overlay merge, or firmware overwrites the active DT.
- **Fix:** Install/load the correct DTB or overlay in the boot path and verify by reading /proc/device-tree or /sys/firmware.
- **Prevent:** Display DT hash/build ID in boot logs and package DT with kernel releases.

## 4. Reserved memory or data transfer range overlaps
- **Issue:** Boot memory or peripheral memory is corrupted or initialization fails.
- **Debug:** Inspect memory regions, DT reserved-memory nodes, kernel map, and actual peripheral base/buffer settings.
- **Cause:** Address ranges or alignment overlap, or a region is not marked correct/no-map/cacheable.
- **Fix:** Allocate non-overlapping aligned ranges and match DT and driver memory attributes.
- **Prevent:** Centralize memory map ownership and validate overlaps during boot.

## 5. DT overlay enables a resource that conflicts with another node
- **Issue:** Boot succeeds but a device is missing or behaves as a shared/owned resource is lost after an overlay.
- **Debug:** Resolve base DT plus overlays and compare pinctrl, clocks, interrupts, GPIO, buses, and status for all nodes.
- **Cause:** Overlay merge changes status or ownership without removing a base-board default or another device remains enabled.
- **Fix:** Correct overlay status and remove or disable conflicting base resources; rebuild and install the final resolved DT.
- **Prevent:** Test every overlay/board combination and validate the resolved resource ownership, not source text only.

## 6. Bootloader and kernel report different DT assumptions
- **Issue:** Bootloader setup works, but kernel devices or memory differ from the intended board state.
- **Debug:** Record the DTB address/size, selected boot argument, hardware ID, and /chosen properties at bootloader and kernel entry.
- **Cause:** Bootloader passes an old/overwritten DTB or the kernel chooses a fallback; board identity maps to the wrong DT asset.
- **Fix:** Pass a verified DTB through the canonical boot path, reject mismatched hardware identity, and expose the loaded DT hash in logs.
- **Prevent:** Package DT identity with kernel/artifact metadata and validate it for all boot modes and recovery updates.

## 7. Runtime overlay restores stale resources after suspend or module removal
- **Issue:** A peripheral works after boot but stops after resume or after another overlay is removed, despite the base DT remaining unchanged.
- **Debug:** Record live-tree node/status changes, resource ownership, module dependencies, and probe/remove/suspend traces.
- **Cause:** Overlay application/removal is out of order or a base/overlay property is reapplied incompletely during resume or unbind.
- **Fix:** Use deterministic overlay order and dependency-safe apply/remove sequences; reapply only when live runtime state matches the intended DT.
- **Prevent:** Regression-test overlays across boot, suspend/resume, hotplug, and module unload/load sequences.
