# InShift Frontend

React + Vite frontend for **InShift**, an employee attendance and shift management
platform. It provides separate employee and admin dashboards for attendance,
presence checks, corrections, overtime, device enrollment and push notifications.

## Features

- JWT authentication with access/refresh token rotation
- Role-based routing for `EMPLOYEE`, `SUPERVISOR`, `HR` and `ADMIN`
- Employee dashboard: attendance, presence check, corrections, shifts,
  overtime, security and notifications
- Admin dashboard: employees, branches, attendance rules/reports/intelligence,
  presence checks, corrections, overtime, device enrollment, shift settings
  and AI pattern scanning
- Location-aware presence checks with Leaflet maps
- Firebase Cloud Messaging push notifications
- Device fingerprinting for trusted-device flows

## Tech stack

- React 19 + Vite 7
- React Router 7
- Zustand for auth/session state
- Axios with automatic token refresh
- Tailwind CSS 3, Framer Motion, Recharts, Lucide icons
- Leaflet / React Leaflet
- Firebase (Cloud Messaging)

## Getting started

Requirements: **Node.js 20+** (required by Vite 7).

```bash
npm install
npm run dev
```

The app runs at http://localhost:5173.

The dev server proxies `/api` to `http://localhost:8080`
(see `vite.config.js`). Start the backend on port `8080`, or update the proxy
target to match your backend.

## Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite dev server |
| `npm run build` | Build for production |
| `npm run preview` | Preview the production build |
| `npm run lint` | Run ESLint |

## Project structure

```
src/
  App.jsx                 # routes and role guards
  main.jsx                # app entry point
  features/
    auth/                 # auth store and session handling
    employee/             # employee-facing features
    admin/                # admin-facing features
  lib/
    api.js                # Axios client + refresh-token interceptor
    firebase.js           # Firebase app and messaging config
    notifications.js      # FCM token registration
    deviceFingerprint.js  # local device identity
  pages/                  # landing, login and dashboard shells
public/
  firebase-messaging-sw.js
```

## Routes

| Route | Access |
| --- | --- |
| `/` | Public landing page |
| `/login` | Public login |
| `/force-change-password` | Authenticated users required to change password |
| `/emp/*` | Employee, supervisor, HR and admin |
| `/admin/*` | Admin only |

## Notifications

Firebase web configuration lives in `src/lib/firebase.js` and the service worker
`public/firebase-messaging-sw.js`. Firebase web API keys are public client
identifiers, not server secrets — protection comes from Firebase security rules
and backend authorization. Review those rules before deploying publicly.

## Contributors

- Akarsha Fernando

## Contributing

1. Create a branch: `git checkout -b feature/my-change`
2. Commit your changes.
3. Push the branch and open a pull request against `main`.

Please run `npm run lint` and `npm run build` before opening a pull request.
