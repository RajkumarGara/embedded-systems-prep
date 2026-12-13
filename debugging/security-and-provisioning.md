# Security And Provisioning

## 1. Device fails secure boot
- **Issue:** Boot stops after image verification or key lookup failure.
- **Debug:** Inspect image signature/hash, chain, key slot/IDs, fuse state, and boot logs.
- **Cause:** Wrong key/certificate, altered image, unsupported policy, or incomplete provisioning is rejecting boot.
- **Fix:** Restore the authorized image/key chain or correct provisioning through the approved recovery path.
- **Prevent:** Validate signing and key IDs in CI and receipt records in production.

## 2. Provisioned credential is wrong or missing
- **Issue:** Service rejects identity or secure storage is empty.
- **Debug:** Verify secure area ownership, device certificate/key, serial/identity, and provisioning logs.
- **Cause:** Write sequence, key path, variant, or per-unit identity mapping is incorrect.
- **Fix:** Re-provision through a controlled factory flow and bind identity to serial/audit record.
- **Prevent:** Test provisioning completeness and prohibit use of unprovisioned units.

## 3. Rollback or version policy blocks updates
- **Issue:** Legitimate firmware is rejected despite valid signature.
- **Debug:** Read anti-rollback counter, image version, key policy, and bootloader log.
- **Cause:** Counter/monotonic version or policy state is mismatched or advanced too early.
- **Fix:** Restore the supported version policy and ensure counters advance only after validated commit.
- **Prevent:** Model anti-rollback states and test update/recovery combinations.

## 4. Secrets are exposed or copied between units
- **Issue:** Shared credential or serial/key appears on more than one device.
- **Debug:** Compare logs, provisioning records, secure storage, and key derivation/enrollment data.
- **Cause:** Factory seed/key reuse or insecure export/storage is duplicating secrets.
- **Fix:** Quarantine affected units and reprovision unique identities through the secure path.
- **Prevent:** Generate per-unit secrets in protected hardware and audit uniqueness.

## 5. Device identity conflicts with its certificate or network account
- **Issue:** TLS/device enrollment accepts one value but the asset record or hostname maps to another.
- **Debug:** Compare certificate CN/SAN/key, secure identity, serial label, provisioning database, and enrollment result.
- **Cause:** Identity source is derived inconsistently or one provisioning stage uses serial while another uses MAC/hash.
- **Fix:** Define one canonical identity and bind certificate/key, asset record, and network token to it through an authenticated provisioning transaction.
- **Prevent:** Add cross-record identity checks and reject duplicate or mismatched certificates before shipment.

## 6. Secure storage retains a revoked or unapproved key
- **Issue:** A device continues to authenticate or decrypt after key rotation/revoke policy.
- **Debug:** Read key slot/version, revoke list, certificate/clock, and secure-storage erase/provision history.
- **Cause:** Revocation is not enforced or erase/rotate only changes an active pointer while old material remains available.
- **Fix:** Rotate and revoke by slot/version in policy, wipe/disable old secrets according to hardware rules, and test fallback key constraints.
- **Prevent:** Revoke/rotate one device in an audit and verify key-slot, enrollment, and recovery behavior.

## 7. Provisioning test data or development credentials reach a production unit
- **Issue:** A unit boots with a known test identity/key or exposes development-only features after final programming.
- **Debug:** Inspect provisioning fields, secure lock status, application feature flags, and backend enrollment against unit serial and station records.
- **Cause:** Shared factory image, wrong provisioning profile, or station script leaves test credentials/classification on the device.
- **Fix:** Sign and select production profiles explicitly, wipe test state, and verify final locked/credential fields before packaging.
- **Prevent:** Add negative scan tests for test certificates, default keys, debug flags, and mismatched serial/profile before shipment.
