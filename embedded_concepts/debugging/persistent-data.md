# Persistent Data And Integrity

## 1. Stored data is lost across reset
- **Issue:** Config/counter data is absent or reset after reboot.
- **Debug:** Read write, commit, power-loss, erase, and readback logs; verify partition and flash state.
- **Cause:** Write never committed, wrong partition, uninitialized backing store, or flash write policy is losing data.
- **Fix:** Use complete write/readback/commit and a valid retained region; repair partition or initialization.
- **Prevent:** Test reset and power-loss durability for each stored record.

## 2. Valid data becomes invalid after update
- **Issue:** Migration or application rejects previously stored values.
- **Debug:** Dump schema/version, migration logs, and record layout before and after update.
- **Cause:** Format or field layout changed without backward-compatible migration or fallback.
- **Fix:** Implement versioned migration and validate/backup before conversion.
- **Prevent:** Keep an explicit on-device schema and test upgrade from every supported version.

## 3. Two copies disagree
- **Issue:** Power or crash recovery chooses stale or different data.
- **Debug:** Compare generation/sequence, checksums, active copy, and write/commit order.
- **Cause:** A/B/backup update is not atomic or copy selection is based on an invalid generation.
- **Fix:** Write backup, validate, then commit generation/copy atomically; reject bad copies.
- **Prevent:** Use transaction boundaries and test every power-loss point.

## 4. Storage is wearing out or corrupting
- **Issue:** Writes fail or block integrity checks increase.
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
