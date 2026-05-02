# Boot Failure Decision Tree

## Purpose

This note gives a practical troubleshooting path for embedded Linux boot failures.

The goal is not to memorize every failure. The goal is to narrow the stage quickly and inspect the next most useful signal.

## Mental Model

Every boot failure is a failed handoff.

Ask:

1. what was the last stage that clearly worked?
2. what was it trying to load or start next?
3. what are the minimum things needed for that next handoff?

## Decision Tree

```text
Boot fails
|
+-- No output at all
|   |
|   +-- Check power, reset, boot straps, UART, Boot ROM access to media
|
+-- SPL output appears, then stops
|   |
|   +-- Check DDR init, storage init, SPL image, board-specific low-level config
|
+-- U-Boot appears, but kernel does not start
|   |
|   +-- Check bootcmd, bootargs, image type, DTB, load addresses, storage paths
|
+-- Kernel starts, then no more logs
|   |
|   +-- Check console=, early kernel failure, wrong image/DTB, low-level crash
|
+-- Kernel panic during mount
|   |
|   +-- Check root=, rootfstype=, storage driver, filesystem support, partition layout
|
+-- Rootfs mounts, but no init/user space
    |
    +-- Check init=, /sbin/init presence, rootfs completeness, init scripts/services
```

## Branch 1: No Output At All

Likely causes:

- power rail problem
- reset stuck or unstable
- wrong boot mode straps
- wrong UART port or baud rate
- Boot ROM cannot access the selected boot source

Check next:

- board power sequence
- reset line
- oscillator / clock basics
- boot mode pins
- serial wiring and console settings

Useful signals:

- scope or logic checks on reset/UART if available
- confirmed boot media image placement

## Branch 2: Stuck In SPL Or Early Loader

Likely causes:

- DDR init failure
- SPL built for wrong board revision
- storage driver/pinmux missing in SPL
- bad low-level clock or PMIC setup

Check next:

- does SPL print anything before stop?
- is DDR training/config board-correct?
- can SPL read the next-stage image?

Useful clues:

- repeated resets
- stops right after DDR or media init

## Branch 3: Stuck In U-Boot

Likely causes:

- wrong `bootcmd`
- wrong image path or partition
- wrong kernel image type
- wrong DTB or wrong load address
- bad `bootargs`

Check next:

```text
=> printenv bootcmd
=> printenv bootargs
=> mmc dev 0
=> ext4ls mmc 0:1 /boot
=> ext4load mmc 0:1 ${kernel_addr_r} /boot/Image
=> ext4load mmc 0:1 ${fdt_addr_r} /boot/my-board.dtb
=> booti ${kernel_addr_r} - ${fdt_addr_r}
```

If manual boot works, autoboot configuration is the problem.

## Branch 4: Kernel Not Starting Properly

Typical symptom:

- U-Boot says `Starting kernel ...` and then silence

Likely causes:

- wrong `console=`
- wrong kernel image or DTB
- low-level kernel crash before normal console output

Check next:

- verify `bootargs`
- try known-good DTB
- confirm image type matches `booti` or `bootz`
- compare against a previously known-good boot flow

Useful clue:

- if the system is alive but silent, the console path may be wrong rather than the kernel fully dead

## Branch 5: Kernel Panic

Typical symptom:

```text
Kernel panic - not syncing: VFS: Unable to mount root fs on unknown-block(0,0)
```

Likely causes:

- wrong `root=`
- wrong `rootfstype=`
- root storage not initialized in time
- required storage or filesystem support missing from kernel

Check next:

- `printenv bootargs`
- actual partition layout
- filesystem type in image
- whether required driver is built in, not just modular

## Branch 6: Rootfs Mount Failure

Likely causes:

- bad partition number
- filesystem corruption
- wrong filesystem type
- missing `rootwait` for slow storage

Check next:

- use correct `root=`
- add `rootwait` if storage comes up late
- confirm storage device naming
- validate rootfs contents from rescue mode or alternate boot source

## Branch 7: Init Or User Space Failure

Likely causes:

- missing `/sbin/init`
- wrong `init=`
- incomplete rootfs
- broken init scripts or service configuration

Check next:

- boot with `init=/bin/sh`
- verify `/sbin/init` exists
- inspect service startup logs

## Debugging Approach

1. Start with the last visible message.
2. Identify the boot stage that produced it.
3. Inspect the inputs to the next stage only.
4. Prefer manual boot steps in U-Boot over guessing.
5. Use recovery modes like `init=/bin/sh` to cut the problem space.

## Interview-Ready Summary

I debug boot failures by finding the last successful stage and treating the next handoff as the failure boundary. If there is no output, I check power, reset, boot mode, and console first. If U-Boot is alive, I inspect `bootcmd`, `bootargs`, image paths, and DTB. If the kernel starts but cannot continue, I check `console=`, `root=`, `rootfstype=`, and `init=` before assuming a deeper kernel bug.