# Architecture

## System Design

### Layers

```
Client (Frontend / Analytics)
        │
        ▼
┌──────────────────────────────────────────────────────┐
│                    API Gateway                       │
│   Auth Middleware | Rate Limiting | Input Validation │
└──────────┬──────────────┬──────────────┬─────────────┘
           │              │              │
    ┌──────▼───┐   ┌──────▼───┐   ┌─────▼──────────┐
    │ Routing  │   │Transaction│   │  Subscription  │
    │ Engine   │   │ Service   │   │    Engine      │
    └──────┬───┘   └──────┬───┘   └─────┬──────────┘
           │              │              │
    ┌──────▼──────────────▼──────────────▼──────────┐
    │           Stellar Horizon Integration          │
    └──────────────────────┬─────────────────────────┘
                           │
    ┌──────────────────────▼─────────────────────────┐
    │                  PostgreSQL                    │
    │  users | transactions | routes | plans |       │
    │                subscriptions                   │
    └────────────────────────────────────────────────┘
           │
    ┌──────▼──────────┐
    │  Redis + Bull   │  ← Billing scheduler / job queue
    └─────────────────┘
```

### Data Flow: Payment

1. Client calls `POST /routes` with source/destination assets
2. Routing Engine queries Stellar Horizon for paths
3. Routes ranked by cost, best returned
4. Client calls `POST /transactions` with chosen route
5. Transaction Service builds, signs, submits to Stellar
6. Status tracked and returned via WebSocket

### Data Flow: Subscription Billing

1. Plan created via `POST /subscriptions`
2. Billing scheduler (Bull job) triggers on cycle date
3. Transaction Service executes payment
4. Status updated in DB, WebSocket notifies client

## Data Models

### Users
```
id, stellar_public_key, email, created_at
```

### Plans
```
id, name, amount, asset_code, interval, created_at
```

### Subscriptions
```
id, user_id, plan_id, status, next_billing_at, created_at
```

### Transactions
```
id, user_id, stellar_tx_hash, status, amount, asset_code, created_at
```

### Routes
```
id, source_asset, dest_asset, path, cost, fetched_at
```
