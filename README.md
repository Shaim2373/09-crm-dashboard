# Pipeline CRM — Customer Relationship Dashboard

Responsive CRM dashboard with browser-local interactions and a separately testable Node.js API.

## Browser UI
- Manage lead records and sales stages
- Search/filter contacts
- Review pipeline values
- Local sample data and localStorage persistence

The browser UI currently stores data in localStorage; it is **not yet wired to the REST API**.

## REST API
The Node.js API provides CRUD, search, validation, SQLite persistence, health checks, and optional bearer-token authentication.

- `GET /api/health`
- `GET /api/leads?q=search-term`
- `GET /api/leads/:id`
- `POST /api/leads` — `{"name":"Ava","company":"Northstar","stage":"New","value":4200}`
- `PATCH /api/leads/:id`
- `DELETE /api/leads/:id`
- `POST /api/auth/register`, `POST /api/auth/login`, `GET /api/auth/me`

## Run and test
Requirements: Node.js 20+ and npm.

```bash
npm install
npm test
npm start
```

Open http://localhost:3000. The API is available under `/api`.

To require authentication for CRM API routes, set a random `SESSION_SECRET` of at least 32 characters and enable `AUTH_REQUIRED=true` before starting the server.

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

User credentials are stored in `data/users.json`; CRM records use SQLite in `data/app.sqlite`. Keep `data/` private and backed up.

## Limitations
The browser UI and API are separate at this version. Authentication is optional unless enabled with the environment variables above. This is a portfolio MVP, not a production multi-tenant CRM.

## Stack
HTML · CSS · Vanilla JavaScript · Node.js · SQLite · Node test runner

## License
MIT
