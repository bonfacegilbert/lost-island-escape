# Lost Island: Escape

A 2–4 player cooperative multiplayer escape-room web game.

## Run locally

1. Install Node.js 20+.
2. Open a terminal in this folder.
3. Run:

```bash
npm install
npm start
```

4. Open `http://localhost:3000`.
5. For devices on the same Wi-Fi, open the host computer's local IP at port 3000.

## Deploy

Deploy this project to any Node.js or container host that supports WebSockets (static hosts like GitHub Pages cannot run `server.js` or WebSocket rooms). The app uses:
- Express for the web server (with a `/health` check endpoint)
- WebSocket (`ws`) for real-time synchronization
- In-memory rooms for the prototype

Ready-to-use configs included:
- **Render:** Connect this repository on Render as a Blueprint — [render.yaml](./render.yaml) configures the build, start command, and `/health` check automatically.
- **Docker (Railway, Fly.io, etc.):** Build and run using the included [Dockerfile](./Dockerfile) (`docker build -t lost-island-escape . && docker run -p 3000:3000 lost-island-escape`).

For production scale, replace the in-memory `rooms` map with Redis (or another shared state store) and add persistent room/session management.

## Game flow

Create room → share code/link → 2–4 players ready → start → solve four puzzles → reach an ending.

Hints are unlimited and each costs 30 seconds.
