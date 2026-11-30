# IdentityHub: Centralized Identity Provider with Keycloak

A self-hosted Identity Provider built with Keycloak and Docker for a Zero Trust architecture. It issues signed JWTs that carry both user identity and group membership.

## Features
- Keycloak 26.8.2 running in Docker
- Isolated realm: `zerotrust`
- Groups: `engineers`, `admins`
- Confidential OIDC client `zt-app` (authorization code flow)
- Group Membership mapper: `groups` claim in ID, access, and userinfo tokens
- Multi-factor authentication (TOTP) enforced at the IdP

## How to run
1. Install Docker Desktop.
2. Run: `docker compose up -d`
3. Open http://localhost:8080 (admin / admin, lab use only).
4. Import `realm-export.json` via Create realm > Browse, or recreate the setup using the report.
5. Discovery endpoint: http://localhost:8080/realms/zerotrust/.well-known/openid-configuration

## Test results
All six functional tests passed. See `docs/` and `screenshots/`.

## Security notes
This is a development configuration (`start-dev`): no TLS, demo accounts, in-memory database. Do not use in production. No secrets are stored in this repository.

## Demo
https://drive.google.com/file/d/1FuF3zCQZIWjzX2mfSHdje7CgSIeJIaZP/view?usp=sharing

Author: Yogesh Bansode
