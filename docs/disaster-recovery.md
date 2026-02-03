# Disaster Recovery Playbook

## Incident Levels
- **Level 1**: minor degradation; auto-heal.
- **Level 2**: service disruption; Safe Mode activated.
- **Level 3**: major outage; full rollback and restore.

## Safe Mode Activation
- Triggered automatically on error thresholds.
- Serves static verified content with disabled dynamic features.

## Snapshot Restoration
- Rollback to last-known-good snapshot.
- Validate integrity of Qur’an tables and core content.

## Staged Recovery
1. Validate infrastructure health.
2. Restore DB from encrypted snapshot.
3. Re-enable API services with strict checks.
4. Re-enable AI features after safety validation.
