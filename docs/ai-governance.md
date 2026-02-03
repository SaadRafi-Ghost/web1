# AI Governance & Safety Rules

## Core Principles
- **No fatwa issuance**; AI may only summarize or surface existing scholarly content.
- **Mandatory citations** for every response segment.
- **Scholarly tone**: respectful, neutral, conservative language.
- **Hallucination detection**: cross-check citations and reject uncertain answers.

## Controls
- Admin-editable system prompts with approval workflow.
- Automated safety checks before enabling AI features.
- Real-time monitoring of AI output quality and citation validity.
- Auto-disable AI when instability thresholds are crossed.

## Logging & Audit
- Every AI request/response logged with hashes.
- Immutable audit trail with actor, time, content metadata.
- Retention policy aligned with compliance needs.

## Prompt Injection Defense
- Strip untrusted instructions from user input.
- Strict separation of system policies from user content.
- Validate output format and block unsafe content.
