# Persistent Data And Integrity

## 1. Stored data is lost across reset
- **Issue:** Config/counter data is absent or reset after reboot.
- **Debug:** Read write, commit, power-loss, erase, and readback logs; verify partition and flash state.
- **Cause:** Write never committed, wrong partition, uninitialized backing store, or flash write policy is losing data.
- **Fix:** Use complete write/readback/commit and a valid retained region; repair partition or initialization.
- **Prevent:** Test reset and power-loss durability for each stored record.

## 2. Valid data becomes invalid after update
- **Issue:** Data readable by the previous firmware is rejected or misinterpreted after upgrade because the application expects a different schema.
- **Debug:** Dump schema/version, migration logs, and record layout before and after update.
- **Cause:** Format or field layout changed without backward-compatible migration or fallback.
- **Fix:** Run a versioned migration on a validated backup, then verify the converted record before committing it.
- **Prevent:** Keep an explicit on-device schema and test upgrade from every supported version.

## 3. Two copies disagree
- **Issue:** Power or crash recovery chooses stale or different data.
- **Debug:** Compare generation/sequence, checksums, active copy, and write/commit order.
- **Cause:** A/B/backup update is not atomic or copy selection is based on an invalid generation.
- **Fix:** Write backup, validate, then commit generation/copy atomically; reject bad copies.
- **Prevent:** Define copy selection and commit order, then inject power loss at every transaction boundary.

## 4. Storage is wearing out or corrupting
- **Issue:** Write or erase operations begin failing, or integrity/ECC errors increase as the storage accumulates use or age.
- **Debug:** Count erase/write cycles and bad blocks; check voltage, temperature, ECC, and wear-leveling state.
- **Cause:** Excessive writes, endurance/retention limit, or a flash/FS bug is degrading media.
- **Fix:** Coalesce writes, enable wear leveling, replace media, and recover to a safe copy.
- **Prevent:** Set write budgets and monitor cycles/health by partition.

## 5. Data is read from volatile or wrong mount namespace
- **Issue:** An application writes successfully but a reboot, remount, or service sees a different copy.
- **Debug:** Log canonical mount path, namespace/container, overlay/tmpfs/partition, and write/readback device before reboot.
- **Cause:** Application writes a shadow/overlay or different mount namespace rather than the intended persistent backing store.
- **Fix:** Use one canonical durable path, verify its backing device, and prohibit writes to volatile or bind-mounted locations for durable data.
- **Prevent:** Add mount-backend and write/readback checks to startup and deployment tests.

## 6. A key/value write is lost despite successful API return
- **Issue:** A store or database reports success but a record is absent after crash or power loss.
- **Debug:** Trace transaction, journal/WAL, sync/flush, commit, and power-loss timing for the exact key and sequence.
- **Cause:** API success only confirms RAM cache or queue acceptance; storage commit/fsync or journal replay is incomplete.
- **Fix:** Use the datastore's atomic transaction and required durability call; read back only after commit and replay behavior is verified.
- **Prevent:** Test power-loss at transaction boundaries and record commit sequence plus journal replay outcome.

## 7. Data is stale after a non-volatile write until cache or remount is synchronized
- **Issue:** A value is present in RAM or immediately after service readback but missing or old after reset, reboot, or remount.
- **Debug:** Trace API commit, cache flush, filesystem sync, erase/write completion, and mount state around the access and power-loss event.
- **Cause:** The write remains cached or uncommitted, or the mounted namespace is different from the one used after reboot.
- **Fix:** Define commit durability semantics and call the correct flush/sync/barrier at the transaction boundary.
- **Prevent:** Test immediate power loss and remount/reboot after every write API and storage backend path.

## 8. A record passes its checksum but belongs to an older generation
- **Issue:** Stored data is internally valid yet the system restores an outdated configuration or counter after recovery.
- **Debug:** Compare sequence numbers, generation IDs, timestamps, active-copy markers, and commit status across all candidate records.
- **Cause:** Recovery selects the first valid record rather than the newest committed one, or generation comparison is not safe across counter rollover.
- **Fix:** Define an unambiguous monotonic generation/commit rule, handle rollover explicitly, and reject records that were written but never committed.
- **Prevent:** Test recovery with valid stale records, interrupted commits, duplicate generations, and sequence rollover.

## 9. Concurrent writers produce a valid but mixed record
- **Issue:** Checksums pass, but fields come from different updates or a configuration unexpectedly combines old and new values.
- **Debug:** Trace writer ownership, transaction boundaries, record generation, and lock/atomic behavior for simultaneous updates.
- **Cause:** Multiple tasks update shared persistent state without serialization or write separate fields outside one atomic transaction.
- **Fix:** Serialize updates or use a transactional snapshot-and-commit scheme so readers observe one complete generation.
- **Prevent:** Stress simultaneous writers and power loss during commit, then verify every recovered record matches a complete submitted version.

## 10. Data integrity check rejects valid records on one board or after migration
- **Issue:** A record is readable and values look plausible, but CRC/signature validation fails only on a particular architecture, firmware version, or storage migration.
- **Debug:** Compare exact serialized bytes, CRC parameters, byte order, padding, version fields, and covered length across builds and migrated copies.
- **Cause:** The integrity calculation includes uninitialized padding or uses a different byte order/CRC convention, or migration modifies data without updating its checksum.
- **Fix:** Define a canonical serialized format and checksum coverage independent of compiler structure layout, then recompute integrity metadata after approved migrations.
- **Prevent:** Use cross-platform known vectors and verify records before and after migration, including compiler and architecture changes.
