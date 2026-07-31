# Habit Tracker

Local web app for tracking daily habits, mood, and sleep. Runs on your laptop with Node.js + SQLite.

## Setup

```bash
cd backend
npm install
npm start
```

Open [http://localhost:3000](http://localhost:3000).

## Project structure

- `frontend/` — HTML, CSS, and JavaScript UI
- `backend/` — Express server, SQLite access, API routes
- `data/` — Local SQLite database file (created at runtime, not committed)

## Scripts

| Command | Description |
|---------|-------------|
| `npm start` | Start the server |
| `npm run seed` | Load starter habits (optional) |
