# MVC TypeScript Starter

A minimal Express 5 + TypeScript + Mongoose MVC boilerplate.

## Stack
- **Runtime:** Node.js + TypeScript (`ts-node`, `nodemon`)
- **Framework:** Express 5
- **Database:** MongoDB (Mongoose 9)

## Project Structure
- `src/app.ts` — Express application setup
- `src/server.ts` — Server entry point
- `src/config/db.ts` — MongoDB connection
- `src/routes/index.ts` — Root router
- `boilerplate.bat` — Windows helper script to scaffold the structure

## Setup
```bash
npm install
```

Configure environment variables in `.env` (not tracked in Git), then run with `nodemon` / `ts-node`.
