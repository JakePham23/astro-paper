---
title: "Real-Time, Testing, CI/CD và Kiến trúc Modular Monorepo thực chiến"
description: "Ba trụ cột thực chiến kết nối lộ trình Backend Senior: giao tiếp Real-Time (Polling, SSE, WebSockets), Testing Pyramid + Contract & Static Invariant Guards + Container/CI/CD, và kiến trúc Modular Monorepo với Dual-Driver & Streaming I/O."
pubDatetime: 2026-11-23T07:00:00Z
featured: false
tags:
  - backend
  - system-design
  - realtime
  - testing
  - architecture
---
# Real-Time, Testing, CI/CD và Kiến trúc Modular Monorepo thực chiến

**Mục đích:** lấp đầy ba trụ cột thực chiến kết nối toàn bộ lộ trình Backend Senior: (1) giao tiếp **Real-Time** (Polling vs SSE vs WebSockets), (2) **Testing Pyramid**, **Contract Testing**, **Static Architecture Invariants** và cầu nối **CI/CD**, và (3) kiến trúc **Modular Monorepo**, **Dual-Driver Adapter** và **Streaming Concurrency**. Minh họa qua **LearnHub** và đối chiếu trực tiếp với mã nguồn **Trip-Tracker (`v0.3`)**.

**Liên quan:** [00-README.md](00-README.md) · [08-thiet-ke-api.md](08-thiet-ke-api.md) · [09-scale-trieu-user.md](09-scale-trieu-user.md) · [10-messaging-kafka.md](10-messaging-kafka.md) · [12-observability-reliability.md](12-observability-reliability.md) · [13-checklist-review-backend.md](13-checklist-review-backend.md) · [../07-he-thong-server/04-container-docker.md](../07-he-thong-server/04-container-docker.md) · [../07-he-thong-server/06-ci-cd-iac.md](../07-he-thong-server/06-ci-cd-iac.md)

---

## 1. Cây tri thức & Đối chiếu roadmap.sh

```text
Real-Time, Testing, CI/CD & Modular Architecture
├── 1. Real-Time Communication (roadmap.sh/backend & /api-design)
│   ├── Short Polling vs Long Polling vs SSE vs WebSockets
│   ├── Backpressure, Last-Event-ID Replay & Connection Caps (RealtimeHub)
│   ├── Reverse Proxy SSE Bypass (Caddy flush_interval -1, no gzip buffering)
│   └── Cross-Node Fanout (PgListenNotifyAdapter 7500B cap vs Valkey Pub/Sub)
├── 2. Testing Pyramid, Contract & Static Invariants (roadmap.sh/backend)
│   ├── Unit & Integration (Vitest + PGlite WASM parity)
│   ├── Dual-Driver Contract Tests (admin-gateway.contract.test.ts)
│   ├── Static Invariants (route-inventory, migrate, env, ESLint AST guards)
│   └── Load & Chaos (k6 — kế hoạch/template) + Multi-stage Docker & CI/CD
└── 3. Modular Monorepo & Streaming I/O (roadmap.sh/software-architect)
    ├── Workspace Boundaries (packages/shared ./seed isolation, server-core, ui)
    ├── Dual-Driver Adapter & AI Provider Abstraction (RuleBased -> LLM)
    └── Bounded Semaphores (sharp/OG 503) & Streaming PKZIP 0x0808 (O(1) RAM)
```

| Chủ đề trong bài | Track `roadmap.sh` | Đối chiếu Trip-Tracker (`v0.3`) |
|---|---|---|
| Real-Time Data (Polling, SSE, WS) | `/backend` (APIs & Real-Time), `/api-design` | `RealtimeHub` (`hub.ts`), `TripRealtimeBus` (`bus.ts`), `docker/Caddyfile` `@sse` |
| Testing & Static Invariants | `/backend` (Testing), `/software-architect` | `route-inventory.test.ts`, `migrate.test.ts`, `env.test.ts`, `admin-gateway.contract.test.ts`, `eslint.config.mjs` |
| Containerization & CI/CD | `/backend` (CI/CD), `/docker`, `/devops` | `docker/Dockerfile.{web,admin,worker}`, `docker-compose.prod.yml`, `.github/workflows/ci.yml`, `scripts/cd-deploy.sh` |
| Modular Monolith & Design Patterns | `/software-architect`, `/software-design-architecture` | `packages/shared` (`./seed`), `packages/server-core` (`AdminDataGateway`), `Semaphore`, `zip.ts`, `RuleBasedSuggestionProvider` |

