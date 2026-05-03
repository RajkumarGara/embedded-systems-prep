# Read-Only RootFS Patterns

## Purpose

This note explains why embedded Linux systems often use a read-only root filesystem and how writable state is handled safely.

This matters in products because power loss, flash wear, and field reliability are much bigger concerns than in a desktop Linux system.

## Mental Model

A read-only rootfs protects the base system image from accidental or corrupted writes.

The system is split into two kinds of data:

- immutable system image
- writable runtime or persistent data

Think of it like firmware plus data partitioning, but applied to Linux user space.

## ASCII View

```text
Flash / eMMC
|
+-- rootfs (read-only)
|    +-- /bin
|    +-- /sbin
|    +-- /lib
|    +-- /etc   (sometimes overlaid)
|
+-- data partition (read-write)
     +-- logs
     +-- configs
     +-- application state
```

Sometimes an overlay is used so the system sees a writable merged view.

## Key Concepts

### Why use read-only rootfs

- safer against sudden power loss
- reduces corruption risk
- easier rollback and update strategy
- protects known-good base image

### Common patterns

#### 1. Fully read-only rootfs

- base image never changes at runtime
- writable data goes to separate partition

#### 2. Overlayfs pattern

- lower layer is read-only image
- upper layer is writable storage
- merged filesystem looks writable to applications

#### 3. Read-only rootfs plus bind mounts

- specific paths such as `/var` or `/etc/app/` mapped to writable storage

## Real Examples

### Kernel mount output

```text
VFS: Mounted root (squashfs filesystem) readonly on device 31:4.
```

### Inspect mount state

```sh
mount | grep ' on / '
mount | grep overlay
mount | grep '/var '
```

### Example overlay concept

```text
lowerdir=/ro-rootfs
upperdir=/data/overlay/upper
workdir=/data/overlay/work
merged=/
```

## Common Failure Scenarios

### System boots, but configs cannot be saved

Likely causes:

- app writes to read-only path
- expected writable mount not present
- overlay not mounted

### Logs disappear after reboot

Likely causes:

- `/var/log` backed by tmpfs only
- persistent partition not mounted

### System becomes inconsistent after update

Likely causes:

- overlay contents incompatible with new base image
- stale writable configuration on top of updated rootfs

## Debugging Approach

1. Confirm whether rootfs is intentionally read-only.
2. Check where writable state is expected to live.
3. Inspect overlay or bind mounts.
4. Verify persistence across reboot.

Useful checks:

```sh
mount
df -h
touch /tmp/test
touch /etc/test
ls /data
```

If `/etc` should be writable in practice, verify whether that is through overlay or a bind-mounted writable directory, not by assuming the rootfs itself is read-write.

## Interview-Ready Summary

A read-only root filesystem is common in embedded Linux because it improves reliability and makes updates safer. The usual design is to keep the base system image immutable and store writable state such as logs, configuration, and runtime data in a separate writable area or an overlayfs upper layer. When debugging, I first check mount layout and persistence strategy before blaming the application.