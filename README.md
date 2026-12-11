# OUR LOVE MUSEUM

A full-stack starter for a private, browser-based 3D memory museum. The project contains a React + TypeScript + React Three Fiber client and an Express + Socket.IO server.

## What is implemented

- Museum creation dashboard with dedication fields, 6–45 image uploads, image previews, reordering and removal.
- First uploaded image is treated as the centerpiece; remaining images are mounted around the gallery.
- Optional video and music uploads, with in-museum audio controls.
- Configurable question panel with an optional celebratory heart animation and a respectful No response.
- A navigable 3D gallery with keyboard movement, desktop pointer-lock look, touch-drag camera look and mobile movement buttons.
- Frame selection opens an enlarged photograph view.
- Private room IDs, persistent JSON-backed museum records, uploaded media storage, up to four connected visitors, synchronized player positions and room chat through Socket.IO.
- Reconnection support through Socket.IO's default reconnection behavior.

## Run locally

Requirements: Node.js 20+ and npm.

```bash
npm install
npm run dev
```

Open `http://localhost:5173`. The API runs on `http://localhost:4000`.

To build the client:

```bash
npm run build
```

To run the server in production:

```bash
npm start
```

Set `VITE_SERVER_URL` at client build time to the public API origin. Set `PORT` and `CLIENT_ORIGIN` on the server. For example:

```env
PORT=4000
CLIENT_ORIGIN=https://your-frontend.example
```

## Deployment notes

Deploy the client as a static Vite site and the server as a persistent Node service. The server must support WebSockets and persistent disk storage. The current storage adapter is a small JSON-file database intended for a single-instance starter deployment. For a production multi-instance service, replace it with PostgreSQL and move uploads to object storage (S3-compatible) with signed access URLs. Add rate limits, moderation/reporting, upload scanning, authentication for editing, backup/retention policy, and HTTPS before sharing private user media publicly.

## Important scope notes

This is a working first implementation, not a production-verified release. The reference's full character animation suite, consent-request workflow, sitting interaction, QR-code generation, advanced collision physics, adaptive graphics-quality profiling, image transcoding pipeline, and synchronized shared question state still need implementation and device testing. Position/chat multiplayer is real when the client and server are both deployed; it is not simulated locally. The current gallery uses boundary-based movement constraints rather than a full physics collision engine.
