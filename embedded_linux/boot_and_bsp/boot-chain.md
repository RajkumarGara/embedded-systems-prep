# Boot Chain

## Purpose

This note gives you the minimum boot-flow model needed to debug board bring-up and explain embedded Linux startup in interviews.

In real work, boot failures are rarely mysterious. They usually fail at one specific stage. Your job is to identify that stage fast.

## Mental Model

In bare metal, your firmware often starts close to reset and owns the whole machine.

In embedded Linux, startup is split across stages:

- fixed code in silicon starts first
- a tiny loader initializes enough hardware to load a bigger bootloader
- the bootloader loads the kernel and device tree
- the kernel initializes drivers and mounts the root filesystem
- init starts services and applications

Think of it as a relay race: each stage only has to do enough work to hand control to the next one.

## Timeline Diagram

```text
Reset
  |
  v
Boot ROM
  |
  | loads
  v
SPL / FSBL
  |
  | initializes DDR / clocks / storage enough for next stage
  v
U-Boot
  |
  | loads kernel image + DTB (+ initramfs if used)
  | sets bootargs
  v
Linux Kernel
  |
  | probes drivers, mounts rootfs, starts /sbin/init
  v
Init
  |
  | starts services / targets / init scripts
  v
User Space
```

## Key Concepts

### 1. Reset And Boot ROM

- CPU starts at a fixed reset vector.
- Boot ROM is vendor code burned into the SoC.
- It selects a boot source such as eMMC, SD, QSPI, NAND, or UART/USB recovery.
- It usually loads a small first-stage image into on-chip SRAM.

What it does not do:

- full Linux bring-up
- complex driver probing
- full DDR training on many platforms

### 2. SPL Or FSBL

- SPL means Secondary Program Loader.
- Some vendors call it FSBL, first-stage bootloader, or similar.
- Its job is to initialize enough hardware to load U-Boot proper.

Typical responsibilities:

- DDR init
- clock init
- pinmux needed for boot media
- loading U-Boot from flash or storage

If DDR is broken, you often never reach full U-Boot.

### 3. U-Boot

- U-Boot is the main bootloader in many embedded Linux systems.
- It loads the kernel image, DTB, and optional initramfs.
- It passes boot arguments to the kernel.
- It may also expose commands for recovery, flashing, network boot, or diagnostics.

Typical artifacts loaded here:

- `zImage`, `Image`, or `uImage`
- `.dtb`
- optional initramfs

### 4. Linux Kernel

- The kernel starts after U-Boot jumps into the kernel entry point.
- It parses `bootargs` and the device tree.
- It initializes memory management, interrupts, drivers, filesystems, and scheduler state.
- It mounts the root filesystem and starts init.

### 5. Init And User Space

- The kernel starts the first user-space process, usually `/sbin/init`.
- This might be BusyBox init, `systemd`, or another init program.
- Services, daemons, and applications start here.

## Real Examples

### Typical Boot Log Shape

```text
U-Boot SPL 2024.01 (Jan 01 2026 - 10:00:00)
Trying to boot from MMC1

U-Boot 2024.01 (Jan 01 2026 - 10:00:02)
DRAM:  1 GiB
MMC:   mmc@fe310000: 0
Hit any key to stop autoboot:  0
Loading kernel from mmc ...
Loading device tree ...
Booting Linux on physical CPU 0x0
Linux version 6.6.10 ...
VFS: Mounted root (ext4 filesystem) readonly on device 179:2.
Run /sbin/init as init process
systemd[1]: System initialization complete.
```

### Stage Identification From Logs

- Last visible line is ROM or vendor mask-ROM banner: failure is before SPL or in early storage selection.
- Last visible line is SPL banner: likely DDR, storage read, or handoff to U-Boot.
- You see U-Boot prompt but kernel never starts: issue is usually image load, DTB, or boot command.
- You see `Starting kernel ...` and then silence: often kernel early console, wrong image, or low-level kernel failure.
- You see kernel logs but no init: rootfs or init problem.

## Common Failure Scenarios

### No Output At All

Likely causes:

- power, reset, or clock issue
- wrong boot straps / boot mode
- UART wiring or wrong baud rate
- Boot ROM cannot read boot source

### SPL Banner Appears, Then Stops

Likely causes:

- DDR init failure
- storage init incomplete
- wrong SPL build for board variant

### U-Boot Works, Kernel Never Starts

Likely causes:

- wrong kernel image type
- wrong load address
- wrong DTB
- bad `bootcmd`

### Kernel Starts, Rootfs Fails

Likely causes:

- wrong `root=`
- rootfs driver not built in
- wrong filesystem type
- missing storage driver or partition mismatch

### Kernel Boots, No User Space

Likely causes:

- wrong `init=`
- missing `/sbin/init`
- broken init system or service configuration

## Debugging Approach

1. Identify the last known good stage from the serial log.
2. Ask what that stage was supposed to load or initialize next.
3. Check only the inputs needed by that transition.
4. Avoid jumping ahead into application debugging if the kernel did not even mount rootfs.

Practical sequence:

1. Do I have serial output?
2. Do I reach SPL?
3. Do I reach U-Boot prompt?
4. Can U-Boot see storage and load kernel + DTB?
5. Does kernel print early logs?
6. Does rootfs mount?
7. Does init start?

## Interview-Ready Summary

In embedded Linux, the boot chain is staged. Boot ROM starts first, SPL initializes enough hardware to load the full bootloader, U-Boot loads the kernel and device tree and passes bootargs, the kernel initializes the system and mounts the root filesystem, and init starts user space. When debugging boot problems, I first identify the last visible stage from serial logs and then check the handoff into the next stage rather than debugging the whole system at once.