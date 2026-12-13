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

## Study Map

Use this as both folder guide and learning priority. The sequence is context-first: understand how the system is created and reaches user space before going deeper into the layers running underneath it.

1. 10%: [boot_and_bsp/](boot_and_bsp/) for boot flow, board bring-up, bootloader handoff, and BSP context. Start here because the boot chain gives the system-level mental model for everything that follows.
2. 15%: [rootfs_and_init/](rootfs_and_init/) for root filesystem layout, init flow, services, and startup behavior. Study this next because once the kernel starts, the next question is what user space exists and how it is launched.
3. 25%: [userspace_programming/](userspace_programming/) for Linux applications, daemons, IPC, `/dev`, and system-facing user-space code. This is the largest area because applications and services are major day-to-day work areas.
4. 20%: [debugging_and_troubleshooting/](debugging_and_troubleshooting/) for logs, tracing tools, failure isolation, and cross-layer debugging. This stays near the top because embedded Linux failures often span multiple layers and require systematic isolation.
5. 12%: [device_tree/](device_tree/) for hardware description, driver matching, and peripheral enablement. This becomes easier once the boot and runtime model are already clear.
6. 8%: [build_systems/](build_systems/) for Yocto, Buildroot, cross-compilation, packaging, and image integration. This matters once you can already reason about what should be present in the image.
7. 7%: [linux_drivers/](linux_drivers/) for driver model, probe flow, device nodes, and user-kernel interfaces. Driver knowledge is important, but it usually makes more sense after the interfaces above it are familiar.
8. 3%: [kernel_core/](kernel_core/) for practical kernel concepts such as config, memory, scheduling, and execution context. Practical familiarity helps, but deep kernel internals are usually not the first thing to optimize for.

This order is intentional:

- boot comes first because it explains how the board reaches a usable Linux system at all
- root filesystem and init come next because they explain what starts after the kernel and how system behavior is assembled
- user-space programming makes more sense once the boot and runtime context are clear
- debugging should start early and then deepen as you move across the rest of the stack
- device tree, build systems, and drivers are easier to reason about once the system lifecycle is already understood
- kernel internals remain useful, but they usually contribute more once the visible system behavior already makes sense

Always connect folders instead of studying them in isolation:

- boot failure: start with [boot_and_bsp/](boot_and_bsp/) and [debugging_and_troubleshooting/](debugging_and_troubleshooting/)
- missing service or broken startup: combine [rootfs_and_init/](rootfs_and_init/) and [debugging_and_troubleshooting/](debugging_and_troubleshooting/)
- hardware not appearing: combine [device_tree/](device_tree/) and [linux_drivers/](linux_drivers/)
- application cannot talk to the system correctly: combine [userspace_programming/](userspace_programming/) and [linux_drivers/](linux_drivers/)
- feature not present in the final image: combine [build_systems/](build_systems/) and [rootfs_and_init/](rootfs_and_init/)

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

- generic OS theory outside this embedded Linux section
- MCU register-level firmware and peripheral details in `embedded_concepts/` and `device_drivers/`
- standalone question banks and quiz-style notes outside this section