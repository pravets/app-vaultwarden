# Vaultwarden 1.37.5

## 🚨 Security Fixes (Upstream)

This release contains security fixes from upstream Vaultwarden. **We strongly advise updating as soon as possible.**

- **Website icons** — [GHSA-x9cq-f669-vrr4](https://github.com/dani-garcia/vaultwarden/security/advisories/GHSA-x9cq-f669-vrr4) (**Medium**, 5.3)
- **Emergency access** — [GHSA-9pjj-f9g5-3x4c](https://github.com/dani-garcia/vaultwarden/security/advisories/GHSA-9pjj-f9g5-3x4c) (**Medium**, 4.3)

> These are private for now, pending CVE assignment and publishing at a later date.

## ⬆️ What's Changed

### Vaultwarden Server

- Bumped Vaultwarden to **1.37.5** ([upstream release](https://github.com/dani-garcia/vaultwarden/releases/tag/1.37.5))
- Bundled web vault updated to v2026.10.1
- **Note:** This update is required for web vault 2026.7.1+ to turn two-step login methods on or off, and for 2026.9.0+ to take over an account through emergency access.

### Base Image & Dependencies

- debian-base: 9.3.0 → 9.5.2
- libmariadb-dev-compat: 1:11.8.6 → 1:11.8.9+ds
- libpq5: 17.10 → 17.12
- nginx: 1.26.3-3+deb13u7 → 1.26.3-3+deb13u12
- sqlite3: 3.46.1-7+deb13u1 → 3.46.1-7+deb13u2

### CI/CD

- hassio-addons/workflows: v2.0.6 → v5.0.0
- Renovate: switched from Repology to native deb datasource for apt pins

### Fixes

- Fixed nginx pin mismatch with nginx-common (deb13u12)
- Reverted s6-overlay user bundle migration (incompatible with debian-base 9.3.0 in CI)

## ⚠️ Upgrade Notes (from upstream)

- **Web vault:** the bundled web vault is now v2026.10.1. If you serve your own web vault older than v2026.7.1, you might have compatibility issues.
- **Configuration:** invalid values now stop startup with an error. Numeric options have tighter types — negative or too large values are rejected (e.g. above 65535 for `LOGIN_RATELIMIT_MAX_BURST`, `TRASH_AUTO_DELETE_DAYS`, `EVENTS_DAYS_RETAIN` or `SMTP_TIMEOUT`, or above 255 for `EMAIL_ATTEMPTS_LIMIT`).

## 📦 Full Diff

[Compare v1.37.1...v1.37.5](https://github.com/pravets/app-vaultwarden/compare/v1.37.1...v1.37.5)
