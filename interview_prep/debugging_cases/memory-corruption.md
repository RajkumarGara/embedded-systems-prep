# Memory Corruption Debugging

## 1. Stack content overwrites nearby data
- **Issue:** Crashes, corrupt locals, or return-address faults appear with deep calls or large local buffers.
- **Debug:** Paint `_sstack` through `_estack` with a sentinel, identify the first changed byte, and enable RTOS overflow checking. Capture stacked PC/LR and the HardFault address; compare a worst-depth run with a shallow run.
- **Cause:** Task, interrupt, or linker stack allocation is too small, or an out-of-bounds write corrupts a frame.
- **Fix:** Move large buffers to static or pool storage, reduce recursion, and increase the stack allocation. Use `-fstack-usage` and measured interrupt nesting to set the reserve.
- **Prevent:** Measure peak usage under worst-case nesting and enable stack canaries or overflow detection in test builds.

## 2. A buffer write corrupts an adjacent object
- **Issue:** An unrelated variable changes, and layout-sensitive builds or link maps alter the symptom.
- **Debug:** Watchpoint the corrupted variable, inspect adjacent `.map` addresses, and place canaries around the suspected buffer. Stop on the first watchpoint hit rather than at the later crash.
- **Cause:** An index or copy length exceeds the destination and writes into the next variable or heap metadata.
- **Fix:**

```c
char name[8];
size_t n = snprintf(name, sizeof(name), "%s", input);
if (n >= sizeof(name)) reject_invalid_name();
```

Validate lengths before every copy or indexed write; do not hide the fault by increasing unrelated array sizes.
- **Prevent:** Enable bounds instrumentation and property tests that include exact-size, over-size, and unterminated inputs.

## 3. A freed object is read or released twice
- **Issue:** Behavior changes with allocation pattern, or a fault appears after the second owner finishes.
- **Debug:** Poison released memory, log allocation/free caller addresses, and run AddressSanitizer or Valgrind on the host. Compare plain access, stale access, and duplicate release traces.
- **Cause:** A stale pointer survives after `free`, or two owners attempt to release the same object.
- **Fix:**

```c
void release(message_t **ptr) {
    if (*ptr != NULL) {
        memset(*ptr, 0xDD, sizeof(**ptr));
        free(*ptr);
        *ptr = NULL;
    }
}
```

Set pointers to NULL after release and keep allocation/free ownership in one scope or owner module.
- **Prevent:** Prefer startup/static pools, lifetime tracking, and heap instrumentation where dynamic allocation is required.

## 4. Packed or offset data uses wrong alignment
- **Issue:** A HardFault occurs only on strict-alignment cores or at odd receive-buffer offsets.
- **Debug:** Check `SCB->CFSR` for an unaligned exception, inspect the stacked PC, and enable alignment traps during testing. Repeat with a correctly aligned copy to separate hardware alignment support from software offsets.
- **Cause:** A cast makes a 16/32-bit access begin at a packed or receive-buffer address that is not aligned for the core.
- **Fix:**

```c
uint32_t read_u32_le(const uint8_t *buf) {
    return (uint32_t)buf[0] |
           (uint32_t)buf[1] << 8 |
           (uint32_t)buf[2] << 16 |
           (uint32_t)buf[3] << 24;
}

uint32_t len;
memcpy(&len, rx_buffer + 4, sizeof(len));
```

- **Prevent:** Define wire-format fields explicitly, avoid casts into packed buffers, and test on the strictest supported core.

## 5. ISR and task contexts observe torn shared state
- **Issue:** Related values intermittently disagree when interrupt rate or compiler optimization changes.
- **Debug:** Trace every producer/consumer access and compare native-width reads with critical-section copies. Toggle interrupts at the suspected update; if the mismatch disappears, ownership or synchronization is suspect, not the peripheral itself.
- **Cause:** A logical update spans several variables or words, so a reader combines old and new state.
- **Fix:**

```c
void publish(adc_sample_t *dst, const adc_sample_t *src) {
    __disable_irq();
    *dst = *src;
    __enable_irq();
}
```

Use a double buffer or sequence counter for large snapshots, and keep the synchronized region short.
- **Prevent:** Define atomic or synchronized shared interfaces and stress-test them at the worst interrupt rate.

## 6. Linker sections overlap or initialize incorrectly
- **Issue:** Globals or peripherals behave differently after changing link options, object order, or build settings.
- **Debug:** Compare the generated `.map` for section addresses and overlap, enable linker map/diagnostic output, and verify startup copies from load to runtime addresses. A software-only change that preserves addresses is evidence against an overlap if the symptom remains.
- **Cause:** The linker script places sections on wrong addresses, two regions overlap, or `.data`/`.bss` initialization is incomplete.
- **Fix:**

```ld
.data :
{
    _sdata = .;
    *(.data .data.*)
    _edata = .;
} > RAM AT > FLASH
```

Correct region boundaries and startup copy/zero loops from the map and linker symbols; verify each runtime address after reset.
- **Prevent:** Enforce linker-region checks and add startup tests for symbol ranges, overlap, `.data`, and `.bss`.

## 7. Volatile is used as the sole synchronization mechanism
- **Issue:** A flag or register cache works under debug but fails at optimization level, or on a different compiler/core.
- **Debug:** Inspect assembly for eliminated or merged accesses and compare optimization levels. Repeat with the exact memory and synchronization primitive; a fixed result under a barrier or critical section separates compiler assumptions from electrical faults.
- **Cause:** `volatile` prevents compiler caching but does not create atomicity, ordering, or mutual exclusion.
- **Fix:**

```c
volatile uint32_t count;
__disable_irq();
uint32_t snapshot = count;
__enable_irq();
```

Use an atomic type/API, mutex, critical section, or memory barrier according to the shared data and execution contexts.
- **Prevent:** Document memory ownership and synchronization, run race/checker tools, and test every supported optimization level.

## 8. Heap metadata is corrupted before an object fault
- **Issue:** The reported fault occurs far from the actual write, often after allocation layout or pool pressure changes.
- **Debug:** Enable heap canaries and guard bands, check corruption on every free, and repeat with a heap fill pattern. Compare heap object boundaries rather than trusting the final crashing PC as the first failure.
- **Cause:** An overflow overwrites allocator metadata or another heap block, or the wrong allocation size is passed to cleanup.
- **Fix:** Replace unchecked writes with bounded APIs, check allocation size in ownership code, and return to static pools for tightly bounded real-time objects.
- **Prevent:** Add allocator guards, heap accounting, allocation-at-startup policy, and stress tests with fragmentation and maximum payloads.
