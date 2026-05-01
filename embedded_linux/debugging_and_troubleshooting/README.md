# Debugging And Troubleshooting

This folder covers practical debugging workflows for embedded Linux systems.

## Focus Areas

- Reading logs with `dmesg`, `journalctl`, `/proc`, and `/sys`
- Using `strace`, `lsof`, `top`, `vmstat`, `perf`, and ftrace basics
- Boot failure triage
- Driver probe failure analysis
- Missing device nodes, broken services, and system integration issues
- Memory pressure, crashes, hangs, and latency investigation

## Why This Matters

Embedded Linux failures often span application code, init flow, drivers, hardware configuration, and the kernel. Good debugging is less about memorizing commands and more about narrowing the failure boundary quickly.

## Common Problems

- Board boots partially and stops at an unclear stage
- Driver probe fails without an obvious root cause
- Application cannot access an expected device node
- Service starts manually but not at boot
- System becomes slow, unstable, or crashes under load

## Suggested Notes

- `boot-debugging.md`
- `userspace-debugging-tools.md`
- `driver-probe-failure-checklist.md`
- `kernel-log-triage.md`
- `performance-and-latency-basics.md`

## Practical Questions To Answer

- How do you separate bootloader, kernel, rootfs, and user-space failures?
- What is the first useful information to collect when a driver does not probe?
- Which tools help most when the system hangs or slows down?