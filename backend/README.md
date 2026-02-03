# Backend/API Services

## Service Boundaries
- **Content Service**: posts, versions, scheduling, SEO metadata.
- **Qur’an Service**: immutable ayah data, checksum validation.
- **Admin Service**: RBAC, settings, audit logs, feature flags.
- **AI Service**: governed AI features with strict safety policies.
- **Utility Service**: prayer times, Qibla, Hijri, zakat.

## API Principles
- All endpoints have **timeouts, retries, and fallbacks**.
- Response caching with ETags and versioned snapshots.
- Strict input validation and sanitization.

## Safe Mode
- Read-only mode with static cached content.
- Admin toggle with audit log.