---

## 2. Giao tiếp Real-Time: Short Polling vs Long Polling vs SSE vs WebSockets

### 2.1 So sánh 4 cơ chế chuẩn

| Tiêu chí | Short Polling | Long Polling | **Server-Sent Events (SSE)** | WebSockets (`ws://` / `wss://`) |
|---|---|---|---|---|
| **Hướng truyền** | Client hỏi định kỳ (`GET` mỗi N giây) | Client mở request, server giữ tới khi có sự kiện | **1 chiều: Server → Client** trên HTTP thuần | **2 chiều (Full-Duplex)** sau HTTP `101 Upgrade` |
| **Chi phí kết nối** | Tốn header lặp lại, DB load cao nếu poll dày | Tốn thread/socket mở, reconnect liên tục | Nhẹ; chạy mượt trên **HTTP/2 multiplexing** (nhiều stream / 1 TCP) | 1 TCP socket/tab; cần sticky hoặc gateway riêng |
| **Tự động nối lại** | Tự code interval | Tự code loop | **Tích hợp sẵn (`EventSource`)** kèm `Last-Event-ID` | Phải tự viết reconnect + backoff + heartbeat |
| **Thân thiện Proxy/WAF** | Rất cao | Trung bình (hay dính proxy timeout) | Cao (HTTP chuẩn, nhưng **phải tắt buffering/gzip** ở proxy) | Cần proxy hỗ trợ `Upgrade: websocket` |
| **Khi nào chọn** | Dashboard cập nhật chậm (30–60s) | Hệ thống cũ không hỗ trợ SSE/WS | **Feed, thông báo, collaborative status, AI streaming, progress** | Chat 2 chiều tần suất cao, game multiplayer, whiteboard |

### 2.2 Ví dụ thực chiến từ Trip-Tracker: `RealtimeHub`, `Last-Event-ID` & Caddy SSE Bypass

Trip-Tracker chọn **SSE** (thay vì WebSockets) cho cập nhật chuyến đi cộng tác, thông báo in-app và share link công khai vì đa số tương tác ghi đã đi qua REST `POST/PATCH/DELETE` có authz/CSRF/rate-limit chuẩn, còn chiều đẩy xuống client là 1 chiều.

```mermaid
sequenceDiagram
    autonumber
    participant C as "Client (EventSource)"
    participant CD as "Caddyfile (:80 @sse)"
    participant API as "SSE Route (openAuthorizedChannelStream)"
    participant HUB as "RealtimeHub (In-Memory)"
    participant PG as "PgListenNotifyAdapter (PG16)"

    C->>CD: "GET /api/realtime/stream (Last-Event-ID: 41)"
    CD->>API: "Proxy với flush_interval -1, read_timeout 0, không gzip"
    API->>HUB: "Kiểm tra cap: 4000 total / 15 IP / 10 user / 200 shareToken"
    alt "Event 42..45 còn trong replayBufferSize (100)"
        HUB-->>C: "Replay events 42..45 qua SSE"
    else "Buffer đã trượt qua ID 41"
        HUB-->>C: "Event resync_required (client gọi REST sync lại)"
    end
    Note over API,PG: "Khi có mutation từ web hoặc worker"
    PG-->>HUB: "NOTIFY realtime_events (payload <= 7500 bytes)"
    HUB->>API: "Đẩy event vào ReadableStream"
    alt "Client đọc chậm (desiredSize <= 0 quá 3 lần)"
        API->>HUB: "Đóng stream slow-consumer để bảo vệ RAM"
    else "Client khỏe"
        API-->>C: "data: JSON + heartbeat mỗi 25s (max lifetime 1h)"
    end
```

