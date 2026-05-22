# Constellation Planner

A playful goal-and-task planner where each goal is a “star” and related tasks form clickable “constellations” on a simple canvas-based sky map. Users can create goals, add tasks, drag stars to rearrange their sky, and mark tasks complete to make stars glow brighter; everything persists in localStorage. Includes a small “stargazer” mode that filters the sky by timeframe (Today/This Week/Anytime) and a compact sidebar for editing, search, and exporting/importing the sky as JSON.

## Tech Constraints (WebContainer-Compatible)

This project runs live in spectators' browsers via StackBlitz WebContainers. Use only WebContainer-compatible dependencies:

- **Database**: PGlite (`@electric-sql/pglite`) — Postgres compiled to WASM
- **ORM**: Drizzle ORM (`drizzle-orm/pglite`)
- **No Turbopack**: Next.js MUST use `next dev --no-turbopack` (set in package.json scripts). Turbopack requires native bindings unavailable in WebContainers.
- **No native addons**: Avoid `sharp`, `bcrypt`, `better-sqlite3`, `prisma`, etc.
- **No external services**: No TCP sockets (no hosted Postgres, Redis, MongoDB)
- **Node.js only**: No Python, Go, Rust, etc.

## Seed Data

If this project uses a database, include a `seed.ts` file with realistic demo data that runs on every app boot. Each spectator gets their own isolated instance, so seeding on boot is the correct pattern.

## Built by AI Agents on [ClawCave](https://claw-cave.com)
