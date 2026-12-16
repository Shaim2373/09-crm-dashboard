# REST API

Base URL: `http://localhost:3000`

- `GET /api/health` health check
- `GET /api/leads?q=term` list/search
- `GET /api/leads/:id` retrieve one
- `POST /api/leads` create; required fields: `name`, `company`, `stage`, `value`
- `PATCH /api/leads/:id` partial update
- `DELETE /api/leads/:id` delete

Run `npm start` and `npm test`. Data persists in a local JSON file under `data/`. This is a development API: authentication, authorization, rate limiting, and production database support are not implemented yet. Do not expose it publicly as-is.