Các hằng số và bảo vệ thực tế trong `packages/shared/src/realtime.ts` và `apps/web/src/server/realtime/hub.ts`:

- **Giới hạn tài nguyên chống cạn kiệt socket (`hub.ts`)**: `maxTotalConnections = 4000`, `maxConnectionsPerIp = 15`, `maxConnectionsPerUser = 10`, `maxConnectionsPerShareToken = 200`, `maxTrackedChannels = 2000`, `maxTrackedActors = 5000`, `idleChannelTtlMs = 5 phút`.
- **Envelope & Heartbeat (`realtime.ts`)**: `MAX_REALTIME_MESSAGE_BYTES = 4096`, `DEFAULT_REALTIME_HEARTBEAT_MS = 25_000` (giữ kết nối sống qua Cloudflare Tunnel), `DEFAULT_REALTIME_MAX_LIFETIME_MS = 60 * 60 * 1000` (buộc client reconnect mỗi giờ để cân bằng tải và kiểm tra lại quyền).
- **Replay & Slow-consumer protection (`openAuthorizedChannelStream` trong `hub.ts`)**: Phục vụ `/api/realtime/stream` và `/api/share/[token]/events`. Giữ `replayBufferSize = 100` sự kiện gần nhất để phục hồi khi client gửi `Last-Event-ID`; nếu khoảng trống quá lớn thì phát sự kiện `resync_required`. Khi `controller.desiredSize <= 0` lặp lại (`slowStrikes > 3`), server chủ động ngắt client đọc chậm thay vì phình RAM vô hạn.
- **Lưu ý phân biệt giữa các SSE endpoints**: Trong khi `/api/realtime/stream` và `/api/share/[token]/events` dùng `openAuthorizedChannelStream` (có `desiredSize <= 0`), thì `/api/trips/[id]/events/route.ts` và `/api/notifications/stream/route.ts` hiện dùng `TripRealtimeBus` (`bus.ts`, `PRESENCE_TTL_MS = 45_000`) hoặc `NotificationRealtimeBus` kết hợp `hub.subscribe` để kiểm tra thu hồi quyền (chưa dùng chung cơ chế `desiredSize <= 0`).
- **Fan-out đa instance**: `PgListenNotifyAdapter` (`hub.ts`) và `TripRealtimeBus.publishToPg` (`bus.ts`) dùng PostgreSQL `LISTEN/NOTIFY` (`realtime_events` / `trip_events`) với ngưỡng chặn **`7500` bytes** (dưới giới hạn cứng 8000 bytes của PostgreSQL); chế độ single-node hoặc `PGlite` dùng `LocalNoopAdapter` / `InMemorySharedBus`.
- **Reverse Proxy SSE Bypass (`docker/Caddyfile`)**: 4 route SSE (`/api/realtime/stream`, `/api/share/*/events`, `/api/trips/*/events`, `/api/notifications/stream`) được tách vào matcher `@sse` với `flush_interval -1`, `read_timeout 0` và đặt **ngoài** khối `encode zstd gzip` — nếu bật nén gzip buffering, các gói SSE nhỏ sẽ bị kẹt trong buffer tới khi đầy mới xả xuống trình duyệt!

### 2.3 Nhánh phát triển tiếp theo cho Real-Time (Future Evolution Branches)

