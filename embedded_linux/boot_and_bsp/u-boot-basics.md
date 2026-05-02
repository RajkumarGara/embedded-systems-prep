# U-Boot Basics

## Purpose

This note covers the U-Boot knowledge you actually use during bring-up, recovery, and debugging.

You do not need deep bootloader internals first. You need to know how to inspect environment variables, load images, change bootargs, and manually boot a board when autoboot fails.

## Mental Model

U-Boot is the last stage before Linux starts.

It is responsible for:

- initializing enough hardware to access storage, network, or flash
- loading kernel image, DTB, and optional initramfs
- setting kernel command line through `bootargs`
- choosing the boot flow through environment variables such as `bootcmd`

Think of U-Boot as the launch script for Linux.

## Key Concepts

### Interrupt Autoboot

Many boards show:

```text
Hit any key to stop autoboot:  2
```

Press a key on the serial console before timeout to get a U-Boot prompt.

You usually land at:

```text
=>
```

### Environment Variables

U-Boot stores settings in environment variables.

Common ones:

- `bootcmd`: what U-Boot runs automatically
- `bootargs`: kernel command line
- load addresses such as `kernel_addr_r`, `fdt_addr_r`, `ramdisk_addr_r`

### Key Commands

#### `printenv`

Show all environment variables, or one variable.

```text
=> printenv
=> printenv bootcmd
=> printenv bootargs
```

#### `setenv`

Change an environment variable in RAM.

```text
=> setenv bootargs 'console=ttyS0,115200 root=/dev/mmcblk0p2 rw rootfstype=ext4'
```

#### `saveenv`

Persist current environment to storage.

```text
=> saveenv
```

Use carefully. A bad saved environment can make the board fail on every boot.

#### `bootm`, `bootz`, `booti`

These boot different kernel image formats.

- `bootm`: legacy `uImage` or FIT image flow
- `bootz`: boot compressed ARM `zImage`
- `booti`: boot AArch64 `Image`

Using the wrong command for the image type is a common mistake.

## Real Examples

### Inspect Current Boot Setup

```text
=> printenv bootcmd
=> printenv bootargs
=> printenv kernel_addr_r
=> printenv fdt_addr_r
```

### Load And Boot Manually From MMC

Example using AArch64 `Image` and DTB:

```text
=> mmc dev 0
=> ext4load mmc 0:1 ${kernel_addr_r} /boot/Image
=> ext4load mmc 0:1 ${fdt_addr_r} /boot/my-board.dtb
=> setenv bootargs 'console=ttyS0,115200 root=/dev/mmcblk0p2 rw rootfstype=ext4'
=> booti ${kernel_addr_r} - ${fdt_addr_r}
```

Example using `zImage`:

```text
=> fatload mmc 0:1 ${kernel_addr_r} zImage
=> fatload mmc 0:1 ${fdt_addr_r} my-board.dtb
=> bootz ${kernel_addr_r} - ${fdt_addr_r}
```

### Modify Bootargs Temporarily

```text
=> printenv bootargs
=> setenv bootargs 'console=ttyS0,115200 root=/dev/mmcblk0p2 rw rootwait init=/bin/sh'
=> booti ${kernel_addr_r} - ${fdt_addr_r}
```

This is useful for rootfs debugging or recovery.

### Understand `bootcmd`

Example:

```text
=> printenv bootcmd
bootcmd=mmc dev 0; ext4load mmc 0:1 ${kernel_addr_r} /boot/Image; ext4load mmc 0:1 ${fdt_addr_r} /boot/my-board.dtb; booti ${kernel_addr_r} - ${fdt_addr_r}
```

This tells you exactly what autoboot is trying to do.

## Common Failure Scenarios

### Wrong Image Type

- `booti` used on `zImage`
- `bootz` used on `Image`
- `bootm` used without a proper legacy image or FIT

Result:

- image format errors
- boot hangs before kernel starts

### Wrong DTB

- board boots with a DTB from a different hardware revision
- peripherals do not probe
- storage or serial console missing in Linux

### Bad Environment

- `bootcmd` points to the wrong partition or file path
- `bootargs` references wrong root device
- saved environment persists a broken configuration

### Storage Access Works Poorly

- wrong MMC device number
- partition numbering mismatch
- filesystem command mismatch (`fatload` vs `ext4load`)

## Debugging Approach

1. Interrupt autoboot.
2. Run `printenv bootcmd bootargs`.
3. Verify storage access manually.
4. Load kernel and DTB manually instead of trusting autoboot.
5. Use the correct boot command for the image type.
6. Change `bootargs` temporarily before using `saveenv`.

Quick sequence:

```text
=> mmc list
=> mmc dev 0
=> ext4ls mmc 0:1 /boot
=> printenv bootargs
=> ext4load mmc 0:1 ${kernel_addr_r} /boot/Image
=> ext4load mmc 0:1 ${fdt_addr_r} /boot/my-board.dtb
=> booti ${kernel_addr_r} - ${fdt_addr_r}
```

## Interview-Ready Summary

U-Boot is the last boot stage before Linux. In practice I use it to inspect `bootcmd` and `bootargs`, verify that storage and image loading work, and manually boot the kernel and device tree when autoboot fails. The key commands I expect to use are `printenv`, `setenv`, `saveenv`, and the correct boot command for the image format such as `bootz` or `booti`.