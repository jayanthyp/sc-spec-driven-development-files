# Tech Stack

| Area | Choice | Notes |
|---|---|---|
| Language | TypeScript, strict mode | |
| Runtime | Node.js, current LTS | |
| Framework | Hono, on its Node.js server | Server-rendered JSX, no client-side framework |
| Database | SQLite | A local file, accessed only from server code |
| SQLite driver | better-sqlite3 | Plain SQL, no ORM |
| Styling | One plain stylesheet | No UI library |
| Package manager | npm | |

## Conventions

- Render pages on the server. Submit forms with ordinary POST requests.
- Add client-side JavaScript only where a page needs it.
- Keep database code in `src/db/`, routes in `src/routes/`, pages in `src/pages/` and shared components in `src/components/`.
- Serve static files from `static/`.
- Validate form input on the server.
- Keep schema and seed data in the repo. Do not commit the database file.

## Browser support

Current versions of Chrome, Edge, Firefox and Safari.

## Quality checks

A phase is done when the type check and build pass and its pages have been checked in a browser.

## Starting point

The scaffold is plain TypeScript. Phase 1 adds Hono, a dev script and JSX support in `tsconfig.json`, and turns `src/index.ts` into the server entry point.
