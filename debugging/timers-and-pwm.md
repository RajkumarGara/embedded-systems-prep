# Timers And PWM

## 1. PWM frequency or duty is wrong
- **Issue:** The measured PWM period or high-time does not match the requested frequency and duty cycle at the output pin.
- **Debug:** Scope output and compare timer clock, prescaler, ARR/period, compare, and channel state.
- **Cause:** Wrong timer clock, period/arithmetic, prescaler, or channel mode is producing the value.
- **Fix:** Set the timer from the actual clock and use verified period/duty calculations; align update mode.
- **Prevent:** Test PWM endpoints and frequency on every timer instance.

## 2. PWM glitches during update
- **Issue:** Output has a spike or extra edge while duty/frequency changes.
- **Debug:** Capture waveform during update and inspect preload, shadow, phase, and update order.
- **Cause:** Register writes bypass buffer/shadow or update occurs between half/full periods.
- **Fix:** Use preload and a single center/period update event; update frequency and duty coherently.
- **Prevent:** Define one atomic update sequence and test duty/frequency changes at minimum and maximum operating values.

## 3. Timer interrupt/tick drifts
- **Issue:** A periodic timer callback runs early or late, or expected ticks disappear as load or elapsed runtime increases.
- **Debug:** Timestamp tick/ISR and read timer clock, prescaler, counter, and missed-interrupt flags.
- **Cause:** Clock/prescaler, stop/sleep, or overflow handling is wrong or handler is late.
- **Fix:** Configure a verified tick source and 64-bit/rollover-aware elapsed time; defer handler work.
- **Prevent:** Stress timer ticks under load and across sleep/reset.

## 4. Multiple channels interfere
- **Issue:** Updating one timer channel unexpectedly changes another output's frequency, duty, phase, or edge alignment.
- **Debug:** Record shared timer source, channel mode, preload, and gate/phase settings.
- **Cause:** Channels share an incorrectly assumed timer or update/phase contract.
- **Fix:** Assign independent timer instances or configure complementary/phase synchronized channels explicitly.
- **Prevent:** Document shared timer-base ownership and verify every channel's period, phase, and endpoint settings together.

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

## 8. Input capture reports the wrong pulse width or frequency
- **Issue:** A timer captures edges, but calculated period or duty is incorrect near counter wrap or at high input frequency.
- **Debug:** Compare captured counts with a scope reference, check timer width and prescaler, and inspect overflow/update flags alongside each edge capture.
- **Cause:** Counter rollover is not included in the elapsed-time calculation, capture flags are overwritten before service, or input filtering rejects short edges.
- **Fix:** Use rollover-aware arithmetic and a capture sequence that handles overflow and edge ordering; choose a prescaler/filter that preserves the required input bandwidth.
- **Prevent:** Test known pulse trains across counter wrap, minimum pulse width, and maximum supported frequency.

## 9. PWM output is inverted or active at the wrong idle state
- **Issue:** The waveform has the expected period and duty number, but the external device turns on during reset, disable, or fault handling.
- **Debug:** Measure pin state from reset through timer enable/disable and break events; compare channel polarity, idle-state, output-enable, and external gate-driver polarity.
- **Cause:** Timer polarity or idle-state configuration does not match the board's active-low/active-high interface, or the pin floats before timer ownership begins.
- **Fix:** Set a safe GPIO state before enabling the timer, configure output polarity/idle state explicitly, and route hardware break shutdown to the required inactive level.
- **Prevent:** Verify safe output state during reset, startup, timer stop, break, and re-enable on the actual load.

## 10. Timer update takes effect one cycle late or on the wrong channel
- **Issue:** A period or compare change appears delayed, or changing one channel unexpectedly updates another timer output.
- **Debug:** Inspect update-generation, preload, master/slave synchronization, DMA burst, and shared timer-instance registers while capturing all related channels.
- **Cause:** Buffered values wait for an update event that never occurs, software writes the wrong timer instance, or shared ARR/PSC resources affect several channels.
- **Fix:** Generate or synchronize the intended update event, write the correct instance, and account for shared timer-base registers when assigning channels.
- **Prevent:** Test dynamic updates for every timer/channel ownership combination and assert the first active cycle after each change.
