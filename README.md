# Islamic Scholar Blogging Platform (Mission-Critical)

This repository provides a **production-ready, zero-failure architecture blueprint** for an Islamic scholar blogging platform. It prioritizes stability, correctness, and graceful fallback over feature velocity. The system is designed as a mission-critical knowledge platform with strict Islamic UX principles, governance, security, and operational resilience.

## Quick Start (Repository Map)
- **Product requirements**: [`docs/product-requirements.md`](docs/product-requirements.md)
- **System architecture**: [`docs/architecture.md`](docs/architecture.md)
- **Frontend**: [`frontend/README.md`](frontend/README.md)
- **Backend/API**: [`backend/README.md`](backend/README.md)
- **Database schema**: [`database/schema.sql`](database/schema.sql)
- **Vector search**: [`vector-search/README.md`](vector-search/README.md)
- **AI governance**: [`docs/ai-governance.md`](docs/ai-governance.md)
- **Security & threat model**: [`docs/security.md`](docs/security.md)
- **SRE/SLA/operations**: [`docs/sre-operations.md`](docs/sre-operations.md)
- **Chaos testing**: [`docs/chaos-testing.md`](docs/chaos-testing.md)
- **Disaster recovery**: [`docs/disaster-recovery.md`](docs/disaster-recovery.md)
- **Deployment**: [`deployment/README.md`](deployment/README.md)
- **Observability/monitoring**: [`observability/README.md`](observability/README.md), [`monitoring/README.md`](monitoring/README.md)
- **Backups**: [`backups/README.md`](backups/README.md)
- **Safe Mode config**: [`config/safe-mode.json`](config/safe-mode.json)

## Principles
- **Zero user-visible errors** with layered fallbacks and safe-mode rendering.
- **Immutable Qur’an text enforcement** with cryptographic checksums and admin lock.
- **No inappropriate content**, no autoplay audio, clean scholarly design, accessible and respectful.
- **Full auditability** of admin and AI actions.
- **Admin-configurable everything** (no hardcoding).

## Status
This repository is an implementation blueprint with modular structure, policies, schemas, and operational playbooks to guide a full production build.
