# Timers And PWM

## 1. PWM frequency or duty is wrong
- **Issue:** Output period or duty differs from configuration.
- **Debug:** Scope output and compare timer clock, prescaler, ARR/period, compare, and channel state.
- **Cause:** Wrong timer clock, period/arithmetic, prescaler, or channel mode is producing the value.
- **Fix:** Set the timer from the actual clock and use verified period/duty calculations; align update mode.
- **Prevent:** Test PWM endpoints and frequency on every timer instance.

## 2. PWM glitches during update
- **Issue:** Output has a spike or extra edge while duty/frequency changes.
- **Debug:** Capture waveform during update and inspect preload, shadow, phase, and update order.
- **Cause:** Register writes bypass buffer/shadow or update occurs between half/full periods.
- **Fix:** Use preload and a single center/period update event; update frequency and duty coherently.
- **Prevent:** Define atomic update ordering and test dynamic changes.

## 3. Timer interrupt/tick drifts
- **Issue:** Periodic work is early/late or loses ticks.
- **Debug:** Timestamp tick/ISR and read timer clock, prescaler, counter, and missed-interrupt flags.
- **Cause:** Clock/prescaler, stop/sleep, or overflow handling is wrong or handler is late.
- **Fix:** Configure a verified tick source and 64-bit/rollover-aware elapsed time; defer handler work.
- **Prevent:** Stress timer ticks under load and across sleep/reset.

## 4. Multiple channels interfere
- **Issue:** One output changes another's period or phase.
- **Debug:** Record shared timer source, channel mode, preload, and gate/phase settings.
- **Cause:** Channels share an incorrectly assumed timer or update/phase contract.
- **Fix:** Assign independent timer instances or configure complementary/phase synchronized channels explicitly.
- **Prevent:** Document timer/channel ownership and test endpoint combinations.

## 5. One PWM channel is correct but phase or complementary output is wrong
- **Issue:** Duty/frequency is right but two-phase or high/low-side outputs overlap or invert.
- **Debug:** Scope all complementary outputs and compare dead-time, phase, idle state, master/slave mode, and break input.
- **Cause:** Timer phase/dead-time registers or active-high/low polarity are mismatched; shared update timing is a separate channel branch.
- **Fix:** Configure complementary polarity/dead-time/phase and a common update source, and validate break/idle state on fault.
- **Prevent:** Sweep duty/phase/dead-time combinations and test break/fault/disable/re-enable transitions.

## 6. Timer tick or PWM edge shifts after sleep, reset, or clock change
- **Issue:** Periodic output/tick is correct in steady run mode but drifts or jumps after resume, reset, or PLL/switching change.
- **Debug:** Timestamp reset/resume/clock events and output/counter edges; record prescaler, ARR, capture, and clock source state.
- **Cause:** Timer continues or stops in a different clock domain, or reconfiguration resets its counter phase without restoring it.
- **Fix:** Freeze/reconfigure in a known phase, restore prescaler/count state for the mode, and resynchronize only after clock lock.
- **Prevent:** Test all clock, reset, and low-power transitions with hardware capture and continuous edge/phase acceptance limits.

## 7. PWM load or interrupt work creates jitter under runtime traffic
- **Issue:** Duty/period is stable at idle but edges jitter or miss deadlines when tasks, logging, or communication increase CPU/bus load.
- **Debug:** Compare edge timestamps and CPU/bus interrupt traces under idle and maximum load; test hardware and software update paths.
- **Cause:** Software update is performed late, shared bus/flash delays writes, or interrupt priority/starvation changes timer delivery.
- **Fix:** Use hardware shadow/buffered updates and hardware transfer assistance where appropriate, or move from software-triggered to atomic timer updates.
- **Prevent:** Run worst-load jitter sweeps and enforce edge timing limits in soak and real-time qualification.
