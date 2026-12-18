# Changelog - AXION Hub

All notable changes to the AXION Hub project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [2026-12-23] - Holiday Season Feature

### Added
- **Holiday Theme System**: Additive CSS module (`assets/css/holiday.css`) for Christmas and New Year themes.
  - Christmas: Red/gold color palette, snowflakes, animated falling particles.
  - New Year: Silver/blue color palette, confetti, animated falling particles.
  - CSS does not modify core stylesheet; fully additive and responsive.
- **Holiday JavaScript Module** (`assets/js/holiday.js`):
  - Auto-detects holiday windows: Christmas (25–26 Dec), New Year (1–2 Jan).
  - Auto-cleanup after 3 Jan: themes and greetings disappear automatically.
  - Manual preview for QA: `?holiday=christmas`, `?holiday=newyear`, `?holiday=off`.
  - LocalStorage-based dismissal: users can dismiss greeting cards for the current year.
  - Respects `prefers-reduced-motion` and viewport-based particle budgets.
  - Internationalization (ID/EN) for greeting messages and button labels.
  - Event-driven re-render on language change and visibility restore.
- **Greeting Cards**:
  - Animated, dismissable cards with holiday icon and localized message.
  - "Selamat Natal 2026!" (Indonesian) / "Merry Christmas 2026!" (English).
  - "Selamat Tahun Baru 2027!" (Indonesian) / "Happy New Year 2027!" (English).
- **Particle Systems**:
  - Snowflakes (❅ ❆ •) with random size, opacity, duration, and delay for Christmas.
  - Confetti (6 colors) with random size, opacity, duration, and delay for New Year.
  - Responsive density: ~46 particles on desktop, ~34 on mobile.
- **Integration**:
  - Holiday assets linked in all 7 pages: `index.html`, `donate.html`, `social-media.html`, `romance-engine.html`, `axion.html`, `settings.html`, `404.html`.
  - No changes to core `assets/css/styles.css` or `assets/js/app.js`; fully additive.

### Technical Notes
- Holiday module is a stand-alone IIFE to avoid side-effects on existing code.
- Uses CSS custom properties and media queries for responsive behavior.
- No external dependencies; all assets are internal.

---

## [2026-12-23] - Initial Release

### Added
- Responsive static site for Cloudflare Pages.
- Pages: Home, Donate, Social Media, Romance Engine, AXION Neuralis, Settings, 404.
- Dark/Light theme with persisted user preference.
- Indonesian/English language switching.
- Mobile navigation with keyboard Escape support and focus restoration.
- QR modal with accessibility support.
- PayPal, DANA, WhatsApp, Telegram, TikTok QR actions.
- Video playback with graceful fallback when assets are missing.
- SVG interface icons.
- Security headers in `_headers`.
