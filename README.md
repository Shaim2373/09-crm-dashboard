# Pipeline CRM — Customer Relationship Dashboard

A responsive full-stack CRM portfolio application for managing a small sales pipeline.

## Features
- Lead list with search/filter
- Create, edit and delete leads
- Track company, contact name, stage and estimated value
- Backend API persistence using SQLite
- Register/login interface with bearer-token storage
- Optional API authentication enforcement
- Responsive dashboard and status feedback

The browser UI reads and writes CRM records through the Node.js API. The browser stores only the optional session token.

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

## Authentication and storage
Authentication is optional by default. To require a valid bearer token for CRM API routes, set `AUTH_REQUIRED=true` and provide a random `SESSION_SECRET` of at least 32 characters.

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

CRM records use SQLite in `data/app.sqlite`; account hashes are stored in `data/users.json`.

## Scope
Authenticated accounts currently share the same application workspace; per-user tenant/record ownership isolation is not implemented. This is a portfolio MVP, not a production multi-tenant CRM. Add tenant-level data isolation, HTTPS, backups, rate limiting and operational monitoring before public production use.

## Stack
HTML · CSS · Vanilla JavaScript · Node.js · SQLite · Node test runner

## License
MIT
