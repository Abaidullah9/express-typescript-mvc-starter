# Express TypeScript MVC Starter

A minimal, production-oriented **Express 5 + TypeScript + Mongoose** backend starter structured around clean MVC separation for rapid API scaffolding.

---

## Engineering Highlights

- **Strict Layer Boundaries:** Separates application setup (`src/app.ts`), server bootstrap (`src/server.ts`), database connectivity (`src/config/db.ts`), and routing (`src/routes/index.ts`).
- **Modern Express 5 + TypeScript:** Configured with `tsconfig.json`, `nodemon.json`, and `ts-node` for fast local iteration.
- **Quick Scaffolding:** Includes `boilerplate.bat` for Windows directory bootstrapping.

---

## Tech Stack

| Category | Technologies |
|---|---|
| **Runtime & Language** | Node.js, TypeScript, CommonJS |
| **Framework** | Express 5 |
| **Database** | MongoDB, Mongoose 9 |
| **Dev Tooling** | `nodemon`, `ts-node`, `dotenv` |

---

## Project Structure

```
├── src/
│   ├── app.ts            # Express middleware and route mounting
│   ├── server.ts         # HTTP server startup and DB connection
│   ├── config/db.ts      # Mongoose connection configuration
│   └── routes/index.ts   # Root API router
├── boilerplate.bat       # Project structure scaffolding script
├── nodemon.json          # Watch configuration
└── tsconfig.json         # TypeScript compiler options
```

---

## Quick Start

```bash
npm install
```

Add your database URI and port in `.env` (gitignored), then run with `nodemon` / `ts-node`.
