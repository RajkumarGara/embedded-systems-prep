# Peripheral and Timing Debugging

## 1. GPIO output stays fixed or unresponsive
- **Issue:** The pin remains low/high or a logic analyzer shows no edge despite register writes.
- **Debug:** Read RCC clock enable, MODER/AFR, ODR/IDR/BSRR, and alternate-function settings. Toggle in a standalone case and probe the pin; an electrically stable low across a register write separates configuration from external load or pin damage.
- **Cause:** The GPIO clock is off, the pin mode or alternate function is wrong, a multi-bit field is not cleared, or loading exceeds the pin's limits.
- **Fix:**

```c
RCC->AHB1ENR |= RCC_AHB1ENR_GPIOAEN;
GPIOA->MODER &= ~(3U << 10);
GPIOA->MODER |= (1U << 10); // PA5 output
GPIOA->BSRR = (1U << 5);
```

- **Prevent:** Centralize pin/clock configuration, use full field masks, and include register dumps in bring-up tests.

## 2. UART framing is garbled or shifted
- **Issue:** Characters differ at some rates, stop framing fails, or the same characters are consistently wrong.
- **Debug:** Measure a `0x55` bit period and MCO/clock output, read PCLK and the configured BRR, and compare parity, word length, and stop bits at both ends. A valid edge period but bad framing points to baud/settings; missing edges points to clock or pin routing.
- **Cause:** BRR uses a stale/wrong clock, PLL changes leave the peripheral on old timing, framing settings differ, or TX/RX are crossed.
- **Fix:** Recalculate from the actual runtime PCLK after clock changes, confirm 8 data bits/no parity/1 stop bit on both ends, and verify MCU TX connects to remote RX.
- **Prevent:** Assert baud error tolerance, run loopback and line-balance tests, and reconfigure after PLL or clock-tree changes.

## 3. An expected interrupt never reaches the handler
- **Issue:** A peripheral flag rises, but the handler does not execute and the default/vector handler may run instead.
- **Debug:** Check global mask state, peripheral enable, NVIC enable/pending/active state, vector symbol, priority masks, and flag-clearing code. If the flag rises but NVIC stays inactive, isolate the peripheral/NVIC enable path; if active but the handler is absent, inspect the vector map.
- **Cause:** The global/peripheral/NVIC enable path is incomplete, the handler name is wrong, or the source remains asserted.
- **Fix:**

```c
__enable_irq();
USART1->CR1 |= USART_CR1_RXNEIE;
NVIC_SetPriority(USART1_IRQn, 5);
NVIC_EnableIRQ(USART1_IRQn);
```

Verify the exact vector symbol and clear or acknowledge the source inside the handler.
- **Prevent:** Centralize vector/enable setup and test one-shot and repeated paths with the default handler disarmed.

## 4. Watchdog resets recur in a timing window
- **Issue:** The device restarts before or just after boot, especially when blocking work or debugger delays are removed.
- **Debug:** Capture reset reason and boot count, log the last kick and longest stall, and compare the timeout with measured initialization and loop latency. A reset only after a real stall with no matching software log separates timing/configuration from spontaneous electrical reset.
- **Cause:** Timeout is too short, initialization or a blocking call exceeds the window, or production behavior differs from debug behavior.
- **Fix:**

```c
while (1) {
    process_pending_work();
    IWDG->KR = 0xAAAA;
}
```

Kick only after bounded work; never place the kick behind an unbounded wait or hide misses in a debug build.
- **Prevent:** Set timeout from worst-case timing, monitor liveness, and run release-like watchdog tests with stalled paths.

## 5. Clock-dependent peripheral output is wrong after reconfiguration
- **Issue:** A timer, serial clock, or sample rate changes after sleep/wake or PLL reconfiguration.
- **Debug:** Record source, prescaler, multiplier, bus clock, and peripheral-environment snapshot before/after the transition. Compare a divide or reload value computed from runtime PCLK with a logic-analyzer period.
- **Cause:** Derived-clock assumptions are stale, a peripheral bus enable/reset is missing, or clock recovery changes the source.
- **Fix:**

```c
uint32_t timer_clock = HAL_RCC_GetPCLK1Freq();
uint32_t ticks = (timer_clock / desired_hz) - 1;
TIM2->ARR = ticks;
TIM2->EGR = TIM_EGR_UG;
```

Reapply peripheral configuration after source or bus changes and validate bus-clock snapshots.
- **Prevent:** Centralize clock transition callbacks and add startup, wake, and PLL-change regression tests.

## 6. Peripheral samples lag or arrive with duplicate timestamps
- **Issue:** Data is stale or repeated even though the acquisition ISR/handler runs and the queue has no overflow warning.
- **Debug:** Timestamp at ISR entry and on sample consumption, inspect overrun flags and queue depth, and trace source clock versus scheduler latency. A source-period rate mismatch points to configuration; growing entry-to-consume delay with stable queue depth points to scheduling or ownership.
- **Cause:** The timestamp is captured too late, the producer/consumer sample ownership is ambiguous, or the acquisition clock differs from the sample clock.
- **Fix:** Capture the source timestamp or sequence with the sample, publish one immutable packet, and consume it once; clear source overrun/acknowledge flags explicitly.
- **Prevent:** Use monotonic sequence/timestamp fields and test under maximum rate, scheduling jitter, and queue pressure.

## 7. Rising and falling edges are missed at the expected threshold
- **Issue:** Edge counts, capture values, or input state are intermittent even though the sampled register changes during probing.
- **Debug:** Measure rise/fall time and ringing with the probe at the pin, check pull, deglitch, debounce, and edge configuration. A clean external waveform but missed interrupt separates input configuration from noise/hardware; a ring at threshold separates analog integrity from software.
- **Cause:** Slow or noisy transitions cross thresholds repeatedly, edge polarity is wrong, or debounce and interrupt timing disagree.
- **Fix:** Configure the intended polarity and filtering, debounce or sequence only when the edge is electrically stable, and keep ISR work to acknowledge plus capture.
- **Prevent:** Define electrical thresholds and worst-case bounce, characterize noise margins, and test temperature/supply corners.

## 8. A peripheral is alive only until another subsystem starts
- **Issue:** Enabling a bus, timer, sensor, or radio changes the peripheral's clock, load, or GPIO state.
- **Debug:** Compare register maps and pin-state snapshots before and after each subsystem enable. Add one subsystem at a time and observe clock, reset, and power-enable events. A change isolated to one enable sequence identifies configuration ownership; unchanged registers with electrical disturbance identify the board or supply.
- **Cause:** Two modules share clock/reset/pin/power ownership, or startup order leaves one subsystem overriding configuration.
- **Fix:** Make one owner configure and document each shared resource, enforce reset/clock/pin sequence, and reapply only at the known lifecycle boundary.
- **Prevent:** Add subsystem-order tests and conflict checks for clocks, pins, bus resources, and power domains.
