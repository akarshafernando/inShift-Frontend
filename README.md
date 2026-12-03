# InShift Frontend

React + Vite single-page app for **InShift** — a workforce attendance, presence-verification and shift-management platform. It provides separate employee and admin experiences backed by the InShift Spring Boot API.

---

## Contents

- [Feature highlights](#feature-highlights)
- [Tech stack](#tech-stack)
- [Architecture](#architecture)
- [Getting started](#getting-started)
- [Configuration](#configuration)
- [Authentication and session handling](#authentication-and-session-handling)
- [Roles and routes](#roles-and-routes)
- [Employee experience](#employee-experience)
- [Admin experience](#admin-experience)
- [Presence checks, geofencing and passkeys](#presence-checks-geofencing-and-passkeys)
- [Push notifications](#push-notifications)
- [Mobile demo over HTTPS with ngrok](#mobile-demo-over-https-with-ngrok)
- [Project structure](#project-structure)
- [Scripts](#scripts)
- [Build and deploy](#build-and-deploy)
- [Troubleshooting](#troubleshooting)
- [Security notes](#security-notes)
- [Contributing](#contributing)

---

## Feature highlights

### Authentication and session

- Login against the backend with access + refresh tokens.
- Access tokens are attached to every request by an Axios interceptor.
- On a `401`, the client refreshes the access token once and replays the original request.
- Concurrent requests wait for the same refresh instead of firing duplicate refreshes.
- If the refresh fails, the session is cleared and the user is sent to `/login`.
- Forced password change is enforced before any dashboard is shown.

### Employee

- Overview with attendance, presence-check, trusted-device and overtime cards.
- Attendance check-in / check-out with daily status and logs.
- Presence-check response flow with biometric proof and GPS.
- Attendance correction requests.
- Shift schedule and overtime accept/decline.
- Notification permission and FCM token registration.
- Security page for trusted-device and passkey management.

### Admin

- Dashboard with present/absent/late/pending/incomplete/overtime stats.
- Employee, branch and shift management.
- Attendance rules, dashboards, pending approvals and daily summaries.
- Attendance report generation/export.
- Presence-check triggering and analytics.
- Attendance corrections and overtime decisions.
- Device-enrollment approval/rejection.
- Push-notification testing.
- Attendance intelligence and AI pattern scanning.

### Platform

- Location-aware maps with Leaflet / React Leaflet.
- Firebase Cloud Messaging web push.
- Device fingerprinting for trusted-device flows.
- WebAuthn passkeys via `@github/webauthn-json`.

---

## Tech stack

| Layer | Technology |
| --- | --- |
| UI | React 19, React DOM 19 |
| Build | Vite 7 |
| Routing | React Router 7 |
| State | Zustand 5 |
| HTTP | Axios 1 |
| Styling | Tailwind CSS 3, Framer Motion |
| Charts | Recharts 3 |
| Icons | Lucide React |
| Maps | Leaflet, React Leaflet 5 |
| Push | Firebase 12 (Cloud Messaging) |
| Passkeys | `@github/webauthn-json` |
| Lint | ESLint 9 |

---

## Architecture

```text
Browser (React SPA)
   │
   │  fetch/axios → /api/*
   ▼
Vite dev server (port 5173)
   │  proxy /api → http://localhost:8080
   ▼
InShift Spring Boot API (port 8080)
```

- The app always calls the relative `/api` base URL.
- In development, Vite proxies `/api` to `http://localhost:8080`.
- In the phone demo, ngrok exposes the Vite server over HTTPS, and Vite keeps proxying API calls to the local backend — so the phone only ever talks to one origin.
- Auth state is persisted in `localStorage`; see `src/features/auth/store.js`.

---

## Getting started

### Prerequisites

- **Node.js 20+** (required by Vite 7)
- npm
- The InShift backend running on `http://localhost:8080`

### Install and run

```bash
npm install
npm run dev
```

Open <http://localhost:5173>.

Start the backend first (see the backend README). If the backend runs on a different host or port, update the proxy in `vite.config.js`.

### First login

Use an account created by the backend (bootstrap admin or seeded employee). New accounts that still have a temporary password are redirected to `/force-change-password` before they can reach a dashboard.

---

## Configuration

### Vite dev server (`vite.config.js`)

| Setting | Purpose |
| --- | --- |
| `server.host` | `0.0.0.0` so the dev server is reachable from a phone/LAN |
| `server.port` | `5173` |
| `server.allowedHosts` | Hostnames allowed to reach the dev server (must include the ngrok hostname) |
| `server.proxy["/api"]` | Forwards API calls to `http://localhost:8080` |

### Firebase (`src/lib/firebase.js`)

Holds the Firebase web app configuration and the VAPID public key. These are **public client identifiers**, not server secrets. Real protection comes from Firebase project rules and backend authorization.

### Service worker (`public/firebase-messaging-sw.js`)

Handles background push messages and notification clicks. Notification click handling uses `src/lib/swNavigation.js` to route to the right page.

### Backend dependency

The frontend expects the backend API at `/api/v1`. The backend's WebAuthn relying-party ID and origin must also match the browser origin — see [Presence checks, geofencing and passkeys](#presence-checks-geofencing-and-passkeys).

---

## Authentication and session handling

1. `Login` posts credentials to `/api/v1/auth/login`.
2. The returned access token, refresh token and user are stored by the Zustand store in `localStorage` under `inshift_access_token`, `inshift_refresh_token` and `inshift_user`.
3. `src/lib/api.js` attaches `Authorization: Bearer <accessToken>` to every request.
4. When a request fails with `401`, the interceptor:
   - calls `POST /api/v1/auth/refresh` once,
   - updates the stored access token,
   - replays the original request and any queued requests.
5. If refresh fails, or the replayed request is still `401`, the session is cleared and the browser navigates to `/login`.

Login and refresh endpoints are excluded from the retry loop to avoid infinite recursion.

The backend returns:

| Status | Meaning |
| --- | --- |
| `401` | Invalid credentials, missing/expired/invalid token |
| `403` | Authenticated but insufficient role |
| `400` | Validation or business-rule failure |
| `404` | Resource not found (e.g. no active presence check) |

---

## Roles and routes

`ProtectedRoute` in `src/App.jsx` checks the stored token and role.

| Route | Access | Description |
| --- | --- | --- |
| `/` | Public | Landing page |
| `/login` | Public | Login |
| `/force-change-password` | Authenticated | Forced password change |
| `/unauthorized` | Public | 403 page |
| `/emp/*` | `EMPLOYEE`, `SUPERVISOR`, `HR`, `ADMIN` | Employee dashboard |
| `/admin/*` | `ADMIN` | Admin dashboard |

Employee sub-routes:

| Route | Page |
| --- | --- |
| `/emp` | Overview |
| `/emp/notifications` | Notifications |
| `/emp/attendance` | Attendance |
| `/emp/presence-check` | Presence Check |
| `/emp/corrections` | Corrections |
| `/emp/verify` | Verify |
| `/emp/shifts` | My Shifts |
| `/emp/ot` | My OT |
| `/emp/security` | Security |

Admin sub-routes:

| Route | Page |
| --- | --- |
| `/admin` | Overview |
| `/admin/employees` | Employees |
| `/admin/branches` | Branches |
| `/admin/georules` | Geo Rules |
| `/admin/attendance` | Attendance |
| `/admin/attendance-corrections` | Corrections |
| `/admin/intelligence` | Intelligence |
| `/admin/ai-pattern-scanner` | AI Pattern Scanner |
| `/admin/presence-checks` | Presence Checks |
| `/admin/attendance-rules` | Attendance Rules |
| `/admin/shifts` | Shift Settings |
| `/admin/overtime` | Overtime |
| `/admin/device-enrollment` | Device Requests |
| `/admin/attendance-report` | Attendance Report |

---

## Employee experience

- **Overview** — summarizes attendance, presence checks, trusted-device state and overtime, with quick links to each module.
- **Attendance** — check-in/check-out, today's status and recent logs.
- **Presence Check** — fetches the active check, captures location and completes biometric verification for approved devices.
- **Corrections** — submits missed-punch and attendance-fix requests.
- **Shifts** — shows assigned and upcoming shifts.
- **My OT** — overtime history and accept/decline actions.
- **Notifications** — requests browser permission, registers an FCM token and shows whether this browser is registered.
- **Security** — trusted device and passkey management.

The employee dashboard also listens for foreground push messages and displays them while the app is open.

---

## Admin experience

- **Overview** — present, absent, late, pending approvals, incomplete and overtime stats for today.
- **Employees / Branches / Geo Rules** — manage people, locations and allowed check-in zones.
- **Attendance** — dashboards, pending approvals and summaries.
- **Corrections / Overtime** — review and decide employee requests.
- **Intelligence** — attendance intelligence and risk views.
- **AI Pattern Scanner** — company-wide suspicious-pattern analysis.
- **Presence Checks** — trigger checks and review history/analytics.
- **Attendance Rules / Shift Settings** — configure working rules and shifts.
- **Device Requests** — approve or reject trusted-device enrollment.
- **Attendance Report** — generate and export attendance reports.

---

## Presence checks, geofencing and passkeys

- Attendance punches include GPS coordinates and are validated against the employee's branch geofence.
- Presence checks require a biometric proof token from an approved device plus the current location.
- Passkeys use WebAuthn, which requires the **browser origin** to match the backend relying-party ID (`rpId` / `origins` in the backend's `WebAuthnConfig`).
- Passkey registration on a new device also requires a recent password login.

### Local desktop

For desktop-only passkey testing, the backend `WebAuthnConfig` must use:

```java
.id("localhost")
.origins(Set.of("http://localhost:5173"))
```

`http://localhost` is treated as a secure context by browsers, so no HTTPS is needed on the desktop.

### Phone

Phones need HTTPS, so the demo uses ngrok. The backend's hardcoded `rpId`/origin and `vite.config.js` `allowedHosts` must both match the ngrok hostname exactly.

---

## Push notifications

Push uses Firebase Cloud Messaging (FCM) with a service worker.

### How it works

1. `src/lib/firebase.js` initializes the Firebase app and messaging, and exposes the VAPID key.
2. `src/lib/notifications.js` registers `/firebase-messaging-sw.js`, requests notification permission and obtains an FCM token.
3. The token is registered with the backend via `POST /api/v1/emp/device-tokens/register`.
4. `public/firebase-messaging-sw.js` shows background notifications and handles clicks.
5. The employee dashboard displays foreground messages.

### Enabling on a device

1. Open the app in Chrome over HTTPS (or on `localhost`).
2. Log in as an employee.
3. Go to **Notifications**.
4. Click **Enable Notifications** and allow the browser prompt.
5. The page should show the current browser as registered.

### Requirements and limits

- Web push requires a **secure context**: `https://` or `http://localhost`.
- Notification permission must be granted.
- If it says "Enabled" but delivery fails, disable and re-enable so a fresh token is minted.
- The in-app/embedded browser commonly blocks notifications and geolocation — test with normal Chrome.
- iOS web push requires iOS 16.4+ and the site added to the Home Screen.
- Android Chrome is the easiest demo path.

### Backend expectations

- The backend deactivates tokens FCM reports as `UNREGISTERED` or `SENDER_ID_MISMATCH`, so stale tokens stop breaking sends.
- `POST /api/v1/admin/notifications/test` returns:
  - `200` when delivery succeeds,
  - `400 No active notification tokens found` when no device is registered,
  - `400 Failed to send test notification...` when every token was rejected.

---

## Mobile demo over HTTPS with ngrok

1. Start the backend on `8080`.
2. Start the frontend:

   ```bash
   npm run dev
   ```

3. Start ngrok against the frontend:

   ```bash
   ngrok http --url=provocatively-televisional-wei.ngrok-free.dev 5173
   ```

   On a free plan without a reserved domain, run `ngrok http 5173` and use the generated URL.

4. Make sure the tunnel hostname matches:
   - backend `WebAuthnConfig.java` → `rpId` and `origins`
   - this repo's `vite.config.js` → `server.allowedHosts`

5. Open the HTTPS URL on the phone, log in, and enable notifications.

Restart the backend after changing `WebAuthnConfig`. No extra proxy is needed: Vite forwards `/api` to the local backend.

---

## Project structure

```text
src/
  App.jsx                     # top-level routes + role guards
  main.jsx                    # app entry
  pages/
    Landing.jsx
    auth_pages/               # login shell + login page
    emp/                      # employee dashboard shell
    admin/                    # admin dashboard shell
  features/
    auth/store.js             # Zustand auth/session store (localStorage)
    employee/                 # employee pages + notifications + security
    admin/                    # admin pages
  lib/
    api.js                    # Axios client + refresh-on-401 interceptor
    firebase.js               # Firebase app + messaging + VAPID key
    notifications.js          # FCM token registration
    fcm.js                    # messaging helpers
    deviceFingerprint.js      # persisted device identity
    swNavigation.js           # service-worker notification navigation
    cn.js                     # class-name helper
public/
  firebase-messaging-sw.js    # background push service worker
  noti_logo.png
```

---

## Scripts

| Command | Description |
| --- | --- |
| `npm install` | Install dependencies |
| `npm run dev` | Start the Vite dev server on `http://localhost:5173` |
| `npm run build` | Production build to `dist/` |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint |

---

## Build and deploy

```bash
npm run build
```

The output is written to `dist/`. Serve it with any static host and route all unknown paths to `index.html` (SPA fallback).

For production:

- Serve over HTTPS so notifications, geolocation and WebAuthn work.
- Point the backend's WebAuthn RP ID/origin at the real domain.
- Proxy or allow `/api` to the backend from the same origin.
- Update `server.allowedHosts` only for development; production hosts are governed by your web server.

---

## Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Redirected to `/login` immediately | No token or refresh failed | Log in again; check the backend is running |
| Everything returns `401` in a loop | Refresh token invalid/expired | The app clears the session and redirects; log in again |
| `403` after login | Role not allowed for that route | Use an `ADMIN` account for `/admin/*` |
| "Failed to fetch" / network error | Backend not running or wrong proxy target | Start the backend on `8080` or fix `vite.config.js` |
| Notifications can't be enabled | Not a secure context, or permission blocked | Use HTTPS or `localhost`; allow notifications in the browser |
| "Enabled" but no push arrives | Stale token | Disable and re-enable notifications to mint a fresh token |
| Push says `SENDER_ID_MISMATCH` | Frontend and backend use different Firebase projects | Align `src/lib/firebase.js`, `firebase-messaging-sw.js` and the backend service account |
| Geolocation denied | Permission blocked | Allow location; use HTTPS |
| Passkey error about origin/RP ID | Browser origin ≠ backend `rpId`/`origins` | Align `WebAuthnConfig` with the URL you open |
| Blank page after deploy | Missing SPA fallback | Rewrite unknown paths to `index.html` |

> **403 must not be treated as a login failure.** Only `401` triggers a token refresh; `403` means the identity is valid but the role is insufficient.

---

## Security notes

- Firebase web API keys and the VAPID key are public client identifiers, not secrets.
- Access and refresh tokens are stored in `localStorage`; protect against XSS and avoid injecting untrusted HTML.
- The device fingerprint in `localStorage` is an identifier, not a hardware attestation.
- Never commit real backend secrets (DB password, JWT secret, service-account JSON) to this or any repo.
- Review Firebase rules and backend authorization before exposing the app publicly.

---

## Contributing

1. Create a branch:

   ```bash
   git checkout -b feature/my-change
   ```

2. Make and test your changes:

   ```bash
   npm run lint
   npm run build
   ```

3. Commit, push and open a pull request against `main`.

---

## Contributors

- Akarsha Fernando
