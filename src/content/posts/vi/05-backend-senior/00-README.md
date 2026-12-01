---
title: "Backend cấp senior – mục lục"
description: "kiến thức backend chuyên sâu để tự thiết kế, giao việc cho agent và review code backend do agent viết."
pubDatetime: 2026-11-19T09:00:00Z
featured: true
tags:
  - backend
  - system-design
---
# Backend cấp senior – mục lục

**Mục đích:** kiến thức backend chuyên sâu để tự thiết kế, giao việc cho agent và review code backend do agent viết.
**Ví dụ xuyên suốt:**
- **LearnHub (lý thuyết & scale mục tiêu):** nền tảng cộng đồng học tập 5 triệu user, 200k người dùng đồng thời giờ cao điểm.
- **Trip-Tracker (`v0.3`, thực chiến codebase):** monorepo Next.js 15 App Router (`apps/web`, `apps/admin`, `apps/worker`, `packages/shared`, `packages/server-core`), Drizzle ORM + PGlite/PostgreSQL 16, Dual-Driver `AdminDataGateway`, SSE `RealtimeHub`, `pg-boss` worker và cổng bảo vệ Edge → Caddy → Node.
**Ngôn ngữ ví dụ:** TypeScript (Node) + PostgreSQL + Redis/Valkey. Khái niệm áp dụng cho mọi stack (Java/Spring, Go, Python, .NET…).
**Liên hệ series anh em:** [06-database-chuyen-sau](../06-database-chuyen-sau/00-README.md) · [07-he-thong-server](../07-he-thong-server/00-README.md)

## Mục lục

| # | File | Nội dung chính |
|---|---|---|
| 00 | [00-request-lifecycle-tu-trinh-duyet-den-db.md](00-request-lifecycle-tu-trinh-duyet-den-db.md) | Vòng đời đầy đủ một Request (DNS → TLS → LB → Middleware/Controller/Service → Cache/Pool → PostgreSQL) kèm ngân sách độ trễ |
| 01 | [01-authentication.md](01-authentication.md) | Lưu mật khẩu, đăng nhập, chống brute-force, MFA/passkey, OAuth2/OIDC, SSO, xác thực giữa service |
| 02 | [02-session-token.md](02-session-token.md) | Session vs JWT, cookie, CSRF, access/refresh token, xoay vòng, thu hồi, logout mọi thiết bị |
| 03 | [03-phan-quyen.md](03-phan-quyen.md) | RBAC/ABAC/ReBAC, IDOR, multi-tenant, row-level security, ma trận quyền LearnHub |
| 04 | [04-module-tai-khoan.md](04-module-tai-khoan.md) | Đăng ký, đăng nhập, đăng xuất, quên/đổi mật khẩu, đổi email, sửa hồ sơ, xóa tài khoản |
| 05 | [05-module-bai-viet-kiem-duyet.md](05-module-bai-viet-kiem-duyet.md) | Viết/đăng bài, vòng đời trạng thái, kiểm duyệt tự động + thủ công, feed, bình luận, tìm kiếm |
| 06 | [06-module-bai-kiem-tra-cham-bai.md](06-module-bai-kiem-tra-cham-bai.md) | Đề thi, làm bài, hẹn giờ phía server, nộp bài đúng một lần, chấm tự động/thủ công, tải đỉnh |
| 07 | [07-thiet-ke-database.md](07-thiet-ke-database.md) | Mô hình dữ liệu, index, transaction, isolation, khóa, migration không downtime, SQL vs NoSQL |
| 08 | [08-thiet-ke-api.md](08-thiet-ke-api.md) | REST, mã lỗi, phân trang, idempotency key, versioning, webhook, REST vs GraphQL vs gRPC |
| 09 | [09-scale-trieu-user.md](09-scale-trieu-user.md) | Ước lượng tải, lộ trình mở rộng, cache, rate limit, monolith vs microservices |
| 10 | [10-messaging-kafka.md](10-messaging-kafka.md) | Khi nào Kafka / RabbitMQ / SQS / Redis / Postgres queue, outbox, saga, idempotent consumer |
| 11 | [11-bao-mat.md](11-bao-mat.md) | OWASP Top 10, API Security, bí mật, mã hóa, PII và Nghị định 13/2023 |
| 12 | [12-observability-reliability.md](12-observability-reliability.md) | Log, metric, trace, SLO, timeout/retry/circuit breaker, sự cố, DR |
| 13 | [13-checklist-review-backend.md](13-checklist-review-backend.md) | ★ Checklist tổng hợp để review code backend do agent viết |
| 14 | [14-realtime-testing-va-kien-truc-thuc-chien.md](14-realtime-testing-va-kien-truc-thuc-chien.md) | Real-Time (Polling/SSE/WS), Testing Pyramid + Contract & Static Invariants, CI/CD, Modular Monorepo & Streaming I/O |

