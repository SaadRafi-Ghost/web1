# Chaos Testing Scenarios

## Scenarios
1. **API outage**: content API down → serve cached static content.
2. **Latency spikes**: API delay > 2s → fallback to cached content.
3. **DB degradation**: read-only mode + safe-mode render.
4. **Traffic flood**: rate limit + CDN caching ensures stability.
5. **Admin misconfiguration**: auto-rollback to last-known-good state.
6. **Deployment failure**: immediate rollback; Safe Mode enabled.

## Success Criteria
- No user-visible errors.
- Safe Mode always renders clean content.
- Audit logs capture every incident.
