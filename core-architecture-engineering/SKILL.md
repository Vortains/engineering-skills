---
name: core-architecture-engineering
description: Reference engineering skill for distributed system design, consensus (etcd), microservices architecture, OpenAPI contracts, API gateways (Kong), and PostgreSQL internals. Use when designing system architecture, writing OpenAPI specs, configuring Kong gateways, tuning Postgres schemas/queries, or modeling distributed state.
---

# Core Architecture & System Engineering

Reference guide synthesizing patterns from:
- `donnemartin/system-design-primer`
- `etcd-io/etcd`
- `GoogleCloudPlatform/microservices-demo`
- `OAI/OpenAPI-Specification`
- `Kong/kong`
- `postgres/postgres`

## 1. System Design & Scalability (`system-design-primer`)
- **Capacity & Bottlenecks**: Estimate QPS, read/write ratio, payload size, and storage growth before picking components.
- **Caching**: Cache-aside for read-heavy workloads; set TTLs and explicit invalidation keys; watch for cache stampedes (use singleflight/mutex or probabilistic early expiration).
- **Data Partitioning**: Prefer consistent hashing for horizontal sharding; avoid cross-shard joins and distributed 2PC where eventual consistency or outbox patterns suffice.
- **Load Balancing & Async**: Terminate TLS at L7, use health checks with jitter, and offload non-critical work to queues.

## 2. Distributed Coordination (`etcd-io/etcd`)
- **Use Cases**: Service discovery, leader election, distributed locks (with leases), and small cluster-wide configuration—never bulk application data.
- **Leases & Revisions**: Always attach TTL leases to ephemeral keys/locks; use `mod_revision` / compare-and-swap (`Txn`) for optimistic concurrency.
- **Quorum**: Run odd-numbered clusters (3 or 5 nodes); keep value sizes small (<1 MB) and monitor `wal_fsync_duration` and Raft leader changes.

## 3. Microservices Patterns (`microservices-demo`)
- **Service Boundaries**: Align services to business capabilities with private data stores (polyglot persistence).
- **Inter-Service Communication**: Use gRPC with strict protobuf contracts for internal sync calls; propagate trace context (`traceparent`) and deadlines/timeouts on every hop.
- **Resilience**: Enforce per-RPC timeouts, bounded retries with exponential backoff + jitter, and circuit breakers.

## 4. API Contracts (`OAI/OpenAPI-Specification`)
- **Contract-First**: Define `openapi: 3.1.0` specs with reusable `components.schemas`, `parameters`, and `responses` before implementing handlers.
- **Error Modeling**: Standardize error payloads (e.g., RFC 9457 `application/problem+json`) across `4xx`/`5xx` responses.
- **Versioning & Validation**: Version via URL path (`/v1/...`) or media types; validate requests/responses against the spec in CI.

## 5. API Gateway (`Kong/kong`)
- **Gateway Responsibilities**: Centralize TLS termination, rate limiting, auth verification (JWT/OIDC), request/response transformation, and access logging.
- **Declarative Config**: Manage routes, services, upstreams, and plugins declaratively (`kong.yml` / decK) in Git rather than ad-hoc Admin API mutations.

## 6. Relational Database (`postgres/postgres`)
- **Indexing**: Use B-Tree for equality/range, GIN for JSONB/arrays/full-text, and partial/covering (`INCLUDE`) indexes to reduce heap fetches.
- **Concurrency & Locking**: Understand MVCC—avoid long-running transactions that block `VACUUM` and cause table bloat; use `SELECT ... FOR UPDATE SKIP LOCKED` for job queues.
- **Query Analysis**: Always verify hot queries with `EXPLAIN (ANALYZE, BUFFERS)`; watch for sequential scans, bad row estimates, and sort/hash spills to disk.
