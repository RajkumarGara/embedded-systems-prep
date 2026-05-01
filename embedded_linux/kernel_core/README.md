# Kernel Core

This folder covers the Linux kernel concepts that are most useful in embedded systems work.

## Focus Areas

- Kernel configuration and Kconfig basics
- Built-in drivers vs modules
- Scheduling and preemption at a practical level
- Memory management: virtual memory, page cache, slab/slub, OOM behavior
- Interrupt context, softirqs, workqueues, threaded IRQs
- Logging, warnings, oops, panic, and crash interpretation

## Why This Matters

Most embedded roles do not require deep kernel specialization, but they do require enough kernel understanding to debug system behavior, driver issues, memory pressure, and performance problems.

## Common Problems

- Wrong kernel configuration leaves required support out of the image
- Module is built but not loaded, or should have been built in
- Work is done in the wrong execution context
- Kernel logs show warnings or stack traces that are hard to interpret
- System becomes unstable under memory pressure or high interrupt load

## Suggested Notes

- `kernel-config-and-modules.md`
- `interrupt-context-and-workqueues.md`
- `memory-management-for-embedded-linux.md`
- `kernel-logging-and-panic-basics.md`
- `scheduler-and-preemption-overview.md`

## Practical Questions To Answer

- When should a driver be built in versus built as a module?
- What work is safe in interrupt context?
- What information in a panic log is most useful first?