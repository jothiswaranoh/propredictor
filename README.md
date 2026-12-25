# Propredictor

A football prediction app. Users predict match results while the prediction window is open, earn a point for each correct prediction, and see their rank on a leaderboard. Admins manage teams, matches and users.

## Built with

- API: Python, FastAPI, MongoDB (Motor), JWT login
- Web app: React, TypeScript, Vite, Tailwind CSS

## Folders

- `api/` is the FastAPI backend. See [api/README.md](api/README.md) for setup, tests and endpoints.
- `web_app/` is the React frontend.

## Run it

Start the API and MongoDB on http://localhost:8010:

```bash
cd api
docker-compose up -d --build
```

Start the web app:

```bash
cd web_app
pnpm install
pnpm dev
```

Set `VITE_API_BASE_URL` in `web_app/.env.development` to the address of the API.
