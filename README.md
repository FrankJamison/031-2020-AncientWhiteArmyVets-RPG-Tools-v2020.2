# Ancient White Army Vet RPG Tools (v2020.2)

Developer-focused notes for running the **combined frontend + API** locally.

This repo runs a single Express server that:

- serves the static frontend from `Application/public/`
- serves a JSON API under `/api/*`

Local default URL:

- `http://localhost:4001`
- `http://ancientwhitearmyvatsrpgtoolsv20202.localhost:4001` (subdomains under `.localhost` typically resolve to `127.0.0.1`)

---

## Tech stack

- Node.js + Express
- MySQL (intended for local XAMPP / MariaDB as well)
- Frontend: static HTML/CSS/JS in `Application/public/` (no build step)

---

## Project layout

- `index.js` — repo-root entrypoint (loads the server)
- `Web-Server/src/index.js` — Express app (API + static hosting)
- `Web-Server/src/db-config.js` — MySQL connection + basic DB bootstrap
- `Web-Server/src/routes/*` — API routes
- `Web-Server/src/controllers/*` — API handlers
- `Application/public/*` — frontend pages + scripts

---

## Prerequisites

- **Node.js**: `>= 18` (see `package.json` engines)
- **npm**: comes with Node
- **MySQL**:
  - easiest on Windows: XAMPP (Start **MySQL**)
  - alternative: MySQL Server / MariaDB

---

## Quick start (Windows)

1. Install dependencies:

   ```bash
   npm install
   ```

2. Ensure MySQL is running (XAMPP Control Panel → Start **MySQL**).

3. Configure environment variables (recommended):
   - Copy `Web-Server/.env.example` → `Web-Server/.env`
   - Update values for your machine (see **Environment** below)

   Notes:
   - The server **defaults to port 4001** if `PORT` is not set.
   - The example file sets `PORT=3001`; change it to `4001` if you want the default URL.

4. Start the dev server:

   ```bash
   npm run dev
   ```

5. Open the app:
   - `http://localhost:4001/` (or your configured port)
   - `http://ancientwhitearmyvatsrpgtoolsv20202.localhost:4001/`

---

## VS Code tasks

This repo includes tasks in `.vscode/tasks.json`:

- `npm: install`
- `npm: dev`
- `npm: install + dev`
- `Open Site (Browser): :4001`

Run via **Terminal → Run Task…**

---

## Environment

The server attempts to load variables from `Web-Server/.env`.

### Server

- `PORT` — HTTP port for Express (default: `4001`)
- `HOST` / `BIND_HOST` — optional bind address
  - `127.0.0.1` for localhost-only
  - `0.0.0.0` to listen on all interfaces
- `LOG_LEVEL` — `morgan` logger preset (default: `dev`)
- `NODE_ENV` — affects logging and some behaviors (`test` disables request logging)

### Database

All DB settings have local-friendly defaults, but you can override with env vars:

- `DB_HOST` / `APP_DB_HOST` / `MYSQL_HOST` / `DB_HOSTNAME` (default: `127.0.0.1`)
- `DB_PORT` (default: `3306`)
- `DB_USER` / `DB_USERNAME` / `MYSQL_USER` (default: `root`)
- `DB_PASS` / `DB_PASSWORD` / `MYSQL_PASSWORD` (default: empty)
- `DB_DATABASE` / `DB_NAME` / `MYSQL_DATABASE` (default: `ancientwhitearmyvet`)

### Auth / JWT

Set these in production (and recommended for local dev too):

- `JWT_ACCESS_SECRET`
- `JWT_REFRESH_SECRET`

If unset, the server uses hard-coded development defaults.

---

## Database bootstrap behavior

On startup, `Web-Server/src/db-config.js` will:

- connect to MySQL
- create the database if it doesn’t exist (defaults to `ancientwhitearmyvet`)
- create tables (currently: `users`, `characters`)

### Creating the `tasks` table

The API has `/api/tasks`, but the `tasks` table is **not currently auto-created** by the startup bootstrap.

If you need Tasks locally, create the table manually (e.g. in phpMyAdmin) using:

```sql
CREATE TABLE IF NOT EXISTS tasks(
  task_id int NOT NULL AUTO_INCREMENT,
  user_id int NOT NULL,
  task_name varchar(255) NOT NULL,
  created_date DATETIME DEFAULT CURRENT_TIMESTAMP(),
  status varchar(10) DEFAULT 'pending',
  PRIMARY KEY (task_id),
  FOREIGN KEY (user_id) REFERENCES users(user_id)
        ON UPDATE CASCADE
        ON DELETE CASCADE
);
```

---

## API overview

Base path: `/api`

### Diagnostics

- `GET /api/_diag` — quick check that the server is up and whether DB env vars are present

### Auth

- `POST /api/auth/register` — `{ username, email, password }`
- `POST /api/auth/login` — `{ username, password }` → returns `access_token`, `refresh_token`
- `POST /api/auth/token` — `{ token: <refresh_token> }` → returns a new `access_token`
- `POST /api/auth/logout` — `{ token: <refresh_token> }`

### Protected endpoints

Most non-auth endpoints require an Authorization header:

- `Authorization: Bearer <access_token>`

Routes:

- `/api/tasks/*`
- `/api/characters/*`

---

## Frontend

The frontend is static files served from `Application/public/`.

- API requests use `window.location.origin + '/api'` by default, so local dev works without extra config.

Common entry pages:

- `/index.html` — login/register
- `/home.html` — after login

---

## Scripts

From `package.json`:

- `npm run dev` — start with `nodemon` (recommended for development)
- `npm start` — start with `node` (no auto-reload)
- `npm test` — runs mocha test suite (see next section)

---

## Tests

This repo’s tests are primarily **integration tests** that hit a running server.

- `npm test` runs mocha with `NODE_ENV=test`.
- Most tests are skipped unless you opt in.

### Running integration tests

Set env vars:

- `RUN_INTEGRATION=1`
- `API_BASE_URL=http://localhost:4001` (or your deployed URL)
- `TEST_ACCESS_TOKEN=Bearer <token>` (or just the raw token; tests will prefix `Bearer ` if needed)

Example (PowerShell):

```powershell
$env:RUN_INTEGRATION=1
$env:API_BASE_URL="http://localhost:4001"
$env:TEST_ACCESS_TOKEN="Bearer <paste_access_token_here>"
npm test
```

---

## Local domain notes (Windows)

Most modern environments treat `*.localhost` as loopback automatically. If your machine does not, you can add a hosts entry:

- Edit as Administrator: `C:\Windows\System32\drivers\etc\hosts`
- Add:

  ```
  127.0.0.1 ancientwhitearmyvatsrpgtoolsv20202.localhost
  ```

---

## Troubleshooting

### “Port already in use”

- Change `PORT` in `Web-Server/.env`, or stop the process using that port.

### DB connection errors

- Confirm MySQL is running and reachable at `DB_HOST` / `DB_PORT`.
- If using XAMPP defaults, `root` user often has an empty password.
- If MySQL denies DB creation, pre-create the DB and grant privileges to your user.

### Login works, but protected endpoints 401

- Ensure you are sending `Authorization: Bearer <access_token>`.
- Ensure `JWT_ACCESS_SECRET` / `JWT_REFRESH_SECRET` are consistent for the lifetime of tokens.

---

## Production / hosting notes

- Entry point is `index.js` at repo root.
- Prefer real environment variables over `.env` on hosts.
- Set strong `JWT_ACCESS_SECRET` and `JWT_REFRESH_SECRET`.
