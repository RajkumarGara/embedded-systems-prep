# systemd Basics

## Purpose

This note gives the minimum `systemd` model needed to debug service startup on embedded Linux.

You do not need to learn the entire `systemd` ecosystem first. You need to understand units, targets, service state, and how to inspect why something did or did not start.

## Mental Model

With `systemd`, the system is not booting through one long shell script. Instead, it starts units and resolves dependencies between them.

Think of it like a dependency-driven startup graph.

## Key Concepts

### Units

`systemd` manages different unit types.

Most important early ones:

- `.service` for daemons and applications
- `.target` for groups of units or boot states
- `.mount` for mounted filesystems
- `.socket` for socket-activated services

### Targets

Targets are rough boot states.

Examples:

- `multi-user.target`
- `graphical.target`

In embedded systems, `multi-user.target` is common when no full graphical environment exists.

### Unit file location

Common paths:

- `/lib/systemd/system/`
- `/etc/systemd/system/`

### Enable vs start

- `start`: start now
- `enable`: start automatically on future boots

## Real Examples

### Check PID 1

```sh
ps -p 1 -o pid,comm,args
```

Example output:

```text
  PID COMMAND         COMMAND
    1 systemd         /sbin/init
```

### Check service status

```sh
systemctl status my-app.service
```

### Start a service manually

```sh
systemctl start my-app.service
```

### Enable it for boot

```sh
systemctl enable my-app.service
```

### Read logs for one service

```sh
journalctl -u my-app.service
```

### Example unit file

```ini
[Unit]
Description=Battery monitor service
After=network.target

[Service]
ExecStart=/usr/bin/battery_monitor
Restart=always

[Install]
WantedBy=multi-user.target
```

## Common Failure Scenarios

### Service does not start at boot

Likely causes:

- service not enabled
- wrong `WantedBy=` target
- missing dependency or wrong `After=` ordering
- binary path wrong in `ExecStart=`

### Service starts manually but not automatically

Likely causes:

- enablement missing
- boot target mismatch
- dependency chain not satisfied during boot

### Service starts then immediately dies

Likely causes:

- missing library or config file
- permission issue
- required device not yet available

## Debugging Approach

1. Confirm PID 1 is `systemd`.
2. Check `systemctl status` for the service.
3. Read `journalctl -u <service>` logs.
4. Verify whether the unit is enabled.
5. Inspect `ExecStart`, dependencies, and target.

Useful commands:

```sh
systemctl status my-app.service
systemctl is-enabled my-app.service
journalctl -u my-app.service -b
systemctl list-dependencies multi-user.target
```

## Interview-Ready Summary

With `systemd`, startup is driven by units and dependencies rather than one linear script. For practical debugging I focus on whether PID 1 is `systemd`, whether the service is enabled, what target it belongs to, and what `systemctl status` and `journalctl` say about the failure. That usually narrows whether the issue is packaging, ordering, missing dependencies, or the application itself.