1. **Nhánh A — Near-Term Multi-Replica (Valkey / Redis Pub-Sub Adapter):** Khi chạy nhiều replica Web vượt giới hạn payload 7500B của `LISTEN/NOTIFY` hoặc cần tách tải thông báo khỏi DB primary, triển khai `RealtimeCrossNodeAdapter` dùng Valkey Pub/Sub làm transport thay thế `PgListenNotifyAdapter` và chuẩn hóa `desiredSize <= 0` cho cả `trips/[id]/events` và `notifications/stream`.
2. **Nhánh B — Dedicated Edge SSE/WebSocket Gateway:** Khi kết nối đồng thời vượt 10k–20k (chiếm file descriptor và RAM của Next.js Node processes), tách kết nối dài sang gateway chuyên biệt (Go/Rust/Node stateless edge hoặc Cloudflare Durable Objects) xác thực qua token ngắn hạn và chỉ gọi Next.js backend cho mutation.
3. **Nhánh C — Distributed Event Streaming & Replay Log:** Khi cần lịch sử sự kiện bền vững xuyên restart (audit realtime, offline mobile sync hàng giờ), nâng cấp replay buffer từ RAM `replayBufferSize = 100` lên Redis Streams (`XREAD`) hoặc Kafka compacted topic.

---

## 3. Testing Pyramid, Contract Testing & Static Architecture Invariants

Thay vì chỉ viết unit test rời rạc dễ bị AI agent qua mặt bằng mock giả, Trip-Tracker kết hợp **4 tầng kiểm thử** với **bất biến kiến trúc tĩnh (Static Architecture Invariants)** chạy trong mỗi lần `pnpm test` và `pnpm lint`.

### 3.1 Testing Pyramid trong Trip-Tracker

| Tầng | Mục tiêu | Công cụ & Ví dụ xác minh trong Trip-Tracker |
|---|---|---|
| **1. Unit Tests** | Kiểm tra logic thuần (cursor HMAC, sanitizer, rule scoring, ZIP CRC32, theme contrast) | Vitest (`environment: 'node'`): `apps/web/src/lib/*.test.ts`, `apps/admin/src/lib/theme.test.ts` |
| **2. Integration Tests (In-Process PG)** | Test SQL thật, transaction, optimistic lock, migration idempotency không cần Docker nặng | `PGlite` WASM (`apps/web/src/server/db/migrate.test.ts` kiểm tra `unaccent`/`pg_trgm`/`citext`) |
| **3. Dual-Driver Contract Tests** | Bảo đảm hai implementation khác transport trả về hành vi và error code giống hệt nhau | `packages/server-core/src/admin-gateway.contract.test.ts`: chạy chung `runAdminDataGatewayContractSuite` lên cả `PostgresAdminGateway` và `InternalRpcAdminGateway` |
| **4. Static Architecture Invariants** | Khóa cứng quy tắc bảo mật, boundary import, migration parity để không agent/dev nào vô tình phá vỡ | `route-inventory.test.ts`, `migrate.test.ts`, `env.test.ts`, `uiPerformanceContracts.test.ts`, `eslint.config.mjs` |
| **5. Load & Chaos Tests** | Đo điểm gãy p95/p99, connection pool saturation, circuit breaker dưới tải đỉnh | `k6` / `scripts/loadtest/` *(trạng thái hiện tại: **kế hoạch / template dự kiến**, chưa có script trên disk)* |

### 3.2 Các Static Invariant Guards điển hình (chống AI agent phá kiến trúc)

1. **`apps/web/src/server/authz/route-inventory.test.ts`**:
   - Quét toàn bộ **137** `route.ts` của `apps/web` và **22** `route.ts` của `apps/admin`.
   - Bắt buộc mọi route phải bọc bằng `withAuthenticatedRoute`, `withOptionalAuthRoute`, `withPublicRoute` (nằm trong `PUBLIC_ROUTE_ALLOWLIST`), hoặc `withWorkerRoute` (`TC2`, `TC3`); mọi admin route phải có `requireAdminBffAccess` / `requireAdminFeedbackActor` (`TC-CORRECT-02`).
   - Kiểm tra `inspectNextRouteExports`: ép `runtime = 'nodejs'`, `dynamic = 'force-dynamic'` và cấm export hàm lạ ngoài HTTP verbs (`TC-CORRECT-01`).
   - Cấm tuyệt đối mọi lệnh `UPDATE` / `DELETE` trên bảng `audit_log` (`TC18`).
