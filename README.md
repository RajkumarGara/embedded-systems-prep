# embedded-systems-prep

Embedded systems preparation notes covering C and C++, firmware concepts and drivers, embedded Linux, interview material, and practical debugging.

The repo keeps language references split by focus: `c_core/` for C fundamentals and `cpp_core/` for C++ interview-oriented notes and STL references.

At the systems level, the material is organized around firmware, embedded Linux, and cross-cutting troubleshooting:

- Firmware: `embedded_concepts/` and `device_drivers/`
- Embedded Linux: `embedded_linux/` for boot, BSP, device tree, kernel, drivers, rootfs, user space, and debugging
- Troubleshooting: `debugging/` for embedded failure analysis and scenario guides

## Repository Structure

```
embedded-systems-prep/
├── c_core/                     # Flat reference docs for C fundamentals and low-level language topics
├── cpp_core/                   # C++ notes for OA/interview prep, STL, and language-specific refreshers
├── debugging/                  # Embedded troubleshooting guides and debugging scenarios
├── embedded_linux/             # Embedded Linux knowledge base for boot, BSP, kernel, drivers, rootfs, userspace, and troubleshooting
├── device_drivers/             # UART, I2C, SPI, CAN, GPIO, ADC, PWM, timers, interrupts
├── embedded_concepts/          # Boot flow, memory maps, registers, endianness, volatile/const, linker scripts
├── interview_prep/             # Tricky C questions, MCQs, and notes
└── README.md
```
