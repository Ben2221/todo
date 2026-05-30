# Todo App

A simple task manager with a shared backend, web app, and mobile app. Add, complete, and delete tasks — synced across all devices.

## Project structure

```
todo/
├── package.json                  ← monorepo root (npm workspaces)
└── packages/
    ├── shared/                   ← shared TypeScript types
    │   └── src/index.ts          ← Task type definition
    ├── api/                      ← Express + SQLite backend (port 3001)
    │   └── src/index.ts
    ├── web/                      ← React web app (Vite, port 5173)
    │   └── src/
    │       ├── App.tsx
    │       ├── api.ts            ← HTTP client for the web app
    │       └── main.tsx
    └── mobile/                   ← React Native app (Expo)
        ├── App.tsx
        └── api.ts                ← HTTP client for the mobile app
```

## Prerequisites

Make sure these are installed before you begin:

- [Node.js](https://nodejs.org/) v18 or later (`node -v` to check)
- [npm](https://npmjs.com/) v9 or later (`npm -v` to check)
- [Expo Go](https://expo.dev/go) app on your phone (for mobile, free on iOS and Android)

---

## Initial setup

Run this once from the project root to install all dependencies across all packages:

```bash
npm install
```

This uses npm workspaces so a single install covers the API, web, and mobile packages.

---

## Running the project

You need **two terminals** to run the web app (backend + frontend). The mobile app needs a third.

### Terminal 1 — Start the backend API

```bash
npm run dev:api
```

You should see:

```
API running on http://localhost:3001
```

The SQLite database file (`tasks.db`) is automatically created inside `packages/api/` the first time the server starts. You do not need to set up a database manually.

Leave this terminal running. The server uses `tsx watch` so it automatically restarts when you edit API files.

---

### Terminal 2 — Start the web app

```bash
npm run dev:web
```

Vite will print something like:

```
  VITE v5.x.x  ready in 300ms

  ➜  Local:   http://localhost:5173/
  ➜  Network: use --host to expose
```

Open [http://localhost:5173](http://localhost:5173) in your browser. The web app talks to the backend at `localhost:3001`.

---

### Terminal 3 (optional) — Start the mobile app

```bash
npm run dev:mobile
```

Expo will print a QR code in the terminal. Scan it with:
- **iOS** — the default Camera app
- **Android** — the Expo Go app

> **Important:** By default `packages/mobile/api.ts` points to `http://localhost:3001`. This works in the iOS Simulator but **not** on a physical device, because your phone can't reach your computer's localhost.
>
> For a **physical device**, open `packages/mobile/api.ts` and change the `BASE` constant to your machine's local IP address:
>
> ```ts
> // Find your IP with: ip addr (Linux) or ipconfig (Windows) or ifconfig (Mac)
> const BASE = "http://192.168.1.x:3001";
> ```
>
> For an **Android emulator**, use:
>
> ```ts
> const BASE = "http://10.0.2.2:3001";
> ```

---

## API reference

The backend exposes four endpoints on `http://localhost:3001`:

| Method   | Path           | Body              | Description          |
|----------|----------------|-------------------|----------------------|
| `GET`    | `/tasks`       | —                 | List all tasks       |
| `POST`   | `/tasks`       | `{ "title": "" }` | Create a task        |
| `PATCH`  | `/tasks/:id`   | `{ "completed": true }` | Toggle complete |
| `DELETE` | `/tasks/:id`   | —                 | Delete a task        |

### Quick test with curl

```bash
# Add a task
curl -X POST http://localhost:3001/tasks \
  -H "Content-Type: application/json" \
  -d '{"title": "Buy groceries"}'

# List all tasks
curl http://localhost:3001/tasks

# Toggle a task complete (replace ID with one from the list above)
curl -X PATCH http://localhost:3001/tasks/<id> \
  -H "Content-Type: application/json" \
  -d '{"completed": true}'

# Delete a task
curl -X DELETE http://localhost:3001/tasks/<id>
```

---

## How the data is stored

Tasks are stored in a SQLite file at `packages/api/tasks.db`. It is created automatically and requires no configuration. The schema is:

```sql
CREATE TABLE tasks (
  id        TEXT PRIMARY KEY,  -- UUID
  title     TEXT NOT NULL,
  completed INTEGER NOT NULL DEFAULT 0,  -- 0 = false, 1 = true
  createdAt TEXT NOT NULL                -- ISO 8601 timestamp
);
```

To **reset all tasks**, delete the file:

```bash
rm packages/api/tasks.db
```

The file will be recreated empty the next time the API starts.

---

## Environment and ports

| Package | Default port | Change it by…                                   |
|---------|--------------|-------------------------------------------------|
| API     | 3001         | Edit the `app.listen(3001, …)` call in `packages/api/src/index.ts` |
| Web     | 5173         | Pass `--port XXXX` to vite, or add `server: { port: XXXX }` in `packages/web/vite.config.ts` |
| Mobile  | n/a (Expo)   | Expo picks a free port automatically            |

If you change the API port, also update `BASE` in both `packages/web/src/api.ts` and `packages/mobile/api.ts`.

---

## Common issues

**`EADDRINUSE` on port 3001**
Another process is using the port. Find and kill it:
```bash
lsof -i :3001       # Linux / Mac
netstat -ano | findstr :3001  # Windows
```

**Web app shows "No tasks" but API is running**
Open the browser DevTools (F12) → Network tab and look for a failed request to `localhost:3001`. Most likely the API isn't running — check Terminal 1.

**Mobile app can't connect**
Your phone can't reach `localhost`. See the IP address instructions in the mobile section above.

**`better-sqlite3` fails to install**
It requires native compilation. Make sure you have build tools installed:
```bash
# Linux
sudo apt install build-essential python3

# Mac
xcode-select --install
```
Then re-run `npm install`.

**Expo QR code doesn't work**
Make sure your phone and computer are on the same Wi-Fi network. If they are but it still fails, try running `npm run dev:mobile -- --tunnel` (requires `@expo/ngrok` installed globally).

---

## Adding features later

Some natural next steps when you're ready to extend the app:

- **User accounts** — add a `userId` column to tasks, use a session cookie or JWT, and filter all queries by user. Libraries: `express-session` + `passport`, or a hosted solution like Clerk.
- **Deploy the API** — the Express + SQLite setup works well on [Render](https://render.com), [Railway](https://railway.app), or [Fly.io]. For persistent storage, mount a volume so the `.db` file survives restarts.
- **Deploy the web app** — run `npm run build --workspace=packages/web` and serve the `dist/` folder from any static host (Vercel, Netlify, Cloudflare Pages).
- **Publish the mobile app** — run `npx expo build` (or use EAS Build) to generate an APK/IPA for the app stores.
# todo
