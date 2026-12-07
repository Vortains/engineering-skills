---
name: backend-engineering-integration
description: Reference skill for Node.js, NestJS, Fastify, BullMQ, Temporal workflows, Apache Kafka, Prisma ORM, and Redis. Use when building backend APIs, event-driven pipelines, durable workflows, job queues, database schemas, or caching layers.
---

# Backend Engineering & Integration

Reference guide synthesizing patterns from:
- `nodejs/node`
- `nestjs/nest`
- `fastify/fastify`
- `taskforcesh/bullmq`
- `temporalio/temporal`
- `apache/kafka`
- `prisma/prisma`
- `redis/redis`

## 1. Node.js Runtime (`nodejs/node`)
- **Event Loop Hygiene**: Never block the event loop with sync I/O (`fs.*Sync`, heavy JSON/crypto loops); offload CPU-bound work to `worker_threads`.
- **Graceful Shutdown**: Handle `SIGTERM`/`SIGINT`—stop accepting new requests, drain in-flight HTTP/DB/queue connections, then exit.
- **Streams & Backpressure**: Use `stream.pipeline()` instead of `.pipe()` to properly propagate errors and respect backpressure.

## 2. Web Frameworks (`nestjs/nest`, `fastify/fastify`)
- **Fastify**: Leverage JSON Schema (`schema: { body, querystring, response }`) for both Ajv validation and 2x+ faster serialization; encapsulate plugins with `fastify-plugin`.
- **NestJS**: Keep modules cohesive; use DTOs + `ValidationPipe({ whitelist: true, forbidNonWhitelisted: true })`, global exception filters, and Fastify adapter for high throughput.

## 3. Job Queues & Durable Workflows (`taskforcesh/bullmq`, `temporalio/temporal`)
- **BullMQ**: Make every job processor **idempotent**; set `attempts`, exponential `backoff`, `removeOnComplete`/`removeOnFail` bounds, and dead-letter handling.
- **Temporal**: Keep Workflow code **deterministic** (no `Date.now()`, `Math.random()`, or network I/O inside workflows—put side effects in Activities); configure activity timeouts and retry policies explicitly.

## 4. Event Streaming (`apache/kafka`)
- **Partitioning & Ordering**: Choose partition keys that guarantee per-entity ordering (e.g., `orderId` or `tenantId`) without hot-partition skew.
- **Delivery Semantics**: Use `acks=all` + `enable.idempotence=true` on producers; design idempotent consumers and commit offsets only after durable processing (or use the Transactional Outbox pattern).

## 5. ORM & Caching (`prisma/prisma`, `redis/redis`)
- **Prisma**: Avoid N+1 queries; use `select`/`include` deliberately; run `prisma migrate deploy` in CI/CD (never `migrate dev` in prod); use connection pooling (PgBouncer/Accelerate) in serverless.
- **Redis**: Always set `EX`/`PX` TTLs on cache keys; use `SCAN` instead of `KEYS *`; use Lua scripts or `MULTI/EXEC` for atomic read-modify-write; separate cache vs. queue/session Redis instances if eviction policies differ (`allkeys-lru` vs. `noeviction`).
