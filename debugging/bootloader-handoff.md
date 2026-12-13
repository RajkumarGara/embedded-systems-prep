# Bootloader Handoff

## 1. Application starts at the wrong address
- **Issue:** Vector table or entry point points outside the application image.
- **Debug:** Compare linker maps, bootloader jump address, vector table location, and CPU state at entry.
- **Cause:** Linker/boot metadata or runtime relocation mismatch is sending control to the wrong address.
- **Fix:** Align the application link address with the bootloader contract and verify the first instruction before jumping.
- **Prevent:** Generate a shared address map and validate it in the build and update pipeline.

## 2. Handoff resets or faults immediately
- **Issue:** System crashes or reboots as soon as the bootloader jumps.
- **Debug:** Capture reset reason and registers at entry; check stack, clock, interrupt, MPU, and peripheral state.
- **Cause:** Application assumptions conflict with the state left by the bootloader or loader hardware remains enabled.
- **Fix:** Initialize CPU state explicitly, disable or transfer peripherals safely, and establish the application stack before entry.
- **Prevent:** Document and test the handoff state contract for every boot and recovery path.

## 3. Shared data is lost or corrupted across handoff
- **Issue:** Boot reason or update metadata is invalid after application entry.
- **Debug:** Dump memory and reset-domain registers before jump and immediately after entry.
- **Cause:** RAM was not retained, was overwritten during application startup, or the layout does not match.
- **Fix:** Place handoff data in a retained/no-init region and add a schema/version and integrity check.
- **Prevent:** Reserve the region in linker scripts and test handoff data through reset and update cycles.

## 4. Rollback image executes unexpectedly
- **Issue:** Bootloader repeatedly returns to an older or recovery image.
- **Debug:** Read boot counters, image validity flags, signatures, and rollback policy in bootloader logs.
- **Cause:** Image validation or counter updates are rejecting the newest image or resetting the counter incorrectly.
- **Fix:** Correct validation and commit timing; make rollback explicit and retain the last known-good image.
- **Prevent:** Test update, timeout, and power-loss combinations before marking an image accepted.

## 5. Secure boot rejects a valid handoff
- **Issue:** An otherwise valid application stops after the bootloader verifies or transfers control.
- **Debug:** Compare signature/key/chain logs, image hash, load address, and boot-mode flags at handoff.
- **Cause:** The jump image differs from the signed/hashed region or handoff clears a key chain before application verification.
- **Fix:** Verify the exact signed region and load address, preserve required trust state explicitly, and fail to a documented recovery image.
- **Prevent:** Test signed and unsigned builds, key revocation, and recovery handoff in release automation.

## 6. Handoff exits but peripherals stop later
- **Issue:** Application initializes, then a timer, interrupt, or bus peripheral remains in bootloader state.
- **Debug:** Compare peripheral enable, clock, interrupt, cache, and reset registers before jump and after first application poll.
- **Cause:** Bootloader ownership is not disabled or application startup only partially reinitializes shared hardware.
- **Fix:** Transfer ownership in a single state contract and reinitialize or explicitly retain every shared peripheral before user code starts.
- **Prevent:** Test handoff state with a register snapshot and critical peripheral liveness after cold, warm, and recovery boots.

## 7. Handoff is correct once but fails after resume or failed update
- **Issue:** Application entry works after cold boot or normal update, but jumps incorrectly after sleep resume, repeated retry, or abandoned update.
- **Debug:** Trace boot reason, partition selection, retained handoff metadata, and entry address across every reset and resume source.
- **Cause:** Resume or recovery overwrites image identity, stale retained state selects the wrong vector table, or reset initialization differs from cold start.
- **Fix:** Validate complete boot/partition metadata before jump and rebuild runtime state explicitly for each boot source and recovery attempt.
- **Prevent:** Exercise handoff matrix across cold/warm boot, sleep resume, abort, rollback, and repeated update cycles.

## 8. Application runs with interrupts still pointing to the bootloader
- **Issue:** The application starts and runs initially, but an interrupt later enters a bootloader handler or the default vector unexpectedly.
- **Debug:** Inspect vector-table base, interrupt controller state, pending flags, and vector contents immediately before and after the jump; trigger one known interrupt after application entry.
- **Cause:** The vector-table offset was not changed to the application, or a pending bootloader interrupt fires after the application begins.
- **Fix:** Set the application vector base before enabling interrupts, clear or transfer pending sources deliberately, and verify the application's vector table is valid.
- **Prevent:** Include a post-handoff test that triggers each critical interrupt and confirms execution reaches the application handler.

## 9. Application instruction fetch fails because cache or memory protection state was inherited
- **Issue:** The jump reaches the application entry but faults on instruction fetch or reads data from an unexpected memory region.
- **Debug:** Capture MPU/MMU regions, cache state, memory barriers, executable mappings, and image placement at the handoff boundary; compare with the application linker map.
- **Cause:** The bootloader leaves stale cache lines or protection attributes that do not permit the application's code/data layout.
- **Fix:** Clean/invalidate required caches, issue architecture-appropriate barriers, and establish the application's memory protection and executable mappings before entry.
- **Prevent:** Test handoff from every boot path with cache and protection enabled and verify code/data placement against the final image map.

## 10. Application starts with interrupts globally disabled or an unexpected privilege level
- **Issue:** Main code runs but interrupts, system calls, or protected operations fail immediately after handoff.
- **Debug:** Read processor status, interrupt mask, stack mode, privilege level, and exception state at the first application instruction.
- **Cause:** The bootloader's jump sequence does not restore the CPU execution mode and interrupt state required by the application's startup code.
- **Fix:** Define and implement a complete CPU-state contract for the jump, entering the expected mode with valid stacks and controlled interrupt enable.
- **Prevent:** Assert CPU mode, masks, and stack invariants in an early application check for every handoff type.
