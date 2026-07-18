# PulseLink — Intelligent Blood Redistribution Platform

PulseLink helps blood banks move units before they expire and prevents shortages
at other banks in the network, using a two-sided AI-style recommendation engine
that matches surplus (expiring) inventory at one bank to deficit (shortage-risk)
inventory at another.

This repo has two parts:

- **Frontend** — TanStack Start / React (this root folder)
- **Backend** — Express + MongoDB (in `backend/`)

## Quickstart (one-time setup, then one command)

```bash
# 1. Install dependencies for both frontend and backend
npm run setup

# 2. Run everything (frontend + backend, one terminal)
npm run dev
```

That's it. Open **http://localhost:3000** (frontend) — the backend runs on
**http://localhost:5000**.

### What happens automatically

- The backend uses a **zero-setup, in-memory MongoDB** by default — no Docker,
  no local `mongod`, no Atlas account needed. It downloads a small MongoDB
  binary the first time you run it and caches it, so subsequent runs (even
  offline) are instant.
  > 💡 **Before your hackathon demo**, run `npm run dev` once while you have
  > internet access so the binary is cached locally — then it'll work even on
  > flaky venue wifi.
- On first boot, if the database is empty, it's **automatically seeded** with
  realistic demo data: 5 blood banks, ~90 inventory records with a
  healthy mix of expiring/long-dated stock, AI-generated redistribution
  recommendations, and a few pre-approved transfers — so the dashboard looks
  "alive" the moment you open it. No manual seed step required.
- Approving/rejecting a recommendation anywhere in the app (Dashboard or
  Operations Center) updates inventory, transfers, analytics, and the
  recommendation list everywhere at once — like a real production app.

### Using a real database instead (optional)

If you'd rather point at a persistent database (e.g. MongoDB Atlas), set
`MONGODB_URI` in `backend/.env` to your connection string — the app detects
it automatically and skips the in-memory database.

## Manual / advanced commands

```bash
npm run dev:client        # frontend only (vite dev)
npm run dev:server        # backend only
npm --prefix backend run seed   # force re-seed demo data (only needed for a real/persistent DB)
npm run build              # production frontend build
```

## Demo login (only relevant if you build a login screen later)

The backend has a working `/api/auth/login` endpoint and a seeded admin user:

- Email: `admin@pulselink.com`
- Password: `admin123`

The current UI doesn't gate any pages behind login — all core screens
(Dashboard, Operations Center, Inventory, Blood Banks, Transfers, Analytics)
work without signing in, which keeps the demo frictionless.
