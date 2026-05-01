# Root Filesystem And Init

This folder covers how the system layout, init flow, and service startup work in embedded Linux.

## Focus Areas

- Root filesystem structure and essential directories
- BusyBox and minimal userland composition
- Init systems: BusyBox init and systemd at a practical level
- Services, startup ordering, targets, units, and init scripts
- Read-only rootfs patterns, overlayfs, and persistent storage design
- Filesystem choices such as ext4, squashfs, and ubifs

## Why This Matters

Many real issues in embedded Linux are not kernel problems. They are service-startup, packaging, filesystem-layout, or persistence-design problems. Understanding the rootfs and init flow is essential for system behavior.

## Common Problems

- System boots but required service never starts
- Root filesystem mounts read-only unexpectedly or fails to mount
- Persistent data is lost after reboot
- Wrong init system assumptions lead to broken startup scripts
- Files expected by the application are missing from the image

## Suggested Notes

- `root-filesystem-basics.md`
- `init-systems-overview.md`
- `systemd-basics.md`
- `read-only-rootfs-patterns.md`
- `persistent-storage-layout.md`

## Practical Questions To Answer

- What happens after the kernel mounts the root filesystem?
- How does a service get started at boot?
- When should a system use read-only rootfs plus overlay storage?