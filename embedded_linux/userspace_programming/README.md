# Userspace Programming

This folder covers Linux user-space programming patterns that commonly appear in embedded systems.

## Focus Areas

- File descriptors, blocking vs non-blocking I/O, and event-driven patterns
- `read`, `write`, `ioctl`, `select`, `poll`, `epoll`
- Threads, mutexes, condition variables, timers, and signals
- Pipes, sockets, shared memory, and other IPC mechanisms
- Accessing devices through `/dev`, sysfs, and service interfaces
- Writing daemons, services, and hardware-facing applications in C or C++

## Why This Matters

For many embedded Linux roles, user-space programming is the largest part of the work. Applications and services often sit on top of drivers, network stacks, and system services, and they are where product behavior is implemented.

## Common Problems

- Blocking I/O causes the application to hang unexpectedly
- File descriptors are leaked or handled incorrectly
- Thread synchronization causes races or deadlocks
- Signal handling is unsafe or inconsistent
- The application misuses `/dev` or sysfs interfaces

## Suggested Notes

- `linux-userspace-io.md`
- `ipc-and-sockets.md`
- `threads-and-sync-in-linux.md`
- `signals-and-timers.md`
- `daemon-design-basics.md`

## Practical Questions To Answer

- When should code use `select`, `poll`, or `epoll`?
- When is `ioctl` appropriate and what are its tradeoffs?
- What makes a good long-running service on an embedded target?