2. **`apps/web/src/server/db/migrate.test.ts`**: Kiểm tra đối xứng **1:1** giữa các file SQL trong `migrations/` (`0000`–`0025`, bỏ qua `0017`) và `meta/_journal.json` (`TC-CORRECT-03`).
3. **`packages/shared/src/env.test.ts`**: Xác minh `parseWebEnv`/`parseWorkerEnv`, quy tắc redact lỗi `EnvValidationError` và tính khớp với `.env.example` (`TC-001-06`..`09`).
4. **`eslint.config.mjs`**:
   - `@typescript-eslint/no-explicit-any: 'error'` toàn repo.
   - `no-restricted-imports` cấm kéo `@trip-tracker/shared/seed` vào `packages/shared/src/index.ts`, UI components hoặc `apps/admin` (ngăn kéo 482+ địa điểm seed vào client bundle).
   - `no-await-in-loop: 'error'` tại `apps/admin/src/server/**/*.ts` và `packages/server-core/src/**/*.ts` (chống N+1 query tuần tự).

### 3.3 Nhánh phát triển tiếp theo cho Testing & Quality Gates

1. **Nhánh A — `k6` CI Gates & `Testcontainers` Parity:** Bổ sung bộ script `k6` (baseline, spike SSE, OSRM failure chaos) và chạy integration tests trên PostgreSQL 16 + Valkey thật qua `Testcontainers` ở nightly/PR nặng để bắt khác biệt tinh vi giữa `PGlite` và PG16 (`pg_stat_statements`, lock contention).
2. **Nhánh B — Canary / Blue-Green & Expand-Contract Checks:** Tự động kiểm tra migration PR để từ chối lệnh khóa bảng hoặc xóa cột đang được code cũ đọc (`expand -> migrate -> contract`), kết hợp feature flag khi rollout.
3. **Nhánh C — Continuous Multi-Region Chaos & Synthetic Monitoring:** Chạy synthetic probe định kỳ từ nhiều vùng địa lý kiểm tra `/api/health`, SSE latency và tự động diễn tập failover DB / restore backup.

---

## 4. Containerization & CI/CD thực chiến

Phần hạ tầng Linux/Docker/Kubernetes chi tiết được trình bày tại [../07-he-thong-server/04-container-docker.md](../07-he-thong-server/04-container-docker.md) và [../07-he-thong-server/06-ci-cd-iac.md](../07-he-thong-server/06-ci-cd-iac.md); dưới đây là cầu nối thực chiến tại Trip-Tracker:

- **Multi-stage Dockerfiles (`docker/Dockerfile.{web,admin,worker}`)**: Dùng `node:22-alpine` qua 4 stage (`base -> deps -> builder -> runner`), chạy bằng user không có quyền root (`nextjs` / `worker`, `uid 1001`). `web` (`:3000`) và `admin` (`:3100`) dùng Next.js `output: 'standalone'` để thu gọn image runtime; `worker` chạy `node --import tsx src/index.ts`.
- **Origin Lockdown (`docker-compose.prod.yml`)**: `postgres`, `mailpit`, `minio` chỉ gắn vào `backend_net` (`internal: true`, `ports: !reset []`), không lộ port ra internet; `app` và `admin` bind `127.0.0.1`, bật `cap_drop: [ALL]`, `no-new-privileges: true`, `ulimits.nofile: 65536`.
- **CI Pipeline (`.github/workflows/ci.yml`)**: Chạy bắt buộc `pnpm lint && pnpm typecheck && pnpm test && pnpm build`, kiểm tra tồn tại standalone artifacts (`apps/web/.next/standalone/apps/web/server.js`, `apps/admin/.next/standalone/apps/admin/server.js`, `migrations/`, `popular-trips-v1.json`), `bash -n` trên các script deploy, và `docker compose config -q` cho toàn bộ profile (`base`, `cloudflare`, `cloudflare-quick`, `prod`).
- **Idempotent CD (`scripts/cd-deploy.sh` & `.github/workflows/cd.yml`)**: Dùng `flock` chống hai lần deploy đè nhau, giữ nguyên `.env` và tunnel đang chạy, đồng bộ dual quick-tunnel URL khi cần, sau khi `docker compose up -d` sẽ probe `200` trên `/api/health` của `app` và `admin`, đồng thời probe bảo mật xác nhận `/api/internal/admin/ping` trả `403`/`404`.

