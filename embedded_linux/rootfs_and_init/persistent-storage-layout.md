# Persistent Storage Layout

## Purpose

This note explains how to think about persistent data on an embedded Linux target.

In real products, getting persistence wrong causes corrupted configs, lost logs, update issues, and fragile field behavior.

## Mental Model

Not all data should live in the same place.

Split storage by purpose:

- boot artifacts
- base rootfs
- application data
- logs
- update slots if used

In bare metal terms, this is similar to separating code flash, configuration flash, and runtime data regions.

## ASCII Example

```text
eMMC / NAND layout

+-------------------+
| bootloader        |
+-------------------+
| kernel / DTB      |
+-------------------+
| rootfs A          |
+-------------------+
| rootfs B          |   optional for A/B update schemes
+-------------------+
| persistent data   |
+-------------------+
| logs / cache      |
+-------------------+
```

## Key Concepts

### Data types to separate

- immutable system image
- persistent configuration
- logs and diagnostics
- temporary runtime state
- update metadata

### Why separation matters

- updates should not destroy user configuration by accident
- logs may need rotation and cleanup
- temporary state should not fill persistent partitions
- product recovery is easier when critical system image and user data are separated

### Typical writable locations

- `/var`
- `/data`
- application-specific directories such as `/data/app/`

## Real Examples

### Inspect storage and mounts

```sh
lsblk
blkid
mount
df -h
```

### Example interpretation

```text
mmcblk0p1  boot
mmcblk0p2  rootfs
mmcblk0p3  data
```

Then:

- `mmcblk0p2` may mount at `/`
- `mmcblk0p3` may mount at `/data`

## Common Failure Scenarios

### Persistent config is lost after reboot

Likely causes:

- config stored in tmpfs or read-only rootfs path
- persistent partition never mounted
- wrong mount point used by application

### Logs consume all storage

Likely causes:

- no rotation strategy
- logs stored in a small persistent partition
- debug logging left enabled in production

### Update breaks old configuration

Likely causes:

- schema mismatch between old config and new software
- writable overlay still contains stale files

## Debugging Approach

1. Identify which partition or path is supposed to hold persistent data.
2. Verify that it is mounted where the application expects it.
3. Reboot and confirm that writes survive.
4. Separate persistent data bugs from rootfs bugs.

Useful checks:

```sh
mount | grep data
touch /data/testfile
sync
reboot
ls /data/testfile
```

## Interview-Ready Summary

In embedded Linux, I treat persistent storage as a layout problem, not just a file problem. I separate immutable system content from writable configuration, runtime data, and logs so updates and failures are easier to manage. When debugging persistence problems, I first verify the mount layout, actual storage device, and whether the application is writing to the path I think it is.