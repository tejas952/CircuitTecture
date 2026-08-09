# CircuitTecture IoT Simulator

A full-stack IoT and microcontroller circuit simulator with an interactive, canvas-based visual editor, real-time simulation engine, C++/MicroPython transpilation, code editor, WebSocket multiplayer, and administrative tools.


first method (if doesnt work npm dev )
1.go to terminala and in terminal ,command promth
2. then in command promth run "cd workspace"
3.then run "npm rebuild" and then "npm start"
4. then you can run this 

## Quick Start / Local Dev Setup

```bash
# Install dependencies
npm install

# Run database migration (converts legacy db.json to SQLite database at data/circuittecture.db)
node scripts/migrate-json-to-sqlite.js

# Start the local development server (defaults to http://localhost:8080)
npm run dev

# Run code linter
npm run lint

# Check HTML syntax
node check_syntax.js

# Run unit test suite (Vitest)
npm test

# Run end-to-end tests (Playwright)
npm run test:e2e
```

## Architecture & Data Layer

- **Database**: SQLite backed by `better-sqlite3` (`data/circuittecture.db`). Replaces legacy flat JSON storage with ACID-compliant transactions, foreign key constraints, index optimization, and native automated backup rotation (`.backup()`).
- **Server**: `server.js` — Node HTTP server + WebSocket (`ws`) server for real-time multiplayer collaboration.
- **Frontend**: Vanilla JS modules attached to `window.CS`. Includes A* auto-routing, Tidy Layout, Pinout side panel, persistent DRC/Problems scanner, logic analyzer, schematic view, BOM exporter, custom component SDK with Web Worker sandbox, and canvas minimap.

## Environment Variables

| Variable | Default | Description |
| --- | --- | --- |
| `PORT` | `8080` | HTTP & WebSocket server port |
| `NODE_ENV` | `development` | Set to `production` for production security checks |
| `DB_PATH` | `data/circuittecture.db` | Absolute or relative path to SQLite database |
| `SESSION_SECRET` | `dev-secret-...` | Session cookie signing secret (required in production) |
| `ADMIN_SEED_EMAIL` | `admin@circuittecture.local` | Default administrator seed account email |
| `ADMIN_SEED_PASSWORD` | `admin1234` | Default administrator seed password (required to change in production) |
| `BACKUP_INTERVAL_MS` | `3600000` | Automated SQLite backup interval in ms (default 1 hr) |
| `BACKUP_RETENTION_COUNT` | `10` | Number of automated backup files to retain |

## Deploying

1. **Process Manager**: Use PM2 or systemd to run `node server.js`.
   ```bash
   NODE_ENV=production SESSION_SECRET="your-secure-secret" ADMIN_SEED_PASSWORD="strong-password" pm2 start server.js --name "circuittecture"
   ```
2. **Reverse Proxy & WebSockets**: Nginx/Caddy with WebSocket proxy headers (`Upgrade $http_upgrade`, `Connection "Upgrade"`).
3. **Storage**: Mount `data/` on persistent storage for `circuittecture.db` and database backups.
