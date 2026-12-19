# WeBlog

[![CI](https://github.com/QuantumApple99/blog-application/actions/workflows/ci.yml/badge.svg)](https://github.com/QuantumApple99/blog-application/actions/workflows/ci.yml)

A multi-user blogging platform. Users sign up, write posts in Markdown, save drafts and publish to a shared feed. It's built with Angular 18 (server-side rendered), an Express API and SQLite, and has 392 automated tests (193 API, 199 UI).

| Feed | Post |
|---|---|
| ![Feed of latest posts](docs/screenshots/feed.png) | ![A post rendered from Markdown](docs/screenshots/post.png) |

## Features

- Sign up, log in and log out. Sessions are stored on the server and identified by an `httpOnly`, `SameSite=Lax` cookie; passwords are hashed with bcrypt.
- A Markdown editor with drafts, editing and deleting your own posts, and readable URL slugs.
- A paginated home feed, a page for each post, and author pages at `/u/:username`.
- Markdown is parsed with `marked` and the HTML is sanitized with `sanitize-html` before it reaches the browser.
- Pages are rendered on the server, so they load quickly and search engines can index them.

## Design decisions

- I used SQLite through `better-sqlite3` because a single-file database with synchronous queries keeps the API simple and needs no setup. The downside is that SQLite allows only one writer, so the app runs as a single instance (see Deploying).
- `server.ts` serves both the server-rendered pages and the API, so there's one process and one port, and no CORS to configure.
- I chose server-side sessions over JWTs because a session can be revoked on logout, and the `httpOnly` cookie keeps the session ID out of reach of page scripts.
- Both layers have tests. The API is tested over HTTP with `node:test` and `supertest`, including validation and bad input (invalid page numbers, SQL-like strings, usernames that differ only in case). The UI is tested with Angular specs in headless Chrome.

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

Run `npm run build && npm start` in a second terminal for the API. Server-side rendering under `ng serve` can't reach the API, so test SSR with the built server.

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

Run a single container with a persistent volume mounted at `/data`, put it behind HTTPS with `COOKIE_SECURE=true`, and back up the database file. The health check is `GET /api/health`.

## Limitations and next steps

- There's no live demo yet. I plan to host it on a small VM or container service with a mounted volume.
- The Docker setup hasn't been tested. I wrote the Dockerfile and compose file without a Docker runtime available, and they haven't been run end to end.
- It runs as a single instance only. SQLite allows one writer, so scaling out would mean moving to Postgres.
- Login and signup have no rate limiting yet, and there's no CSRF token beyond the `SameSite=Lax` cookie.

## Project layout

- `api/`: Express routes (auth, posts, users), data access, and API tests
- `src/`: Angular app (pages, shared components, SSR entry points)
- `scripts/`: tooling such as the demo-data seed
- `server.ts`: SSR + API server entry point
- `docs/screenshots/`: images used in this README

npm 11 blocks dependency install scripts unless they're approved; the approvals for `better-sqlite3` and `esbuild` are committed in `package.json`. If `better-sqlite3` fails to load after you switch Node versions, run `npm rebuild better-sqlite3`.

## License

MIT
