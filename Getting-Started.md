## Requirements

- Docker with Compose
- Node 22.12 or later
- [uv](https://docs.astral.sh/uv/), only to run backend checks outside Docker

## Start it

```sh
git clone https://github.com/ahmershahdev/baithak.git
cd baithak
npm install
npm run dev
```

`npm run dev` starts MySQL 8.4, Redis, the backend (migrations run on start) and a Celery worker in
Docker, waits until they are healthy, then starts the web app at <http://localhost:5173>. Vite
proxies `/api`, `/ws`, `/admin` and `/health` to the backend at <http://localhost:8000>.

| Command | What it does |
|---|---|
| `npm run dev` | Start the stack and the web app |
| `npm run stop` | Stop the containers |
| `npm run logs` | Follow the backend and worker logs |

Compose has local defaults for every setting. Copy `.env.example` to `.env` only to change one.
Email is printed to the worker log unless `RESEND_API_KEY` is set, and reCAPTCHA is off until its
keys are.

## Demo data

Two invented teams with about four months of conversations, threads and issues:

```sh
docker compose exec backend python manage.py seed_demo --password "pick-a-password"
```

Sign in as `amna@chai-and-code.example` (a software studio) or `ayesha@monsoon-press.example` (a
newsroom). Add `--reset` to start over. Everyone in it is made up and never gets email.

## Checks

Backend checks run against the MySQL from Compose, never SQLite:

```sh
docker compose exec -e DJANGO_SETTINGS_MODULE=config.settings.test backend \
  sh -c "ruff check . && ruff format --check . && mypy . && pytest"
```

Web app:

```sh
cd frontend
npm run typecheck && npm run lint && npm run format:check
npm test
npm run contrast
```

## Screenshots

With the stack and `npm run dev` running: `cd frontend && npm run screenshots` (Playwright).
