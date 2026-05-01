# Linux Drivers

This folder covers the Linux driver model and the practical knowledge needed to work with drivers on embedded systems.

## Focus Areas

- Platform driver model
- Probe, remove, match, and bind lifecycle
- I2C, SPI, GPIO, PWM, UART, and other bus-specific integration paths
- Character devices and user-kernel interfaces
- sysfs, `/dev`, devtmpfs, and udev relationships
- Debugging whether a failure belongs in driver code, device tree, or user space

## Why This Matters

In many embedded Linux roles, the work is not writing large drivers from scratch. It is understanding how a driver is discovered, configured, exposed to user space, and debugged when something in the chain fails.

## Common Problems

- Driver module loads but the device does not bind
- Probe fails due to missing resources from device tree
- Device node is missing even though the driver is present
- User-space interface design is unclear or inconsistent
- Bus-level communication works electrically but not through the Linux stack

## Suggested Notes

- `linux-driver-model.md`
- `platform-vs-i2c-vs-spi-drivers.md`
- `character-device-basics.md`
- `sysfs-procfs-devfs-overview.md`
- `driver-probe-failure-checklist.md`

## Practical Questions To Answer

- What sequence happens between device discovery and probe?
- How does a driver expose an interface to user space?
- When should you debug the driver versus the device tree versus the application?