## Lộ trình đọc gợi ý

0. **Bức tranh tổng thể đường đi request:** 00
1. **Nền tảng bảo mật người dùng:** 01 → 02 → 03 → 04
2. **Nghiệp vụ nội dung:** 05 → 06
3. **Dữ liệu và giao tiếp:** 07 → 08 (đọc thêm [06-database-chuyen-sau](../06-database-chuyen-sau/00-README.md))
4. **Quy mô, bất đồng bộ, real-time & kiểm chứng:** 09 → 10 → 12 → 14 (đọc thêm [07-he-thong-server](../07-he-thong-server/00-README.md))
5. **Bảo mật toàn diện:** 11
6. **Khi duyệt code:** 13 (và mục "Checklist review" cuối mỗi file)

## Cây tri thức Backend Senior (Knowledge Tree)

```text
Backend Senior Knowledge Tree (roadmap.sh aligned)
├── 01. Foundations & Request Lifecycle (00)
│   ├── DNS, TCP/TLS 1.3, HTTP/1.1-2-3, Edge WAF/CDN
│   ├── Edge Runtime vs Node.js Event Loop & V8/Native RAM
│   └── Reverse Proxy & Origin Lockdown (Caddyfile, cloudflared, docker-compose.prod.yml)
├── 02. API Design, Contracts & Real-Time (08, 14)
│   ├── REST Semantics, Zod, 256KiB 413 Cap, Error Envelope vs RFC 9457
│   ├── HMAC Keyset Pagination, Optimistic Locking (stops.version), Idempotency
│   ├── Dual-Driver AdminDataGateway (Postgres vs HMAC Internal RPC) & REST/GraphQL/gRPC
│   └── Real-Time Data: Short/Long Polling vs SSE (RealtimeHub) vs WebSockets
├── 03. Authentication, Authorization & Security (01, 02, 03, 04, 11)
│   ├── AuthN: Argon2id Dummy Hash, 2-Axis Lockout, TOTP, OAuth2/PKCE, Magic Link
│   ├── Sessions: SHA-256 __Host-* Cookie, Mobile Bearer, Admin 3-Mode Fail-Closed
│   └── AuthZ & Defense: guard.ts, policies.ts, ipHmac, Atomic Rate Limit, Nghị định 13/2023
├── 04. Database, SQL, PostgreSQL & Caching (05, 06, 07 + 06-database-chuyen-sau)
│   ├── Relational Modeling, Drizzle vs Raw SQL, PGlite WASM vs pg.Pool (getReadDb)
│   ├── 62 pgTables, 25 Migrations (0000-0025), GIN FTS/pg_trgm, Partial Indexes
│   └── MVCC, VACUUM, WAL, PgBouncer, Read Replicas, Valkey/Redis & CAP/PACELC
├── 05. Async Processing, Workers & Media Pipelines (10, 14)
│   ├── apps/worker (pg-boss: reminders.scan, analytics.rollup, cleanup.hourly)
│   ├── FOR UPDATE SKIP LOCKED (content_jobs), LISTEN/NOTIFY (7500B), Outbox/Saga/Kafka
│   └── Bounded Semaphores (sharp/OG 503) & Streaming PKZIP 0x0808 (O(1) RAM)
├── 06. Architecture & Modular Monorepo (09, 14)
│   ├── packages/shared (./seed boundary), packages/server-core, packages/ui
│   ├── SOLID, Twelve-Factor, Dual-Driver Adapter & RuleBased AI -> LLM
│   └── Monolith -> Modular Monolith -> Microservices theo tín hiệu đo được
├── 07. Testing, Static Invariants & CI/CD (13, 14 + 07-he-thong-server)
│   ├── Unit, PGlite Integration, Contract Tests (admin-gateway.contract.test.ts)
│   ├── Static Invariants (route-inventory, migrate, env, ESLint AST guards)
│   └── Multi-stage Docker, GitHub Actions ci.yml & flock cd-deploy.sh
└── 08. Observability, Resilience & Incident Ops (12 + 07-he-thong-server)
    ├── 3 Pillars: pino Redaction + X-Request-Id, RED/USE Metrics, OpenTelemetry
    ├── RouteService Singleflight + 3-State Circuit Breaker + Haversine Fallback
    └── /api/health (5s cache) vs /api/health/live, SLI/SLO, Runbooks & DR
```

