# Root Filesystem Basics

## Purpose

This note explains what the root filesystem is, what it contains, and why it matters when bringing up or debugging an embedded Linux system.

In real work, many Linux problems are not kernel problems. The kernel may boot correctly, but the system still fails because the root filesystem is incomplete, mounted incorrectly, or structured wrong for the product.

## Mental Model

In bare metal, your firmware image often contains everything the CPU needs to run your application.

In embedded Linux, the kernel is only part of the system. After the kernel starts, it must mount a root filesystem that contains:

- init
- shell and utilities
- libraries
- configuration files
- services
- application binaries

Think of the root filesystem as the operating environment that user space lives inside.

## ASCII View

```text
Reset
  -> Bootloader
  -> Kernel
  -> Mount root filesystem
       |
       +-- /sbin/init
       +-- /bin/
       +-- /lib/
       +-- /etc/
       +-- /usr/
       +-- /dev/
       +-- /proc/
       +-- /sys/
       +-- your applications
```

If the kernel cannot mount this filesystem, Linux cannot reach normal user space.

## Key Concepts

### What “root filesystem” means

The root filesystem is the top-level filesystem mounted at `/`.

It may live on:

- eMMC or SD card
- NAND or NOR flash
- initramfs
- NFS for development

### Essential directories

You do not need to memorize every Linux directory, but these matter early:

- `/sbin` for init and system binaries
- `/bin` for user commands and shells
- `/lib` or `/lib64` for shared libraries
- `/etc` for configuration
- `/dev` for device nodes
- `/proc` and `/sys` for kernel and device information
- `/usr` for a large part of user-space software
- `/var` for runtime state, logs, spool, caches

### Static vs pseudo filesystems

Some paths come from the rootfs image itself, others are mounted by the kernel or init:

- static content: `/bin`, `/etc`, `/usr`
- pseudo filesystems: `/proc`, `/sys`, often `/dev` via devtmpfs

### Root filesystem types you will see

- `ext4`: common for eMMC, SD, generic block storage
- `squashfs`: compressed read-only image
- `ubifs`: common on raw NAND
- `initramfs`: rootfs packaged into or loaded with the kernel

## Real Examples

### Kernel log when rootfs mounts correctly

```text
VFS: Mounted root (ext4 filesystem) readonly on device 179:2.
Run /sbin/init as init process
```

### Kernel panic when rootfs is wrong or missing

```text
VFS: Cannot open root device "mmcblk0p2" or unknown-block(0,0): error -6
Kernel panic - not syncing: VFS: Unable to mount root fs on unknown-block(0,0)
```

### Inspect rootfs layout from a running system

```sh
mount | grep ' on / '
ls /
ls /sbin
ls /etc
cat /proc/cmdline
```

## Common Failure Scenarios

### Root device exists, but mount fails

Likely causes:

- wrong `root=` value
- wrong `rootfstype=`
- filesystem corruption
- missing filesystem support in kernel

### Rootfs mounts, but init fails

Likely causes:

- `/sbin/init` missing
- wrong shared libraries
- incomplete image contents

### System boots, but key commands are missing

Likely causes:

- incomplete package set
- BusyBox config missing expected applets
- image composition issue in Yocto or Buildroot

## Debugging Approach

1. Confirm what the kernel thinks the root device is.
2. Confirm what filesystem type it expects.
3. Check whether the required driver and filesystem support are available early enough.
4. If rootfs mounts, check whether `/sbin/init` and required libraries exist.

Useful checks:

```sh
cat /proc/cmdline
mount
ls -l /sbin/init
ldd /sbin/init
```

If system boot is badly broken, use `init=/bin/sh` to separate rootfs mount issues from init/service issues.

## Interview-Ready Summary

The root filesystem is the user-space environment mounted at `/` after the kernel starts. It contains init, libraries, configuration, device nodes, and applications. In embedded Linux, many failures come from wrong root device selection, wrong filesystem type, missing packages, or incomplete image contents, so I always separate “kernel booted” from “system is actually usable.”