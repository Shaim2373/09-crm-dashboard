# Pipeline CRM — Lead Management MVP

A responsive CRM portfolio MVP with a Node.js API and SQLite persistence.

## Implemented
- Create, edit, delete and search lead records
- Name, company, stage and estimated value fields
- Backend API persistence using SQLite
- Register/login interface and bearer-token storage
- Optional API authentication enforcement
- Responsive interface and safe text rendering

## Run locally
Requirements: Node.js 20+ and npm.

```bash
npm install
npm test
npm start
```

Open http://localhost:3000.

## API
- `GET /api/health`
- `GET /api/leads?q=search-term`
- `GET /api/leads/:id`
- `POST /api/leads` — `{"name":"Ava","company":"Northstar","stage":"New","value":4200}`
- `PATCH /api/leads/:id`
- `DELETE /api/leads/:id`
- `POST /api/auth/register`, `POST /api/auth/login`, `GET /api/auth/me`

## Authentication and data
Authentication is optional by default. Set `AUTH_REQUIRED=true` and a random `SESSION_SECRET` of at least 32 characters to protect lead API routes. Records use `data/app.sqlite`; password hashes use `data/users.json`.

Bash:
```bash
AUTH_REQUIRED=true SESSION_SECRET="replace-with-a-random-secret-at-least-32-chars" npm start
```

PowerShell:
```powershell
$env:AUTH_REQUIRED="true"
$env:SESSION_SECRET="replace-with-a-random-secret-at-least-32-chars"
npm start
```

## Not included yet
All authenticated users currently share the same dataset; per-user record ownership/isolation is not implemented. Sales automation, activity timelines, contact/deal relationships, reporting charts, team roles and per-user record isolation. This is not a production multi-tenant CRM.

## Stack
HTML · CSS · Vanilla JavaScript · Node.js · SQLite · Node test runner

## License
MIT
