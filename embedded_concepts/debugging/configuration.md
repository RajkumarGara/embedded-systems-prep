# Configuration And Feature Flags

## 1. Device uses stale configuration after update
- **Issue:** Old feature or parameter remains active after a config change.
- **Debug:** Read effective config, source precedence, file/version, cache, and reboot/update history.
- **Cause:** A higher-priority default, cache, or retained partition is overriding the new value.
- **Fix:** Invalidate the cache, correct precedence, migrate data, and reboot or reload affected components.
- **Prevent:** Record effective config and source in telemetry; version every schema migration.

## 2. Valid update is rejected or ignored
- **Issue:** Configuration appears in storage but is not applied.
- **Debug:** Check parsing logs, schema validation, signatures, and feature-gate dependencies.
- **Cause:** Format/version mismatch or a dependent setting is preventing activation.
- **Fix:** Apply only a validated atomically complete config and report exact rejection reasons.
- **Prevent:** Test schema compatibility and add config rollback to the update path.

## 3. Feature flags cause inconsistent behavior
- **Issue:** Some modules enable a feature while others remain unchanged.
- **Debug:** Log the effective flag and source for every module and compare update timing.
- **Cause:** Per-module snapshots, stale caches, or undefined defaults differ across components.
- **Fix:** Centralize effective flags or synchronize activation; define safe defaults for missing values.
- **Prevent:** Use one config snapshot per boot/update transaction and integration-test flag combinations.

## 4. Invalid config bricks the device
- **Issue:** A bad setting prevents boot or normal operation.
- **Debug:** Check whether bootloader or recovery can read the last-known-good config.
- **Cause:** No validation, fallback, or transactional update protects the active configuration.
- **Fix:** Fall back to known-good defaults and recover or rewrite only after validation.
- **Prevent:** Enforce two-phase config updates and retain a tested last-known-good copy.

## 5. One configuration field changes but its dependent state does not
- **Issue:** Effective value is new, yet a driver, clock, or feature remains old until reboot or another update.
- **Debug:** Trace the source value, module snapshot, dependency map, and apply/reload callback for the field.
- **Cause:** Configuration is read once at startup or a missing dependency callback prevents live reconfiguration.
- **Fix:** Define which fields require reboot versus live apply, and invoke one validated dependency update transaction after commit.
- **Prevent:** Test every live-reloadable field and publish a supported restart/reload matrix.

## 6. Secrets or production-only fields leak in exported config
- **Issue:** Backups, logs, or support exports expose credentials or serial-specific data.
- **Debug:** Compare export set, field policy, log filters, and stored value type against a redacted reference export.
- **Cause:** Generic serialization includes protected fields or export code cannot distinguish secrets from safe diagnostics.
- **Fix:** Use an explicit allowlist and redact/encrypt protected fields; collect only identity and effective non-secret settings for support.
- **Prevent:** Add secret-field scan and export-policy tests to packaging and support-tool releases.

## 7. Configuration migration leaves an old key interpreted by a later firmware
- **Issue:** A valid upgrade applies values but a later downgrade or rollback interprets the same stored record with changed semantics.
- **Debug:** Record schema/version, migration history, application compatibility, and effective values before and after upgrade, rollback, and reset.
- **Cause:** Storage lacks per-key type/version metadata or migration is one-way and not reversible across supported firmware ranges.
- **Fix:** Add versioned schemas and typed migration records; reject incompatible records or maintain bounded forward-compatible defaults.
- **Prevent:** Test upgrade/downgrade matrices, crash during migration, and recovery from intermediate schema versions.
