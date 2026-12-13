# Embedded Systems Debugging Guide

A field guide for diagnosing failures in production.

Each issue is written as: `Issue` -> `Debug` -> `Cause` -> `Fix` -> `Prevent`.

## Power And Reset

- [Power failures](power-failures.md)
- [Reset and startup faults](reset-and-startup.md)
- [Brownout and undervoltage](brownout-and-undervoltage.md)
- [Battery and charging](battery-and-charging.md)
- [Thermal management](thermal-management.md)

## Clocks And Timing

- [Clock configuration](clock-configuration.md)
- [Timing and latency](timing-and-latency.md)
- [Watchdogs](watchdogs.md)

## Communication Protocols

- [UART](uart.md)
- [I2C](i2c.md)
- [SPI](spi.md)
- [CAN](can.md)
- [Ethernet](ethernet.md)
- [USB](usb.md)
- [Wireless and RF](wireless-and-rf.md)

## Memory And Storage

- [Memory corruption](memory-corruption.md)
- [Stack and heap faults](stack-and-heap.md)
- [Flash programming](flash-programming.md)
- [External memory](external-memory.md)
- [Persistent data and integrity](persistent-data.md)

## Interrupts And Concurrency

- [Interrupt failures](interrupt-failures.md)
- [Priority and latency](priority-and-latency.md)
- [Race conditions](race-conditions.md)
- [RTOS issues](rtos-issues.md)

## Firmware And Build

- [Build and linker failures](build-and-linker.md)
- [Firmware update failures](firmware-update.md)
- [Bootloader handoff](bootloader-handoff.md)
- [Configuration and feature flags](configuration.md)
- [Crash dumps and telemetry](crash-dumps-and-telemetry.md)
- [Security and provisioning](security-and-provisioning.md)

## Peripherals And Drivers

- [GPIO](gpio.md)
- [Timers and PWM](timers-and-pwm.md)
- [ADC and DAC](adc-and-dac.md)
- [Motors and actuators](motors-and-actuators.md)

## Sensors And Analog

- [Sensor initialization](sensor-initialization.md)
- [Noise and calibration](noise-and-calibration.md)
- [Signal integrity](signal-integrity.md)

## Embedded Linux

- [Boot failures](boot-failures.md)
- [Kernel and driver faults](kernel-and-drivers.md)
- [Device tree](device-tree.md)
- [Root filesystem](root-filesystem.md)

## Board And Hardware

- [PCB bring-up](pcb-bring-up.md)
- [Power rails](power-rails.md)
- [Debug probe issues](debug-probes.md)
- [Environmental faults](environmental-faults.md)
- [Manufacturing and production test](manufacturing-and-production-test.md)

## Scenario Guides

- [Peripheral and timing debugging](peripheral-timing-bugs.md)
- [RTOS and concurrency debugging](rtos-concurrency-bugs.md)
