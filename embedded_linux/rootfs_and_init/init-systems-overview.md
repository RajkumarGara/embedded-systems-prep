# Init Systems Overview

## Purpose

This note explains what happens after the kernel mounts the root filesystem and how user space actually starts.

For someone from bare metal, this is one of the biggest mindset changes: after Linux boots, there is still another orchestration layer deciding what starts and in what order.

## Mental Model

After the kernel is done with early system setup, it starts the first user-space process.

Usually:

```text
Kernel -> /sbin/init -> services -> applications
```

The init system is the parent of the user-space boot flow.

If init is broken, the kernel may be fine but the system still looks dead or incomplete.

## Key Concepts

### PID 1

The first user-space process is special.

- usually `/sbin/init`
- process ID is 1
- responsible for starting the rest of the system
- responsible for reaping orphaned child processes

### Common init systems in embedded Linux

- BusyBox init: small and simple
- `systemd`: feature-rich, dependency-aware, common in larger Linux systems
- custom init or lightweight frameworks in some products

### What init is responsible for

- mounting late filesystems if needed
- starting device management and services
- launching application daemons
- handling runlevels, targets, or service states depending on the init system

## ASCII View

```text
Kernel mounted rootfs
        |
        v
    /sbin/init
        |
        +-- device manager
        +-- network services
        +-- logging services
        +-- application daemons
        +-- shell / login / console
```

## Real Examples

### Kernel log showing init start

```text
Run /sbin/init as init process
```

### If init is missing

```text
Run /sbin/init as init process
Failed to execute /sbin/init
Kernel panic - not syncing: No working init found.
```

### Force a shell instead of normal init

From U-Boot:

```text
=> setenv bootargs 'console=ttyS0,115200 root=/dev/mmcblk0p2 rw rootfstype=ext4 init=/bin/sh'
=> booti ${kernel_addr_r} - ${fdt_addr_r}
```

This is useful when normal startup is broken and you want a recovery shell.

## Common Failure Scenarios

### Kernel boots but nothing useful starts

Likely causes:

- init binary missing
- wrong `init=`
- broken startup configuration
- service dependency issue

### System reaches shell manually but not normal application stack

Likely causes:

- init scripts missing
- systemd unit failures
- wrong target or startup sequencing

### System partially starts, then hangs

Likely causes:

- blocking startup script
- broken service dependency
- waiting on unavailable hardware or network

## Debugging Approach

1. Confirm that the kernel mounted rootfs successfully.
2. Confirm what init program the kernel is trying to start.
3. If needed, boot with `init=/bin/sh` to bypass normal startup.
4. Once in the system, inspect which init system is being used.

Useful checks:

```sh
ps -p 1 -o pid,comm,args
ls -l /sbin/init
cat /proc/cmdline
```

If PID 1 is not what you expect, that changes how you debug the rest of the system.

## Interview-Ready Summary

After the kernel mounts the root filesystem, it starts the first user-space process, usually `/sbin/init`. That process becomes PID 1 and is responsible for launching services and application startup. In practice, if Linux boots but the product does not come up, I check whether the rootfs mounted, what init program was started, and whether I can use `init=/bin/sh` to separate init issues from deeper kernel or filesystem problems.