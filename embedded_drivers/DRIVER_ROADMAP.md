# Embedded Drivers Roadmap

Implement low-level drivers in C for direct hardware control, then add thin C++ wrappers for a safer application-facing interface. Build bottom-up so later drivers reuse the same register, status, mock, and interrupt infrastructure.

## Current Status

- Current focus: Phase 1 foundation
- First concrete implementation target: `gpio/`
- Rule for every driver: C first, C++ wrapper second, mock/test coverage before moving on

---

## Quick Checklist

### Phase 1 — Foundation
- [ ] `core/` register access layer (`READ_REG`, `WRITE_REG`, `SET_BIT`, `CLEAR_BIT`, register maps)
- [ ] `core/` common driver types (`driver_status_t`, base config/init conventions)
- [ ] `mock_drivers/` fake register backend and test hooks (`#ifdef MOCK`)

### Phase 2 — GPIO
- [ ] `gpio/` C driver: init, set, clear, toggle, read
- [ ] `gpio/` configuration support: mode, pull, speed
- [ ] `gpio/` thin C++ wrapper
- [ ] `gpio/` mock-backed tests

### Phase 3 — Interrupts
- [ ] `interrupts/` vector table setup
- [ ] `interrupts/` ISR registration and IRQ enable/disable
- [ ] `interrupts/` callback or dispatcher support

### Phase 4 — Timers
- [ ] `timers/` basic timer init
- [ ] `timers/` blocking delays (`ms`, `us`)
- [ ] `timers/` periodic interrupt mode
- [ ] `timers/` thin C++ wrapper

### Phase 5 — UART
- [ ] `uart/` init: baud, parity, stop bits
- [ ] `uart/` blocking TX/RX
- [ ] `uart/` interrupt RX with ring buffer
- [ ] `uart/` thin C++ wrapper

### Phase 6 — SPI
- [ ] `spi/` master mode init
- [ ] `spi/` blocking full-duplex transfer
- [ ] `spi/` chip-select handling
- [ ] `spi/` thin C++ wrapper

### Phase 7 — I2C
- [ ] `i2c/` start/stop handling
- [ ] `i2c/` addressing and read/write APIs
- [ ] `i2c/` error handling: NACK, bus busy, timeout
- [ ] `i2c/` thin C++ wrapper

### Phase 8 — ADC
- [ ] `adc/` single conversion
- [ ] `adc/` continuous mode
- [ ] `adc/` interrupt-based completion
- [ ] `adc/` thin C++ wrapper

### Phase 9 — PWM
- [ ] `pwm/` duty cycle control
- [ ] `pwm/` frequency configuration
- [ ] `pwm/` thin C++ wrapper

### Phase 10 — CAN
- [ ] `can/` message TX/RX
- [ ] `can/` acceptance filters
- [ ] `can/` interrupt-based reception
- [ ] `can/` thin C++ wrapper

### Stretch
- [ ] CMSIS-style STM32 register layout
- [ ] RTOS integration hooks
- [ ] Linux-style driver model exploration

---

## Definition Of Done

Each driver is complete only when all of the following exist:

- C header and source with a consistent API
- Configuration struct and explicit init path
- Error/status handling via shared driver types
- Mock-friendly seams or fake-register support
- At least one usage example or test path
- Thin C++ wrapper with no dynamic allocation

---

## Full Plan

### Phase 1 — Core Foundation

Build the shared infrastructure before implementing any peripheral-specific logic.

#### 1. Register Access Layer (C)
- Memory-mapped I/O macros
- Volatile-safe register access
- Bit helpers
- Struct-based register mapping for STM32-style peripherals

Reference API surface:
```c
#define READ_REG(addr)        (*(volatile uint32_t *)(addr))
#define WRITE_REG(addr, val)  (*(volatile uint32_t *)(addr) = (val))
#define SET_BIT(reg, mask)    ((reg) |= (mask))
#define CLEAR_BIT(reg, mask)  ((reg) &= ~(mask))
```

#### 2. Common Driver Interface (C)
Use one shared status model and consistent init/deinit conventions across drivers.

```c
typedef enum {
    DRIVER_OK,
    DRIVER_ERROR,
    DRIVER_BUSY,
    DRIVER_TIMEOUT
} driver_status_t;
```

#### 3. Mock Driver Framework
- Fake register memory backing store
- Hooks to inspect writes and inject reads
- Compile-time `#ifdef MOCK` support

### Phase 2 — GPIO

Start here because GPIO is dependency-free, widely reused, and easy to validate.

C driver scope:
- `gpio_init()`
- `gpio_set_pin()`
- `gpio_clear_pin()`
- `gpio_toggle_pin()`
- `gpio_read_pin()`
- input/output mode, pull-up/pull-down, speed configuration

C++ wrapper shape:
```cpp
class GPIO {
public:
    GPIO(port_t port, uint16_t pin);
    void set();
    void clear();
    void toggle();
    bool read();
};
```

### Phase 3 — Interrupt System

Implement this early because timers, UART, CAN, and ADC all depend on it.

- Vector table setup
- ISR registration
- IRQ enable/disable helpers
- Callback-based or generic dispatch mechanism

### Phase 4 — Timers

Use timers as the base for delays, scheduling, and PWM.

- Basic timer initialization
- Blocking delay support (`ms`, `us`)
- Periodic interrupt mode

### Phase 5 — UART

Use UART as the first interrupt-heavy peripheral.

- Init: baud, parity, stop bits
- Blocking transmit/receive
- Interrupt-driven RX with ring buffer
- Thin C++ wrapper

### Phase 6 — SPI

- Master mode
- Blocking full-duplex transfer
- Chip-select handling

### Phase 7 — I2C

- Start/stop conditions
- Addressing
- Read/write APIs
- Error handling for NACK, bus busy, and timeout

### Phase 8 — ADC

- Single conversion
- Continuous mode
- Interrupt-driven completion

### Phase 9 — PWM

Build PWM on top of timer primitives.

- Duty cycle control
- Frequency configuration

### Phase 10 — CAN

- Message transmit/receive
- Filters
- Interrupt-based reception

---

## C++ Wrapper Rules

- Implement the C driver first
- Add the C++ wrapper only after the C API is stable
- Avoid dynamic allocation
- Prefer RAII for lifecycle handling
- Keep wrappers thin and zero-cost where possible

---

## Build Order

```text
1. core/
2. mock_drivers/
3. gpio/   <- start here
4. interrupts/
5. timers/
6. uart/
7. spi/
8. i2c/
9. adc/
10. pwm/
11. can/
```

---

## Goal

If implemented in this order, `embedded_drivers/` becomes a small embedded platform rather than a collection of unrelated peripherals: reusable, testable, and easy to extend toward CMSIS, RTOS hooks, and more advanced driver models.
