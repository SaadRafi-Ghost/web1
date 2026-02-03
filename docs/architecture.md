# System Architecture

## High-Level Overview
- **Frontend (PWA)**: mobile-first UI with RTL/LTR, ayah header rotator, offline fallback.
- **Backend API**: content management, scheduling, AI governance, utilities, admin controls.
- **Database**: relational core with immutable Qur’an tables and audit trails.
- **Vector Search**: semantic search for content and ayah-based topic extraction.
- **Observability**: OpenTelemetry tracing, logs, metrics, anomaly detection.

## Zero-Failure Design Principles
1. **No single point of failure**: multi-region services, read replicas, queue buffers.
2. **Graceful degradation**: static safe-mode rendering if any dependency fails.
3. **Timeout guards**: every API request has strict latency budgets.
4. **Fallbacks for all APIs**: cached responses, last-known-good snapshots.
5. **Immutable Qur’an**: checksum validation on read + write blocks.

## Data Flow (Content Lifecycle)
1. Editor drafts content with references and ayah insertion.
2. Content stored with version history and audit logs.
3. Scheduled publishing via workflow engine.
4. Frontend consumes cached, signed content bundles.

## Failure Handling
- **API outage** → serve cached JSON snapshots.
- **DB degradation** → read-only mode + static site render.
- **AI instability** → auto-disable AI features; log incident.
- **Misconfiguration** → revert to last-known-good snapshot.

## Security Boundary
- Admin APIs behind strict RBAC and MFA.
- Separate service accounts for AI, utilities, content services.
- Encrypted secrets vault with rotation policies.
