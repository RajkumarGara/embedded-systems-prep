# Peripheral and Timing Debugging

## 1. GPIO output stays fixed or unresponsive
- **Issue:** The pin remains low/high or a logic analyzer shows no edge despite register writes.
- **Debug:** Read GPIO clock, mode, alternate-function, and output/input registers, then toggle and probe the pin. If registers change but voltage does not, inspect the load or pin; otherwise correct configuration.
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
- **Debug:** Measure a `0x55` bit period and read PCLK/BRR. Compare framing at both ends; clean edges with bad framing point to baud or format, while missing edges point to clock or pin routing.
- **Cause:** BRR uses a stale/wrong clock, PLL changes leave the peripheral on old timing, framing settings differ, or TX/RX are crossed.
- **Fix:** Recalculate from the actual runtime PCLK after clock changes, confirm 8 data bits/no parity/1 stop bit on both ends, and verify MCU TX connects to remote RX.
- **Prevent:** Assert baud error tolerance, run loopback and line-balance tests, and reconfigure after PLL or clock-tree changes.

## 3. An expected interrupt never reaches the handler
- **Issue:** A peripheral flag rises, but the handler does not execute and the default/vector handler may run instead.
- **Debug:** Check global/peripheral/NVIC enables, pending and active bits, vector symbol, priority masks, and source-clear sequence. A source flag without NVIC pending suggests routing; an active IRQ without the application handler suggests the vector map.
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
- **Debug:** Record reset cause, boot count, last feed, and longest stall. Compare measured startup and loop duration with the timeout; correlate resets with stalls to distinguish a short budget from an electrical reset.
- **Cause:** Timeout is too short, initialization or a blocking call exceeds the window, or production behavior differs from debug behavior.
- **Fix:**

```c
if (bounded_work_completed() && critical_tasks_healthy()) {
    IWDG->KR = 0xAAAA;
}
```
Feed only after bounded work completes and critical tasks demonstrate progress; never feed from an unconditional loop or hide missed feeds in debug builds.
- **Prevent:** Set timeout from worst-case timing, monitor liveness, and run release-like watchdog tests with stalled paths.

## 5. Clock-dependent peripheral output is wrong after reconfiguration
- **Issue:** A timer, serial clock, or sample rate changes after sleep/wake or PLL reconfiguration.
- **Debug:** Record source, prescaler, multiplier, bus clock, and peripheral-environment snapshot before/after the transition. Compare a divide or reload value computed from runtime PCLK with a logic-analyzer period.
- **Cause:** Derived-clock assumptions are stale, a peripheral bus enable/reset is missing, or clock recovery changes the source.
- **Fix:** Derive timer counts from the peripheral's actual kernel clock, including any APB timer-clock multiplier, then update prescalers and reload values after each clock change. Confirm the resulting period at the output pin.
- **Prevent:** Centralize clock transition callbacks and add startup, wake, and PLL-change regression tests.

## 6. Peripheral samples lag or arrive with duplicate timestamps
- **Issue:** Data is stale or repeated even though the acquisition ISR/handler runs and the queue has no overflow warning.
- **Debug:** Timestamp ISR entry and sample consumption; inspect overrun flags, queue depth, source period, and scheduler delay. A fixed source-rate mismatch suggests configuration; growing delay suggests consumer or scheduling problems.
- **Cause:** The timestamp is captured too late, the producer/consumer sample ownership is ambiguous, or the acquisition clock differs from the sample clock.
- **Fix:** Capture the source timestamp or sequence with the sample, publish one immutable packet, and consume it once; clear source overrun/acknowledge flags explicitly.
- **Prevent:** Use monotonic sequence/timestamp fields and test under maximum rate, scheduling jitter, and queue pressure.

## 7. Rising and falling edges are missed at the expected threshold
- **Issue:** Edge counts, capture values, or input state are intermittent even though the sampled register changes during probing.
- **Debug:** Probe rise/fall time and ringing at the pin; check pull, filtering, debounce, and polarity. A clean waveform with missed IRQ suggests configuration; ringing near the threshold suggests signal-integrity problems.
- **Cause:** Slow or noisy transitions cross thresholds repeatedly, edge polarity is wrong, or debounce and interrupt timing disagree.
- **Fix:** Configure the intended polarity and filtering, debounce or sequence only when the edge is electrically stable, and keep ISR work to acknowledge plus capture.
- **Prevent:** Define electrical thresholds and worst-case bounce, characterize noise margins, and test temperature/supply corners.

## 8. A peripheral is alive only until another subsystem starts
- **Issue:** Enabling a bus, timer, sensor, or radio changes the peripheral's clock, load, or GPIO state.
- **Debug:** Snapshot registers and pin states before and after each subsystem starts; enable modules one at a time. Changed registers suggest ownership conflict; stable registers with disturbed voltage suggest a board or supply fault.
- **Cause:** Two modules share clock/reset/pin/power ownership, or startup order leaves one subsystem overriding configuration.
- **Fix:** Make one owner configure and document each shared resource, enforce reset/clock/pin sequence, and reapply only at the known lifecycle boundary.
- **Prevent:** Add subsystem-order tests and conflict checks for clocks, pins, bus resources, and power domains.

## 9. DMA reports completion before the peripheral has finished transmitting
- **Issue:** The transfer callback fires, but the final serial bits are truncated or chip-select is released before the slave sees the complete frame.
- **Debug:** Capture DMA completion, peripheral transmit-empty/complete flags, and the bus waveform together; compare the final clock edge with the software callback and CS transition.
- **Cause:** DMA completion means the last value reached the peripheral data register, not necessarily that the shift register sent the final bit on the wire.
- **Fix:** Wait for the peripheral's transmission-complete condition before releasing CS or disabling the clock, then clear flags in the documented order.
- **Prevent:** Test shortest and longest frames under interrupt load and verify the physical last edge always precedes CS release.

## 10. Timer-based timestamps wrap and make elapsed time appear negative
- **Issue:** Deadlines or event durations are correct for a while, then jump or become extremely large when a hardware counter rolls over.
- **Debug:** Log raw counter values and computed deltas around rollover; verify counter width, direction, prescaler, and whether overflow interrupts can be delayed or lost.
- **Cause:** Timestamp subtraction assumes the counter never wraps, or the overflow extension is not atomic with the captured counter.
- **Fix:** Use rollover-safe unsigned delta arithmetic or an atomic extended counter and define the maximum interval that can be measured unambiguously.
- **Prevent:** Force multiple rollovers in tests and verify timing calculations near zero, maximum count, and delayed overflow service.
