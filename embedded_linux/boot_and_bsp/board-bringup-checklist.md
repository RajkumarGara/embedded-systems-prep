# Board Bring-Up Checklist

## Purpose

This is a staged checklist for real bring-up and boot debugging.

Use it when a board is new, a new image was flashed, hardware changed, or the system stopped booting after integration changes.

## Mental Model

Do not debug boot as one big problem.

Treat bring-up as checkpoints:

1. power and reset
2. early loader
3. bootloader
4. kernel
5. root filesystem
6. init and user space

At each stage, ask two questions:

- what should I see if this stage succeeded?
- what is the next thing this stage must hand off to?

## Staged Checkpoints

### 1. Power-On / Reset

Expected:

- board powers correctly
- reset deasserts correctly
- serial console is electrically alive
- correct boot mode straps are selected

If missing:

- no output at all usually means power, reset, strap, oscillator, or UART setup issue

Checks:

- power rails present
- reset line behavior
- boot mode pins / straps
- correct UART port and baud rate

### 2. Early Boot / SPL

Expected:

- SPL or FSBL banner appears
- storage access begins
- DDR init completes

If missing:

- Boot ROM may not be finding the boot image
- SPL may be crashing during DDR or storage init

Checks:

- correct boot image on selected media
- board-specific DDR config
- clock and pinmux required for boot media

### 3. U-Boot Stage

Expected:

- U-Boot banner and prompt or autoboot countdown
- storage devices are visible
- kernel image and DTB can be loaded

If missing:

- SPL likely failed to load U-Boot

Checks:

- interrupt autoboot
- `printenv bootcmd bootargs`
- verify image files exist
- load kernel and DTB manually

### 4. Kernel Start

Expected:

- `Starting kernel ...`
- early kernel logs on the expected console
- memory and CPU initialization messages

If missing after U-Boot:

- wrong image type
- wrong load address
- wrong DTB
- wrong `console=` may hide logs

Checks:

- correct `booti` / `bootz` / `bootm`
- correct DTB
- `console=` in `bootargs`

### 5. Root Filesystem Mount

Expected:

- kernel detects storage
- rootfs device is found
- VFS mounts root filesystem

If missing:

- wrong `root=`
- wrong `rootfstype=`
- missing storage or filesystem support

Checks:

- root partition exists
- filesystem type matches image
- required drivers are built in if needed at boot time

### 6. Init / User Space

Expected:

- `/sbin/init` starts
- services or BusyBox init scripts begin
- login prompt, shell, or application stack appears

If missing:

- missing init binary
- broken startup scripts or systemd units
- rootfs is incomplete

Checks:

- use `init=/bin/sh`
- verify `/sbin/init` exists
- inspect service failures from logs

## Quick Bring-Up Checklist

- Serial console connected and correct baud rate confirmed
- Boot source and image placement confirmed
- SPL banner visible
- U-Boot prompt reachable
- Kernel and DTB load manually from expected storage
- Bootargs checked
- Kernel logs visible on expected UART
- Rootfs mounts successfully
- Init starts and basic shell or service stack appears

## Debugging Approach

Use the first missing checkpoint, not the last failing symptom.

Example:

- If you never see kernel logs, do not start by debugging systemd.
- If the rootfs never mounts, do not start by debugging application binaries.
- If U-Boot cannot load files, do not start by changing kernel config.

## Interview-Ready Summary

For board bring-up I work in staged checkpoints: power/reset, SPL, U-Boot, kernel start, rootfs mount, and init. At each stage I check for the expected output and treat the first missing checkpoint as the real failure boundary. That keeps debugging local instead of mixing bootloader, kernel, filesystem, and application problems together.