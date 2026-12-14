# CircuitTecture

A full-stack IoT and microcontroller circuit simulator. Design circuits on a canvas, wire components, write firmware, and simulate behavior in real time from the browser.

> **Note:** this repository is under active development. Expect rough edges and breaking changes.

## Features

- 🎨 Canvas-based visual circuit editor with drag-and-drop components
- ⚡ Real-time simulation engine
- 🧠 C++ / MicroPython transpilation for Arduino, ESP32, and Raspberry Pi style boards
- 💻 Integrated code editor
- 🔄 WebSocket-based live collaboration / multiplayer
- 🗄️ SQLite persistence
- 🛠️ Administrative tools and health checks

## Tech stack

| Layer | Technology |
| --- | --- |
| Runtime | Node.js (CommonJS) |
| Server | Express-style HTTP server with `ws` WebSockets |
| Database | SQLite via `better-sqlite3` |
| Frontend | Vanilla JS / CSS served by the Node server |
| Testing | Vitest + Playwright, ESLint + Prettier |

## Quick start

```bash
npm install
npm run dev          # starts the server (default: http://localhost:8080)
```

If you are upgrading from the old JSON datastore, migrate it first:

```bash
node scripts/migrate-json-to-sqlite.js
```

## Scripts

| Command | Purpose |
| --- | --- |
| `npm run dev` / `npm start` | Start the development server |
| `npm run lint` | Lint server and browser code |
| `npm run lint:fix` | Auto-fix lint issues |
| `npm run format` | Format source files with Prettier |
| `npm test` | Run Vitest unit tests |
| `npm run test:e2e` | Run Playwright end-to-end tests |

See `.env.example` for environment configuration.

## License

MIT © Tejas Garad
