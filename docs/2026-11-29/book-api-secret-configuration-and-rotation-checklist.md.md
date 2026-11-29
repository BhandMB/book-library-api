# Book API secret configuration and rotation checklist

## Inventory
List database credentials, signing keys, API tokens, and any third-party service secrets. Identify owner, source, consumers, expiry, and rotation procedure.

## Configuration rules
Load secrets from an approved secret store or protected environment configuration. Keep real values out of source control, logs, sample files, and error messages. Validate required configuration at startup without printing values.

## Rotation
Support an overlap window when consumers need time to adopt a new key. Document rollout order, verification, rollback, and emergency revocation. Remove old credentials after confirming no active dependency remains.

## Verification
Scan repository history and current files, test startup with missing/invalid configuration, confirm logs redact values, and rehearse rotation in a non-production environment.