---

## 5. Kiến trúc Modular Monorepo, Dual-Driver Adapter & Streaming I/O

### 5.1 Ranh giới Modular Monorepo (`packages/*` + `apps/*`)

```mermaid
flowchart TB
    subgraph Apps["Apps (Deployable Units)"]
        WEB["apps/web (:3000 Next.js + API)"]
        ADM["apps/admin (:3100 Admin Portal)"]
        WRK["apps/worker (pg-boss Cron)"]
    end

    subgraph Packages["Shared Workspace Packages"]
        CORE["packages/server-core (AdminDataGateway + HMAC RPC)"]
        SH["packages/shared (Zod, Env, AI RuleBased)"]
        SEED["packages/shared/seed (482+ Places - Server Only)"]
        UI["packages/ui (StatusBadge, cn)"]
    end

    WEB --> SH
    WEB --> SEED
    WEB --> CORE
    WEB --> UI
    ADM --> SH
    ADM --> CORE
    ADM --> UI
    WRK --> SH

    ADM -->|"DATABASE_DRIVER=postgres"| PG["PG16 Direct (PostgresAdminGateway)"]
    ADM -->|"DATABASE_DRIVER=pglite-rpc"| RPC["POST /api/internal/admin/* (InternalRpcAdminGateway)"]
    RPC -->|"HMAC-SHA256 + Nonce Replay"| WEB
    WRK -->|"x-worker-secret (withWorkerRoute)"| WEB
```

### 5.2 Ba mẫu thiết kế nổi bật trong codebase

1. **Dual-Driver Adapter (`AdminDataGateway` trong `packages/server-core/src/admin-gateway.ts`)**:
   - Giao diện 16 phương thức chung cho cả `PostgresAdminGateway` (production: `apps/admin` kết nối trực tiếp PG16 bằng `SqlQueryExecutor`) và `InternalRpcAdminGateway` (local/dev `PGlite`: gọi `POST /api/internal/admin/:op` ký HMAC-SHA256 kèm nonce replay store). Nhờ adapter này, chế độ `$0` local-first không cần PG16 rời mà toàn bộ logic Admin vẫn được kiểm chứng cùng một contract test suite.
2. **Bounded Semaphore & Streaming PKZIP `O(1)` RAM (`apps/web/src/server/media/`)**:
   - **Semaphore (`concurrency.ts`)**: Bảo vệ bộ nhớ native ngoài V8 heap cho tác vụ nặng CPU/RAM (`sharpProcessSemaphore`: max `2` concurrent, queue `8`, timeout `10s`; `ogRenderSemaphore`: max `2` concurrent, queue `4`, timeout `5s`). Khi tràn hàng đợi hoặc quá hạn, ném ngay `503 SERVICE_UNAVAILABLE` kèm `Retry-After: 5` (fail-fast backpressure).
   - **Streaming PKZIP `0x0808` (`zip.ts`)**: Export toàn bộ ảnh + lịch trình chuyến đi dùng `createZipArchiveStream` với `node:zlib` (`createDeflateRaw`, `crc32`), bật `STREAMING_FLAGS = 0x0808` (Bit 3 Data Descriptor `0x08074b50` + Bit 11 UTF-8) để đẩy từng chunk ra `ReadableStream` ngay khi nén xong — không giữ toàn bộ file ZIP trong RAM, tránh OOM khi nhiều user export đồng thời.
3. **AI Provider Abstraction (`packages/shared/src/ai/provider.ts`)**:
   - Tách interface `AlternativeSuggestionProvider` khỏi cài đặt cụ thể. Bản `v1` chỉ dùng `RuleBasedSuggestionProvider` (`id = 'rule-based-v1'`, chấm điểm thuần túy theo region/area/category/duration/price/hot/public, **0 lời gọi LLM**), giúp đáp ứng nguyên tắc `$0` local-first và dễ hoán đổi sang LLM Gateway sau này mà không sửa tầng API.

