# WeBlog

[![CI](https://github.com/QuantumApple99/blog-application/actions/workflows/ci.yml/badge.svg)](https://github.com/QuantumApple99/blog-application/actions/workflows/ci.yml)

A multi-user blogging platform: anyone can sign up, write posts in Markdown, keep drafts, and publish to a shared feed. Built with **Angular 18 (server-side rendered)**, an **Express API** and **SQLite**, and covered by **392 automated tests** (193 API, 199 UI).

| Feed | Post |
|---|---|
| ![Feed of latest posts](docs/screenshots/feed.png) | ![A post rendered from Markdown](docs/screenshots/post.png) |

## Features

- **Accounts:** sign up, log in and log out with server-side sessions in `httpOnly`, `SameSite=Lax` cookies; passwords hashed with bcrypt.
- **Writing:** Markdown editor; drafts and published posts; edit and delete your own posts; readable slugs for URLs.
- **Reading:** paginated home feed, a page per post, and author pages at `/u/:username`.
- **Safe rendering:** Markdown is parsed with `marked` and the HTML sanitized with `sanitize-html` before it reaches the browser.
- **Server-side rendering:** pages arrive fully rendered, so they load fast and can be indexed.

## Design decisions

- **SQLite via `better-sqlite3`:** a single-file database with synchronous queries keeps the API simple and the app runnable with zero setup. The tradeoff is a single writer, so this runs as one instance (see Deploying).
- **One server for SSR and the API:** `server.ts` serves both, so there is one process, one port and no CORS.
- **Sessions over JWTs:** server-side sessions can be revoked on logout, and an `httpOnly` cookie keeps the token away from page scripts.
- **Tests at both layers:** the API is tested over HTTP with `node:test` + `supertest`, including validation and hostile-input cases (bad page numbers, SQL-looking input, case-insensitive usernames); the UI is tested with Angular specs in headless Chrome.

## Quick start

Requires Node.js 20+ (built and tested on Node 24).

```bash
npm ci
npm run build
npm start          # http://localhost:4000
npm run seed       # optional, in a second terminal: demo posts + account demo / demo-password
```

Or with Docker:

```bash
docker compose up --build                          # http://localhost:4000
docker compose --profile tools run --rm seed       # optional demo data
```

## Tests

GitHub Actions runs the API tests, the UI tests and a production build on Node 22 and 24 for every push and pull request.

```bash
npm test              # API tests, then UI tests
npm run test:api      # API only (node:test + supertest)
npm run test:web      # Angular specs in headless Chrome (Karma); set CHROME_BIN if Chrome isn't found
```

## Development

```bash
npm run dev        # UI on http://localhost:4200, proxying /api to port 4000
```

Run `npm run build && npm start` in a second terminal for the API. Server-side rendering under `ng serve` can't reach the API, so check SSR with the built server.

## Configuration

Environment variables (see `.env.example`):

| Variable | Default | Purpose |
|---|---|---|
| `PORT` | `4000` | HTTP port |
| `DATABASE_PATH` | `./data/weblog.db` | SQLite database file |
| `NODE_ENV` | (unset) | `production` for production behaviour |
| `COOKIE_SECURE` | `false` | `true` when served over HTTPS (applied only when `NODE_ENV=production`) |
| `BCRYPT_ROUNDS` | `12` | Password hashing cost |

## Deploying

Run a single container with the persistent `/data` volume, behind HTTPS with `COOKIE_SECURE=true`, and back up the database file. Health check: `GET /api/health`.

## Limitations and next steps

- **No live demo yet.** The next step is a hosted instance on a single small VM or container service with a mounted volume.
- **Docker is untested.** The Dockerfile and compose setup were written without a Docker runtime available and haven't been run end to end.
- **Single instance only.** SQLite allows one writer; scaling out would mean moving to Postgres.
- **No rate limiting** on login or signup yet, and no CSRF token beyond the `SameSite=Lax` cookie.

## Project layout

- `api/`: Express routes (auth, posts, users), data access, and API tests
- `src/`: Angular app (pages, shared components, SSR entry points)
- `scripts/`: tooling such as the demo-data seed
- `server.ts`: SSR + API server entry point
- `docs/screenshots/`: images used in this README

npm 11 blocks dependency install scripts unless approved; the approvals for `better-sqlite3` and `esbuild` are committed in `package.json`. If `better-sqlite3` fails to load after switching Node versions, run `npm rebuild better-sqlite3`.

## License

MIT
