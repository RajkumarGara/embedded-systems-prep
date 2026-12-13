# Embedded Systems Prep

A practical study and reference collection for embedded software: C and C++, MCU fundamentals, peripheral drivers, embedded Linux, interview practice, and debugging.

## Start With Your Goal

| If you want to... | Start here |
|---|---|
| Strengthen C fundamentals for firmware work | [C core notes](c_core/README.md) |
| Refresh C++ language features and STL | [C++ core notes](cpp_core/README.md) |
| Understand MCU memory, startup, registers, and interrupts | [Embedded concepts](embedded_concepts/README.md) |
| Build peripheral drivers step by step | [Driver roadmap](device_drivers/DRIVER_ROADMAP.md) |
| Learn board bring-up, Linux boot, and user space | [Embedded Linux guide](embedded_linux/README.md) |
| Practice interview questions | [C questions](interview_prep/c_tricky_questions/), [MCQs](interview_prep/mcqs/), and [notes](interview_prep/notes/) |
| Diagnose a firmware or hardware failure | [Debugging guides](debugging/README.md) |

## Suggested Study Routes

### MCU Firmware

1. Review [C fundamentals](c_core/README.md) and [embedded concepts](embedded_concepts/README.md).
2. Follow the [driver roadmap](device_drivers/DRIVER_ROADMAP.md) and implement a peripheral at a time.
3. Use the [debugging guides](debugging/README.md) to practice tracing failures from symptoms to evidence and fixes.

### Embedded Linux

1. Start with the [boot and board-support material](embedded_linux/README.md).
2. Follow the boot path into root filesystem, device tree, build systems, drivers, and user space.
3. Pair each topic with the Linux troubleshooting material and relevant guides in [debugging](debugging/README.md).

### Interview Refresh

1. Review [C](c_core/README.md) or [C++](cpp_core/README.md) topics that need a quick pass.
2. Work through the [C question bank](interview_prep/c_tricky_questions/) and [MCQs](interview_prep/mcqs/).
3. Explain one embedded concept or debugging scenario aloud, including how you would verify your diagnosis.

## Repository Map

| Section | Contents |
|---|---|
| [c_core](c_core/README.md) | C language details, memory behavior, pointers, and common pitfalls |
| [cpp_core](cpp_core/README.md) | C++ concepts, object-oriented programming, and STL references |
| [embedded_concepts](embedded_concepts/README.md) | MCU startup, memory maps, registers, clocks, interrupts, DMA, and low power |
| [device_drivers](device_drivers/README.md) | Driver roadmap and peripheral-focused implementation areas |
| [embedded_linux](embedded_linux/README.md) | Board bring-up, boot, root filesystem, device tree, kernel, drivers, and user space |
| [debugging](debugging/README.md) | Failure scenarios spanning power, timing, buses, memory, concurrency, and hardware |
| [interview_prep](interview_prep/) | Tricky C questions, multiple-choice practice, and supporting notes |
