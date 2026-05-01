# Embedded Linux

The goal is to build a practical understanding of how embedded Linux systems are brought up, configured, extended, and debugged on real hardware.

## What This Section Covers

After working through this section, you should be able to:

- explain the embedded Linux boot flow from boot ROM to user space
- read boot logs and narrow down where bring-up is failing
- understand device tree enough to connect hardware description to driver probing
- configure and build Linux images with Buildroot or Yocto at a working level
- understand the Linux kernel at a practical embedded level, not as pure theory
- write or debug user-space programs that interact with devices and services
- understand how Linux drivers fit into the system, even if you are not yet a kernel specialist
- debug common board, kernel, rootfs, and startup issues systematically

## What Goes In Each Folder

### `boot_and_bsp/`

Use this for board bring-up and platform startup topics.

- Boot ROM, SPL, U-Boot, Linux kernel handoff
- Boot arguments and console setup
- Image formats, initramfs, DTB loading
- BSP concepts, board ports, vendor trees, secure boot overview
- Early boot debugging and bring-up checkpoints

Good first notes:

- `boot-chain.md`
- `u-boot-basics.md`
- `board-bringup-checklist.md`

### `device_tree/`

Use this for hardware description and driver matching topics.

- DTS vs DTSI
- `compatible`, `reg`, `interrupts`, clocks, GPIO, pinctrl
- aliases, chosen node, memory node
- device tree bindings and probe matching
- common device tree mistakes during bring-up

Good first notes:

- `device-tree-basics.md`
- `common-device-tree-properties.md`
- `device-tree-debugging.md`

### `kernel_core/`

Use this for Linux internals that matter in embedded systems.

- kernel configuration and Kconfig basics
- built-in vs module tradeoffs
- scheduler and preemption basics
- virtual memory, page cache, slab/slub, OOM behavior
- interrupts, softirqs, tasklets, workqueues, threaded IRQs
- kernel logging and panic basics

Good first notes:

- `kernel-config-and-modules.md`
- `interrupt-context-and-workqueues.md`
- `memory-management-for-embedded-linux.md`

### `linux_drivers/`

Use this for Linux driver architecture and practical driver-facing knowledge.

- platform driver model
- probe, remove, match, bind lifecycle
- I2C, SPI, GPIO, PWM, UART driver integration at a high level
- sysfs, devtmpfs, udev, `/dev` nodes
- character drivers and user-kernel interfaces
- when to debug in the driver, in device tree, or in user space

Good first notes:

- `linux-driver-model.md`
- `platform-vs-i2c-vs-spi-drivers.md`
- `sysfs-procfs-devfs-overview.md`

### `build_systems/`

Use this for image creation and distribution tooling.

- Buildroot workflow and configuration
- Yocto workflow, layers, recipes, images, SDK, BSP layers
- cross-compilation, sysroot, toolchains
- package selection and image composition
- reproducible builds and release basics

Good first notes:

- `yocto-vs-buildroot.md`
- `yocto-layers-and-recipes.md`
- `cross-compilation-and-sysroot.md`

### `rootfs_and_init/`

Use this for filesystem, init, and system startup topics.

- BusyBox and core userland
- init systems: BusyBox init, systemd at a practical level
- service startup, targets, units, init scripts
- read-only rootfs, overlayfs, persistent storage strategy
- filesystem choices such as ext4, squashfs, ubifs

Good first notes:

- `root-filesystem-basics.md`
- `init-systems-overview.md`
- `read-only-rootfs-patterns.md`

### `userspace_programming/`

Use this for C/Linux programming and system-level user-space topics.

- files, file descriptors, blocking vs non-blocking I/O
- `select`, `poll`, `epoll` at a practical level
- threads, mutexes, condition variables from a Linux user-space view
- signals, timers, sockets, shared memory, pipes
- writing applications that interact with `/dev`, sysfs, and daemons

Good first notes:

- `linux-userspace-io.md`
- `ipc-and-sockets.md`
- `threads-and-sync-in-linux.md`

### `debugging_and_troubleshooting/`

Use this for diagnosis workflows and practical troubleshooting.

- `dmesg`, `journalctl`, `/proc`, `/sys`
- `strace`, `lsof`, `top`, `vmstat`, `perf`, ftrace basics
- boot failure triage
- driver probe failures
- missing device nodes and service startup failures
- memory pressure, crashes, hangs, latency debugging

Good first notes:

- `boot-debugging.md`
- `driver-probe-failure-checklist.md`
- `userspace-debugging-tools.md`

## Learning Priority

Use this as both study order and rough weighting.

1. 25%: [userspace_programming/](userspace_programming/) because device-facing applications, daemons, IPC, sockets, and `/dev` interaction show up often
2. 20%: [debugging_and_troubleshooting/](debugging_and_troubleshooting/) because integration and failure analysis are constant parts of embedded Linux work
3. 15%: [rootfs_and_init/](rootfs_and_init/) because startup flow, service management, filesystem layout, and deployment behavior affect the whole system
4. 15%: [device_tree/](device_tree/) because hardware enablement and driver binding problems are common
5. 10%: [build_systems/](build_systems/) because image creation, package integration, and cross-compilation matter a lot in product work
6. 7%: [linux_drivers/](linux_drivers/) because understanding the driver model and common driver paths is valuable even when you are not writing drivers from scratch
7. 5%: [boot_and_bsp/](boot_and_bsp/) because bring-up is important, but it is not the highest-frequency area in many roles once a platform is established
8. 3%: [kernel_core/](kernel_core/) because practical familiarity is necessary, but deep kernel internals usually contribute less early than user space, debugging, and integration

This order is intentional:

- user-space programming is where a large amount of practical Linux application and service work happens
- debugging and troubleshooting are core daily skills because most embedded Linux problems cross multiple layers
- root filesystem and init explain how services, files, and startup behavior fit together on the target
- device tree and build systems are important integration layers between hardware, software, and release images
- driver knowledge matters, but it is often more useful after the system-level picture is clear
- boot and kernel internals remain important, but they usually provide better return once the higher-frequency work is familiar

## Core Coverage

At a minimum, this section should eventually cover:

- boot flow and bring-up checkpoints
- device tree basics and driver matching
- Buildroot or Yocto at working familiarity level
- root filesystem and init basics
- Linux user-space programming in C
- common Linux debugging tools
- kernel configuration and module basics
- Linux driver model overview

If you understand these topics well and can connect them to real system behavior, this section becomes a solid embedded Linux reference.

## What Does Not Belong Here

Keep these topics in other repo sections:

- generic OS theory in `operating_systems/`
- MCU register-level firmware and peripheral details in `embedded_concepts/` and `embedded_drivers/`
- standalone question banks and quiz-style notes outside this section