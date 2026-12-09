# query-analyser SDK

Source for [`@vivekumar08/query-analyser`](https://www.npmjs.com/package/@vivekumar08/query-analyser):
find your slow MongoDB and PostgreSQL queries with one line of setup.
Usage docs live in [`packages/sdk/README.md`](packages/sdk/README.md).

## Layout

| Path | What |
|---|---|
| `packages/sdk` | The published SDK (zero runtime dependencies). |
| `packages/contract` | Ingest wire protocol (schema, histogram bounds, sample encryption). Private; inlined into the SDK build. |
| `packages/sdk-compat` | Compatibility suites across Mongoose 5.13–9, mongodb 4–7, pg 8 and Prisma 5.22–7. |

## How it works

The SDK never opens a database connection and never reads a connection string.
The app connects as it always does; the SDK hooks into the driver the app
already uses and reads what the driver knows about each query after it runs.

| Driver | Hook | Database name from | Collection / table from |
|---|---|---|---|
| `mongodb`, Mongoose | the driver's command monitoring (`commandStarted` / `commandSucceeded` / `commandFailed`); `init()` wraps `MongoClient.prototype.connect` once so later clients get `monitorCommands: true` and listeners (`src/drivers.ts`, `src/monitor.ts`) | `event.databaseName` | the command body, e.g. `{ find: 'orders' }` |
| `pg`, Prisma via `@prisma/adapter-pg` | wraps `Client.prototype.query` once; pools use `Client` underneath (`src/integrations/pg.ts`, `src/integrations/prisma.ts`) | `client.database` on the client that ran the query | parsed from the SQL |

Each query is tagged with the database it actually ran on, so an app with
several databases or clients needs no extra setup. MongoDB's `admin`, `local`
and `config` databases are ignored (`src/command-map.ts`).

```mermaid
flowchart LR
  subgraph App["Customer's Node.js app"]
    ENV["MONGODB_URI / DATABASE_URL<br/>(app's env; SDK never reads it)"]
    CODE["App code<br/>Order.find(...) / prisma.user.findMany()"]
    DRV["Driver<br/>mongodb / pg"]
    SDK["SDK<br/>hooks + in-memory aggregator"]
    ENV -->|"app passes it"| DRV
    CODE --> DRV
    DRV -.->|"event / wrapped query():<br/>db name, collection, command, duration"| SDK
  end
  DRV ==>|"app's own connection"| DB[("MongoDB / PostgreSQL")]
  SDK ==>|"every 10 s, HTTPS, Bearer apiKey<br/>shapes + timings only"| API["Ingest API (query-analyser-cloud)"]
  API --> STORE[("Query Analyser Postgres")]
  STORE --> WEB["Dashboard"]
```

### MongoDB: one query

```mermaid
sequenceDiagram
  participant App as App
  participant SDK as SDK
  participant Drv as mongodb driver
  participant DB as MongoDB

  App->>SDK: init({ apiKey, app })
  SDK->>Drv: wrap MongoClient.prototype.connect
  App->>Drv: new MongoClient(MONGODB_URI).connect()
  Drv->>SDK: wrapped connect: set monitorCommands, attach listeners
  Drv->>DB: connect with the app's connection string
  App->>Drv: Order.find({ email, total })
  Drv-->>SDK: commandStarted { databaseName: "shop", command: { find: "orders", filter } }
  Drv->>DB: find
  DB-->>Drv: documents
  Drv-->>SDK: commandSucceeded { duration }
  Note over SDK: shape Order.find(email:eq,total:range)<br/>db shop, collection orders, values dropped
  Drv-->>App: documents (untouched)
```

### PostgreSQL: one query

```mermaid
sequenceDiagram
  participant App as App / Prisma
  participant SDK as SDK
  participant Pg as pg Client
  participant DB as Postgres

  App->>SDK: init({ apiKey, app })
  SDK->>Pg: wrap Client.prototype.query (once)
  App->>Pg: new Pool({ connectionString: DATABASE_URL })
  Pg->>DB: connect; pg sets client.database
  App->>Pg: query("SELECT … WHERE email = $1", [x])
  Pg->>SDK: wrapped query(): start timer, read client.database
  SDK->>Pg: call the original query()
  Pg->>DB: SQL + params
  DB-->>Pg: rows
  Pg-->>SDK: done (duration, SQLSTATE on error)
  Note over SDK: SQL normalized to "… WHERE email = ?"<br/>params, rows and connection string never read
  SDK-->>App: rows (untouched)
```

### Aggregation and transport

- **Aggregation:** per process, in memory (`src/aggregator.ts`). Statements are grouped by shape (signature hash), up to `maxSignatures` (5,000).
- **Flushing:** every `flushIntervalMs` (10 s) a batch is POSTed to `/v1/ingest` (`src/transport.ts`). It retries with backoff, then drops. Nothing runs on the query path.
- **Scaling out:** each replica or serverless instance flushes its own batches with the same `apiKey` and `app`. The API merges them into hourly and daily rollups per shape, so more instances mean more batches, not more database load.
- **Shutdown:** `shutdown()` drains the buffer before exit.

## Develop

Requires Node 20+ and pnpm 9.

```bash
pnpm install
docker compose up -d                 # Postgres for the pg/Prisma tests
cp .env.example .env                 # QA_PG_URL
pnpm --filter @query-analyser/sdk-compat prisma:setup   # once per clone
pnpm build && pnpm typecheck && pnpm test
```

Benchmarks: `pnpm --filter @query-analyser/sdk-compat bench`.

## Release

`cd packages/sdk && pnpm publish` (`prepublishOnly` builds, typechecks and tests).
Deploy the matching API before publishing a version that sends new wire fields.

## License

MIT
