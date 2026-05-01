# Device Tree

This folder covers how hardware is described to the Linux kernel on systems that use device tree.

## Focus Areas

- DTS vs DTSI and inheritance structure
- `compatible`, `reg`, `interrupts`, clocks, GPIO, pinctrl
- `chosen`, `aliases`, `memory`, and reserved memory nodes
- Driver matching through device tree bindings
- Device tree overlays and board-specific changes where relevant

## Why This Matters

Device tree is the bridge between board hardware and Linux drivers. A large number of bring-up and peripheral failures are caused by incorrect or incomplete device tree configuration, not by driver code.

## Common Problems

- Driver never probes because `compatible` does not match
- Peripheral exists in hardware but is disabled in the DTS
- Wrong GPIO, clock, or pinctrl configuration
- Incorrect interrupt numbers or polarity
- Mismatch between SoC `.dtsi` and board `.dts`

## Suggested Notes

- `device-tree-basics.md`
- `common-device-tree-properties.md`
- `driver-binding-and-matching.md`
- `device-tree-debugging.md`
- `board-dts-vs-soc-dtsi.md`

## Practical Questions To Answer

- What makes a Linux driver bind to a device tree node?
- When should a change go in `.dts` versus `.dtsi`?
- How do you verify that the running system is using the device tree you expect?