# Security & Threat Model

## Threats
- Prompt injection and AI misuse.
- Content tampering, especially Qur’an text integrity.
- Credential theft and privilege escalation.
- Abuse of admin settings or API keys.

## Controls
- CSP with strict script-src and image-src policies.
- Input sanitization and output encoding at all layers.
- Rate limiting and IP-based throttling.
- Encrypted secrets in vault with rotation.
- Immutable Qur’an table with hash verification.
- RBAC with least privilege + MFA for admins.

## Audit Trails
- Every admin action logged and immutable.
- Tamper-evident storage for audits.

## Data Privacy
- Encrypt data at rest and in transit.
- Limit PII; minimize data collection.