```mermaid
flowchart TD
    Root["Backend Senior (00-README)"] --> P1["1. Lifecycle & Runtime (00)"]
    Root --> P2["2. AuthN, AuthZ & Security (01-04, 11)"]
    Root --> P3["3. Domain & DB Scale (05-07)"]
    Root --> P4["4. API & Real-Time (08, 14)"]
    Root --> P5["5. Scale & Monolith (09, 14)"]
    Root --> P6["6. Async & Workers (10, 14)"]
    Root --> P7["7. Observability & Resilience (12)"]
    Root --> P8["8. Review, Testing & CI/CD (13, 14)"]

    P1 --> Srv["07-he-thong-server (Linux, Proxy, Docker, K8s, CI/CD)"]
    P3 --> DB["06-database-chuyen-sau (PG Internals, Index, MVCC, Redis)"]
    P5 --> P6
    P4 --> P7
    P7 --> P8
```

## Đối chiếu `roadmap.sh/backend` & các roadmaps liên quan

| Track `roadmap.sh` | Trọng tâm chính | Bài tương ứng trong `05-backend-senior` | Series bổ trợ chuyên sâu |
|---|---|---|---|
| [`/backend`](https://roadmap.sh/backend) (Role chính) | Internet, OS, RDBMS/NoSQL, APIs + Real-Time, Caching, Security, Testing, CI/CD, Architecture, Brokers, Docker, Telemetry | Toàn bộ `00` → `14` | [06-database-chuyen-sau](../06-database-chuyen-sau/00-README.md) · [07-he-thong-server](../07-he-thong-server/00-README.md) |
| [`/api-design`](https://roadmap.sh/api-design) | HTTP/1.1–3, REST, RFC 9457, Pagination, Idempotency, Rate Limit, OpenAPI, SSE/WS, BFF | `08`, `14` (Real-Time SSE), `03`, `11` | — |
| [`/graphql`](https://roadmap.sh/graphql) | Schema, Resolvers, DataLoader N+1 (đối chiếu với REST & RPC) | `08` (REST vs GraphQL vs gRPC) | — |
| [`/system-design`](https://roadmap.sh/system-design) | QPS, CAP/PACELC, CDN/LB, Cache-Aside/Stampede, Sharding, Queue-Based Leveling, Circuit Breaker, SLO | `00`, `09`, `10`, `12`, `14` | [07-he-thong-server/07-cloud-kien-truc.md](../07-he-thong-server/07-cloud-kien-truc.md) |
| [`/software-architect`](https://roadmap.sh/software-architect) | App/Solution Architecture, Monorepo, DDD, CQRS, Eventual Consistency, Governance | `09`, `13`, `14` | — |
| [`/software-design-architecture`](https://roadmap.sh/software-design-architecture) | SOLID, Adapter/Dual-Driver, Coupling/Cohesion, Modular Monolith | `08`, `09`, `14` | — |
| [`/sql`](https://roadmap.sh/sql) | Joins, CTE, Window Functions, ACID, Isolation, Constraints, Indexes | `05`, `06`, `07` | [06-database-chuyen-sau/02-index-query-tuning.md](../06-database-chuyen-sau/02-index-query-tuning.md) |
| [`/postgresql-dba`](https://roadmap.sh/postgresql-dba) | MVCC, WAL, VACUUM, PgBouncer, Replication, PITR, `pg_stat_statements` | `07`, `09`, `10`, `12` | [06-database-chuyen-sau/01-postgres-internals.md](../06-database-chuyen-sau/01-postgres-internals.md) · [04-replication-ha.md](../06-database-chuyen-sau/04-replication-ha.md) |
| [`/redis`](https://roadmap.sh/redis) | In-memory Data Structures, Lua Rate Limit, Pub/Sub, RDB/AOF, Cluster/Valkey | `02`, `09`, `14` | [06-database-chuyen-sau/09-redis-chuyen-sau.md](../06-database-chuyen-sau/09-redis-chuyen-sau.md) |
| [`/docker`](https://roadmap.sh/docker) | Multi-stage Dockerfile, Non-root, Compose `internal: true` | `00`, `14` | [07-he-thong-server/04-container-docker.md](../07-he-thong-server/04-container-docker.md) |
| [`/linux`](https://roadmap.sh/linux) | Processes, File Descriptors (`ulimits`), `systemd`, `flock`, Network Sockets | `00`, `09`, `14` | [07-he-thong-server/01-linux-server.md](../07-he-thong-server/01-linux-server.md) |
| [`/devops`](https://roadmap.sh/devops) | Reverse Proxy (`Caddy`), CI/CD (`GitHub Actions`), Observability, Runbooks | `00`, `12`, `13`, `14` | [07-he-thong-server/03-load-balancer-reverse-proxy.md](../07-he-thong-server/03-load-balancer-reverse-proxy.md) · [06-ci-cd-iac.md](../07-he-thong-server/06-ci-cd-iac.md) |
| [`/kubernetes`](https://roadmap.sh/kubernetes) | Pods, HPA, Ingress, Probes, Graceful Shutdown (lộ trình scale sau Compose) | `09`, `12`, `14` | [07-he-thong-server/05-kubernetes.md](../07-he-thong-server/05-kubernetes.md) |

## Nhánh phát triển tiếp theo (3 lộ trình tiến hóa kiến trúc)

Mỗi bài trong series đều mở rộng theo 3 nhánh tiến hóa thực tế từ nền tảng `$0 Local-First` của Trip-Tracker (`PGlite` + `LocalDiskStorage` + `Memory` stores):

1. **Nhánh A — Single-Cluster HA (Near-Term Scale, ~10k–50k CCU):** Chuyển `PGlite` sang PostgreSQL 16 + `PgBouncer` + `getReadDb()` Read Replica, bật `RedisRateLimitStore`/Valkey (thay cho enum chờ triển khai hiện tại), gắn OpenTelemetry + Prometheus `/metrics` và `k6` CI gates.
2. **Nhánh B — Specialized & Decoupled Offloading:** Hoàn thiện `S3MediaStorage` (Cloudflare R2 `307` presigned CDN), tách Edge SSE/WebSocket Gateway ra khỏi Next.js app pods, chuyển `apps/worker` sang thực thi DB trực tiếp + Web Push VAPID thật (thay stub `createDefaultWebPushSender`), và nâng cấp `RuleBasedSuggestionProvider` sang LLM Gateway có circuit breaker.
3. **Nhánh C — Multi-Region & Event-Driven Scale (100k+ CCU):** Áp dụng Transactional Outbox + Debezium CDC + Kafka/Redis Streams, Time-Partitioning (`web_analytics_events`, `audit_log`), Dedicated Search Engine (OpenSearch), và điều phối đa vùng trên Kubernetes HPA với GitOps & Chaos Engineering liên tục.

## Tư duy senior – 10 nguyên tắc

1. **Bắt đầu từ yêu cầu và con số**, không phải công nghệ. "Bao nhiêu request/giây, chấp nhận trễ bao lâu, mất dữ liệu được không?"
2. **Đơn giản nhất mà đủ.** Monolith module hóa + PostgreSQL + Redis phục vụ được hàng triệu user. Thêm Kafka/microservices khi có tín hiệu cụ thể.
3. **Mọi thứ đều có thể lỗi:** mạng, DB, service bên ngoài, chính code của bạn. Thiết kế timeout, retry, idempotency từ đầu.
4. **Dữ liệu sống lâu hơn code.** Đầu tư vào schema, ràng buộc DB, migration an toàn.
5. **Kiểm tra quyền ở mọi điểm truy cập dữ liệu**, không chỉ ở giao diện.
6. **Không tin dữ liệu từ client**: validate, giới hạn kích thước, server là nguồn sự thật (giờ làm bài, giá, quyền).
7. **Đo trước khi tối ưu.** EXPLAIN ANALYZE, profile, metric.
8. **Quan sát được** (log có correlation id, metric, trace) — không quan sát được thì không vận hành được.
9. **Tương thích ngược** cho API và schema; thay đổi theo kiểu mở rộng → di chuyển → thu hẹp.
10. **Viết cho người bảo trì sau**: rõ ràng hơn khéo léo.
