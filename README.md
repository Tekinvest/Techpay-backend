# Techpay Backend API

Core backend system for the Techpay Stellar payments platform. Handles payment routing, subscription management, transaction execution, and exposes REST/WebSocket APIs.

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                        API Layer                            │
│         REST Endpoints + WebSocket (Express/Fastify)        │
└────────────┬────────────┬────────────┬──────────────────────┘
             │            │            │
     ┌───────▼──┐  ┌──────▼───┐  ┌────▼──────────┐
     │  Routing │  │Transaction│  │  Subscription │
     │  Engine  │  │  Service  │  │    Engine     │
     └───────┬──┘  └──────┬───┘  └────┬──────────┘
             │            │            │
     ┌───────▼────────────▼────────────▼──────────┐
     │              Stellar Horizon SDK            │
     │           (Horizon Integration Layer)       │
     └─────────────────────────────────────────────┘
             │
     ┌───────▼──────────────────────────────────────┐
     │              Data Layer (PostgreSQL)          │
     │   Users | Transactions | Routes | Plans |     │
     │                Subscriptions                  │
     └──────────────────────────────────────────────┘
```

## Modules

| Module | Responsibility |
|---|---|
| Routing Engine | Fetch & rank payment paths from Stellar |
| Transaction Service | Build, sign, submit & track transactions |
| Subscription Engine | Plans, billing cycles, scheduled payments |
| API Layer | REST endpoints + WebSocket updates |

## Tech Stack

- **Runtime**: Node.js (TypeScript)
- **Framework**: Express
- **Database**: PostgreSQL
- **Blockchain**: Stellar Horizon SDK
- **Queue**: Bull (Redis-backed) for billing scheduler
- **WebSocket**: ws / socket.io

## Project Structure

```
techpay-backend/
├── src/
│   ├── api/            # Route handlers & controllers
│   ├── services/       # Business logic (routing, transactions, subscriptions)
│   ├── models/         # Data models
│   ├── middleware/      # Auth, logging, validation
│   ├── config/         # Environment & app config
│   ├── jobs/           # Scheduled billing jobs
│   └── utils/          # Helpers
├── tests/
├── docs/
│   └── ARCHITECTURE.md
├── .env.example
├── .gitignore
└── package.json
```

## API Endpoints

| Method | Path | Description |
|---|---|---|
| POST | /routes | Find best payment route |
| POST | /transactions | Build & submit transaction |
| POST | /subscriptions | Create subscription |
| GET | /subscriptions | List subscriptions |
| GET | /users | List users |
| GET | /health | Health check |

## Non-Functional Requirements

- Response time < 2s
- High availability
- Horizontally scalable

## Getting Started

```bash
cp .env.example .env
npm install
npm run dev
```

## Issues

See [GitHub Issues](https://github.com/Tekinvest/Techpay-backend/issues) for the full breakdown across Easy (100pts), Medium (150pts), and Hard (200pts) tiers.
