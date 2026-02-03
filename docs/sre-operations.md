# SRE, SLA, and Operations

## SLA Targets
- **≥99.95% uptime**
- P95 latency: 250ms (read), 500ms (write)
- **Zero user-visible errors**

## Performance Budgets
- Initial page load < 2s on 3G.
- JS bundle < 170KB gzip for critical path.
- API timeouts: 1s for read; 2s for write.

## Operational Practices
- Continuous health checks and synthetic monitoring.
- Automatic rollback on failed deploys.
- Cache-first strategy with stale-while-revalidate.
- Safe Mode triggered on error threshold.

## Backup Strategy
- Hourly incremental, daily full backups.
- Encrypted backups with verified restores.