### 5.3 Nhánh phát triển tiếp theo cho Kiến trúc & Streaming

1. **Nhánh A — Worker Direct DB Execution & Domain Package Extraction:** Khi lưu lượng background job tăng, đưa logic `reminders.scan`, `analytics.rollup` và `content-pipeline` thành service package dùng chung để `apps/worker` thực thi trực tiếp trên DB thay vì qua HTTP hop tới `apps/web`.
2. **Nhánh B — Event-Driven Outbox & LLM Gateway Adapter:** Triển khai `LlmSuggestionProvider` phía sau `AlternativeSuggestionProvider` có circuit breaker, token budget cap và fallback về `RuleBasedSuggestionProvider` khi LLM timeout/hết quota.
3. **Nhánh C — Independent Service Extraction theo ngưỡng đo:** Chỉ tách module nặng tài nguyên (như media transcoding hoặc AI ingestion) thành service/container riêng khi CPU/RAM profile xung đột với web API p95 latency hoặc cần đội ngũ deploy độc lập.

---

## 6. Lỗi thường gặp (đặc biệt ở code do AI agent viết)

- **Dùng WebSocket cho mọi bài toán 1 chiều:** Kéo theo độ phức tạp sticky session, custom auth handshake và firewall drop khi SSE + HTTP/2 đủ gọn và có `Last-Event-ID`.
- **Quên cấu hình reverse proxy cho SSE:** Bật `gzip` buffering hoặc giữ `read_timeout` ngắn làm stream treo rồi đứt mỗi 60s.
- **Không xử lý slow consumer trong SSE/WS:** Đẩy event liên tục vào stream của client mất mạng mà không kiểm tra `desiredSize <= 0` → rò rỉ bộ nhớ server.
- **Viết unit test mock toàn bộ DB và tự tin 100%:** Bỏ qua migration parity, transaction lock, và contract giữa hai driver (`postgres` vs `pglite-rpc`).
- **Nén toàn bộ ZIP/PDF trong `Buffer.concat`:** Chạy thử vài file nhỏ thì ổn, lên production 20 user tải cùng lúc là Node OOM crash.
- **Khai báo enum driver (`'s3'`, `'redis'`) trong config rồi giả định tính năng đã chạy:** Luôn kiểm tra code factory (`storage/index.ts`, `rate-limit-store.ts`) trước khi cấu hình production.

## Checklist review

- [ ] Real-time chọn đúng cơ chế (SSE cho 1 chiều, WS chỉ khi cần 2 chiều thực sự); có connection cap theo tổng/IP/user, heartbeat, max lifetime, và cơ chế ngắt slow consumer (`desiredSize <= 0`).
- [ ] Reverse proxy/CDN (Caddy/Nginx) tắt buffering và nén gzip cho các endpoint SSE (`flush_interval -1`).
- [ ] Cross-node pub/sub tính tới giới hạn kích thước payload (`NOTIFY <= 7500B`) hoặc dùng Redis/Valkey Pub-Sub khi scale ngang.
- [ ] Có đủ test behavior (Unit + Integration `PGlite`/PG + Contract test giữa các driver) và không sửa/bỏ qua static architecture invariant tests (`route-inventory`, `migrate`, `env`).
- [ ] Pipeline CI kiểm chứng đủ lint, strict TypeScript (0 `any`), test, standalone build, và cú pháp Docker/deploy script.
- [ ] Các tác vụ nặng CPU/native RAM (`sharp`, OG render, PDF/ZIP) có bounded `Semaphore` trả `503 + Retry-After` khi quá tải, và ưu tiên streaming I/O thay vì buffer toàn bộ trong RAM.
- [ ] Ranh giới Monorepo được tôn trọng: không kéo seed data/server secrets vào client bundle; các interface Adapter (`AdminDataGateway`, `MediaStorage`, `AlternativeSuggestionProvider`) giữ contract đồng nhất.
