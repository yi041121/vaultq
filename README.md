# VaultQ — Smart IoT Lost & Found Locker Management System

A campus lost-and-found platform paired with an ESP32-controlled locker unit. Students report lost
or found items with photo evidence, staff review and approve claims, and the locker only opens when
a valid claim is verified at the device via QR.

**Live app:** https://vaultq-fawn.vercel.app
**Hardware prototype video:** https://drive.google.com/file/d/1xA3E8l8l_JEw-a_AzlvDNSniEk2bvZlP/view

> Final-year project — Bachelor of Information Technology (Hons) in Software Systems Development,
> TAR UMT Sabah.

---

## Features

**Student portal**
- Report lost or found items, with camera capture, cropping and image compression
- Search the found-item inventory and get matched suggestions against a report
- Submit a claim with photo evidence and track its status through review
- QR-based pickup, in-app notifications, profile and barcode management

**Admin dashboard**
- Account management (create, disable, issue temporary passwords, force password change)
- Claim review workflow with concurrency handling and audit history
- Inventory, locker and report management with analytics and exportable summaries
- Activity log, notification job monitor and system health views

**Hardware (ESP32 locker)**
- ESP32 unit with QR scanner, relay-driven solenoid lock and LCD display
- Device identification and verification endpoints, so a locker only actuates for an approved,
  unexpired claim rather than any scanned code
- Barcode/QR decoding shared between the web scanner and the device flow

---

## Architecture

```
                     ┌─────────────────────────────────────────┐
                     │  Next.js App Router (TypeScript)        │
   Student / Admin ──┤  Server Components + Client Components  │
                     │  REST API routes (/api/*)               │
                     └───────────────┬─────────────────────────┘
                                     │ Prisma
                                     ▼
                          ┌──────────────────────┐
                          │ PostgreSQL (Neon)    │
                          │ 6 migrations         │
                          └──────────────────────┘
                                     ▲
                                     │ hardware identify / verify
                     ┌───────────────┴──────────────┐
                     │  ESP32 locker unit           │
                     │  QR scanner → relay → lock   │
                     │  LCD status display          │
                     └──────────────────────────────┘
```

---

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | Next.js (App Router), React, TypeScript, Tailwind CSS, shadcn/Base UI |
| Backend | Next.js API routes, Prisma ORM, PostgreSQL (Neon serverless driver) |
| Auth | JWT sessions (`jsonwebtoken`), `bcryptjs` password hashing, Google OAuth |
| QR / barcode | `qrcode`, `html5-qrcode`, `@undecaf/zbar-wasm`, `jsbarcode` |
| Media | `sharp`, `heic2any`, `react-easy-crop` for compression, validation and cropping |
| Deployment | Vercel + Neon Postgres |

---

## Security

- All secrets come from environment variables; `.env` is git-ignored and only `.env.example` is
  committed
- `JWT_SECRET` is validated at startup (minimum 32 characters, no fallback) so the app fails closed
- Password hashing with bcrypt; session tokens are signed and rotated on password change
- Per-route authentication and rate limiting on login, registration and password reset
- Audit logging for administrative actions
- Server-side image validation and re-encoding rather than trusting client uploads
- Pickup flow verifies claim state, ownership and expiry before the locker is released

---

## Run locally

```bash
npm install
cp .env.example .env        # set DATABASE_URL and JWT_SECRET
npx prisma migrate dev
npm run dev                 # http://localhost:3000
```

Production build:

```bash
npm run build
npm start
```

---

## Tests

Regression suites live in `tests/`, covering authentication and session security, claim lifecycle
and transitions, pickup security, image validation, notification outbox delivery, and UI
regressions:

```bash
node tests/claim-review-regression.test.cjs
node tests/pickup-security-regression.test.cjs
node tests/session-regression.test.cjs
```

---

## Design documentation

Written during development and kept in `docs/`:

- `claim-report-lifecycle.md` — how reports become claims
- `pickup-security.md` — threat model for locker release
- `notification-outbox.md` — reliable delivery design
- `auth-session-rollout.md`, `password-reset.md` — auth decisions
- `security-hardening-follow-up.md`, `system-review-2026-11-16.md` — review notes

---

## Author

**Chai Zhen Yi** — full-stack development, database design, ESP32 integration, testing and
documentation.
