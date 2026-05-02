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

## Notes In This Folder

- [boot-chain.md](boot-chain.md): end-to-end boot flow from reset to user space, stage ownership, handoff points, and where failures typically occur
- [u-boot-basics.md](u-boot-basics.md): practical U-Boot usage, environment variables, manual boot commands, and common bootloader mistakes
- [kernel-command-line.md](kernel-command-line.md): `bootargs` that matter in practice, especially `console=`, `root=`, `rootfstype=`, and `init=`
- [board-bringup-checklist.md](board-bringup-checklist.md): staged bring-up checklist from power-on through init and user space
- [boot-failure-decision-tree.md](boot-failure-decision-tree.md): troubleshooting flow for no output, U-Boot stalls, kernel failures, and rootfs mount problems

## Recommended Order

1. [boot-chain.md](boot-chain.md)
2. [u-boot-basics.md](u-boot-basics.md)
3. [kernel-command-line.md](kernel-command-line.md)
4. [board-bringup-checklist.md](board-bringup-checklist.md)
5. [boot-failure-decision-tree.md](boot-failure-decision-tree.md)

## Coverage Status

This folder has enough starter content for a strong working foundation.

What it already covers well:

- stage-by-stage boot understanding
- practical U-Boot usage
- kernel command-line debugging
- structured bring-up workflow
- failure isolation during boot

What can be added later if needed:

- secure boot at a practical level
- FIT images and verified boot flows
- network boot and recovery workflows
- vendor-specific BSP customization patterns