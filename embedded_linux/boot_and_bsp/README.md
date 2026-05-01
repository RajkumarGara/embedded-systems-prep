# Boot And BSP

This folder covers how an embedded Linux system gets from reset to a running user space on real hardware.

## Focus Areas

- Boot ROM, first-stage bootloader, SPL, U-Boot, and kernel handoff
- Kernel image, initramfs, and DTB loading
- Kernel command line and console setup
- BSP responsibilities: board support, vendor trees, image packaging, flash layout
- Early bring-up checkpoints and failure isolation

## Why This Matters

When a board does not boot, the problem is usually in the handoff between stages, missing hardware initialization, bad boot arguments, broken storage layout, or a mismatch between bootloader, kernel, and device tree.

## Common Problems

- No serial output after reset
- U-Boot starts but kernel does not boot
- Kernel starts but cannot mount the root filesystem
- Wrong DTB or wrong kernel image loaded
- Boot arguments point to the wrong console or root device

## Suggested Notes

- `boot-chain.md`
- `u-boot-basics.md`
- `kernel-command-line.md`
- `board-bringup-checklist.md`
- `boot-failure-decision-tree.md`

## Practical Questions To Answer

- What executes first after reset on a typical SoC?
- What does U-Boot do before the kernel starts?
- How does the kernel find the root filesystem?
- What information is passed through the device tree and boot arguments?