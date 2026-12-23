# Project Notes

## Terminal / environment
- `sqlite3` CLI was installed with `apk add --no-cache sqlite` (may need reinstalling if the sandbox resets). Node 22 also has built-in `node:sqlite` as a no-install fallback.
- `app.db` is an empty SQLite database at the project root (no tables yet), created via `node:sqlite`.

## Stack
- Vite + React + Tailwind. Dev server: `npm run dev` (use start_dev_server, requires_localhost_flag).
