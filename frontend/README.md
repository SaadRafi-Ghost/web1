# Frontend (PWA, RTL/LTR, Islamic UX)

## Stack Recommendation
- Next.js (App Router) + TypeScript
- Tailwind CSS with RTL support (logical properties)
- PWA service worker for caching and offline support

## UX Requirements
- Mobile-first, clean scholarly design, high readability.
- RTL/LTR language toggle with persisted preference.
- **Dynamic Qur’an ayah header**:
  - Rotates every 10s with smooth transitions.
  - Uthmani Arabic + Bangla/English translation.
  - Metadata: surah, ayah number, theme.
  - Pause/play controls.
  - Thematic scheduling: Ramadan, Jumu‘ah, time-based.
- No autoplay audio, no inappropriate imagery.

## Accessibility
- WCAG 2.2 AA compliance.
- High contrast mode and adjustable font sizes.
- Arabic text rendered with readable, verified fonts.

## Offline & Caching
- Cache-first for content.
- Stale-while-revalidate for dynamic modules.
- Offline fallback routes (Safe Mode)
