# AsOne4Health

Telemedicine platform for doctor–patient appointments and multidisciplinary
medical meetings (RCP). Developed at Data2Innov (Technopole, Sousse).

> Source code is private (company project). This page describes the
> architecture and my contribution.

## What it does
- Patient and doctor web apps with appointment booking
- Doctor directory and colleague invitations
- RCP: multi-doctor video consultations (Jitsi) for collaborative decisions
- Notifications and conflict checks for appointments
- Health-data integration (Withings API)

## Architecture
patient-webapp (Next.js) + doctor-webapp (Next.js)
        -> backend-webapi (FastAPI) -> CouchDB
Authentication: Keycloak (OIDC / JWT)
Everything runs in Docker Compose (dev watch and stop scripts).
CI: GitHub Actions (build and tests)

## Stack
FastAPI, Python (uv, ruff), Next.js, CouchDB, Keycloak, Docker Compose,
GitHub Actions, Jitsi

## My contribution
- Backend: invitation services, appointment conflict detection, notifications
- Frontend: doctor directory, calendar and colleague-invitation components
- RCP feature: invite colleagues to a distant consultation
- Docker/CI workflow, code review fixes (security checks, auth)

## Screenshots
(add blurred or fake-data screenshots)
