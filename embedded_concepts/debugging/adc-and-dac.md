# ADC And DAC

## 1. ADC result is noisy or jumps between adjacent codes
- **Issue:** Fixed-input samples vary by more codes than the specified noise budget.
- **Debug:** Hold the input to a low-noise reference and compare raw counts, supply ripple, reference voltage, and grounding at the converter pin.
- **Cause:** Reference/supply ripple, excessive source impedance, or switching noise usually branches to analog, while a stable narrow code window suggests quantization or firmware filtering.
- **Fix:** Bypass the reference and supply, reduce source impedance or increase sampling time, filter the input only outside settling limits, and shield switching edges.
- **Prevent:** Budget input impedance, reference noise, and PCB coupling; production-test grounded and mid-scale inputs with a calibrated source.

## 2. ADC scale or offset is wrong
- **Issue:** Raw counts disagree with known low/high inputs or engineering units drift across boards.
- **Debug:** Apply traceable low and high inputs and record raw counts, reference voltage, gain/offset registers, and temperature.
- **Cause:** Wrong reference assumption or gain maps to conversion logic; resistor-divider or offset drift maps to analog calibration hardware.
- **Fix:** Calibrate at a controlled point against measured reference/input voltages, correct gain and offset with signed range checks, and reject out-of-range coefficients.
- **Prevent:** Store versioned calibration with unit and board identity; test reference drift and endpoints in production self-test.

## 3. ADC channel never reaches valid conversion
- **Issue:** A channel returns stale, saturated, or busy values after configuration.
- **Debug:** Read ready/busy and channel-selection registers, scope conversion start/EOC, and compare clock and sampling-time settings.
- **Cause:** Sampling time is shorter than source settling, clock is wrong, or a channel/sample sequence is left incomplete.
- **Fix:** Add channel dwell/settle time, configure the actual clock, wait for EOC per frame, and reinitialize the sequence after a fault.
- **Prevent:** Add startup conversion checks and validate source impedance/time at the slowest required channel.

## 4. One analog channel affects another
- **Issue:** Activating or loading one ADC/DAC pin changes a separate reading.
- **Debug:** Switch one channel at a time and scope inputs, multiplexer controls, shared reference, and ground while injecting a stable load.
- **Cause:** Shared impedance, leakage, or sample-and-hold discharge couples channels; cross-triggering or wrong channel mask points to software selection.
- **Fix:** Increase dwell time, disable unused multiplexer paths, separate high/low impedance returns, and verify register channel masks.
- **Prevent:** Add crosstalk and isolation tests at worst impedance and switching speed.

## 5. DAC output misses the requested value or range
- **Issue:** Output saturates, has wrong gain/offset, or settles late.
- **Debug:** Measure the DAC pin and reference under no-load and rated load; log code, update event, rail, and settling time.
- **Cause:** Wrong code range/reference, insufficient load drive, or update before settling branches to software or analog output stage respectively.
- **Fix:** Clamp to the validated code range, correct reference/unit conversion, buffer or derate the load, and wait for a measured settling interval before use.
- **Prevent:** Characterize load and settling limits and production-test low, mid, and high output endpoints.

## 6. DAC glints or glitches during a change
- **Issue:** Output overshoots or steps at a register update or mode switch.
- **Debug:** Trigger a scope on code-update and output edges; compare register write, trigger, clock, and channel settling status.
- **Cause:** Non-atomic code updates or enable/range changes expose intermediate codes; output slew/load ringing is a separate analog branch.
- **Fix:** Use the part's buffered/triggered update mode, change range before enable, and sequence outputs to avoid forbidden intermediate states.
- **Prevent:** Test dynamic endpoints and repeated mode changes with output-load hardware in CI or qualification.

## 7. Channel crosstalk appears only under clock or load stress
- **Issue:** One ADC/DAC channel gains noise or an output step changes another channel only at high sample rate or peak output load.
- **Debug:** Sweep channels alone and together while logging clock, analog supply, digital activity, and settling time.
- **Cause:** Shared reference/supply droop, inter-channel switching leakage, or a high-rate software transfer load creates a transient cross-domain error.
- **Fix:** Add reference and supply decoupling, reserve settling time, and sequence channels or outputs to eliminate the correlated disturbance.
- **Prevent:** Include full-channel stress sweeps and simultaneous load tests in board qualification.
