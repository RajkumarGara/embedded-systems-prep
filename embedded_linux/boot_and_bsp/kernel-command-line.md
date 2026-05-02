# Kernel Command Line

## Purpose

This note covers the kernel command line, usually passed through U-Boot as `bootargs`.

In real work, many Linux boot failures are not kernel code bugs. They are wrong `bootargs`.

## Mental Model

The kernel command line is a string of parameters passed from the bootloader to the kernel.

It tells the kernel things such as:

- where to print logs
- where to find the root filesystem
- what filesystem type to expect
- which init program to start

In bare metal terms, this is similar to passing startup configuration into your firmware before the application logic runs.

## Key Concepts

### `console=`

Controls which console device receives kernel output.

Example:

```text
console=ttyS0,115200
```

If this is wrong, the kernel may still boot but you will not see logs on the UART you are watching.

### `root=`

Tells the kernel which device contains the root filesystem.

Examples:

```text
root=/dev/mmcblk0p2
root=/dev/nfs
root=PARTUUID=12345678-02
```

If this is wrong, the kernel may panic when trying to mount root.

### `rootfstype=`

Tells the kernel the expected root filesystem type.

Examples:

```text
rootfstype=ext4
rootfstype=squashfs
rootfstype=ubifs
```

If wrong, mount may fail even if `root=` points to the correct device.

### `init=`

Overrides the first user-space program.

Examples:

```text
init=/sbin/init
init=/bin/sh
```

Useful for recovery and debugging. `init=/bin/sh` is a common emergency path when normal startup is broken.

## Real Examples

### Normal eMMC Boot Example

```text
console=ttyS0,115200 root=/dev/mmcblk0p2 rw rootfstype=ext4 rootwait
```

Interpretation:

- logs on `ttyS0` at `115200`
- rootfs is on second partition of eMMC/SD
- mount read-write
- filesystem is `ext4`
- wait for storage to appear before failing

### Recovery Shell Example

```text
console=ttyS0,115200 root=/dev/mmcblk0p2 rw rootfstype=ext4 init=/bin/sh
```

Useful when init scripts or service startup are broken.

### NFS Root Example

```text
console=ttyS0,115200 root=/dev/nfs nfsroot=192.168.1.10:/exports/rootfs,v3,tcp ip=dhcp init=/sbin/init
```

## How The Kernel Uses Bootargs

Simplified flow:

1. bootloader passes `bootargs`
2. kernel parses early arguments
3. console is configured
4. root device and rootfs settings are used during mount
5. kernel starts init, using `init=` if provided

## Common Failure Scenarios

### No Logs On UART

Likely causes:

- wrong `console=` device name
- wrong baud rate
- board uses a different UART than expected

Typical symptom:

- U-Boot logs appear, then `Starting kernel ...` and silence

### Kernel Panic During Rootfs Mount

Likely causes:

- wrong `root=`
- wrong `rootfstype=`
- missing storage driver or filesystem support in kernel

Typical log:

```text
VFS: Cannot open root device "mmcblk0p2" or unknown-block(0,0): error -6
Kernel panic - not syncing: VFS: Unable to mount root fs on unknown-block(0,0)
```

### Init Not Found

Likely causes:

- wrong `init=`
- `/sbin/init` missing from rootfs

Typical log:

```text
Run /sbin/init as init process
Failed to execute /sbin/init
Kernel panic - not syncing: No working init found.
```

## Debugging Approach

1. Check `printenv bootargs` in U-Boot.
2. Verify the console device matches the board UART.
3. Verify `root=` matches the actual storage device and partition.
4. Verify the kernel supports that storage and filesystem early enough.
5. Use `init=/bin/sh` to separate init problems from mount problems.

Useful U-Boot check:

```text
=> printenv bootargs
=> setenv bootargs 'console=ttyS0,115200 root=/dev/mmcblk0p2 rw rootfstype=ext4 init=/bin/sh'
=> booti ${kernel_addr_r} - ${fdt_addr_r}
```

## Interview-Ready Summary

The kernel command line is passed from the bootloader to the kernel and controls early runtime behavior such as console output, root filesystem location, filesystem type, and the init process. In practice I check `console=`, `root=`, `rootfstype=`, and `init=` first when Linux boots incorrectly, because a bad kernel command line can look like a kernel or filesystem bug even when the fix is just in `bootargs`.