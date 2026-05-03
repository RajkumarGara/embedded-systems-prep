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

## Notes In This Folder

- [root-filesystem-basics.md](root-filesystem-basics.md): what the root filesystem is, what it contains, and what breaks when it is wrong
- [init-systems-overview.md](init-systems-overview.md): what happens after the kernel mounts rootfs and how user space actually starts
- [systemd-basics.md](systemd-basics.md): practical `systemd` usage for startup debugging, service state, and unit inspection
- [read-only-rootfs-patterns.md](read-only-rootfs-patterns.md): why products use read-only rootfs designs and how writable state is handled safely
- [persistent-storage-layout.md](persistent-storage-layout.md): how to separate system image, configuration, logs, and runtime data on target storage

## Coverage Status

This folder has enough starter content for a strong working foundation.

What it already covers well:

- root filesystem purpose and layout
- handoff from kernel to init
- practical `systemd` debugging
- read-only rootfs design patterns
- persistent data and storage layout thinking

What can be added later if needed:

- BusyBox init specifics
- A/B update layouts and rollback patterns
- factory reset and recovery partition design
- log rotation and field diagnostics strategy