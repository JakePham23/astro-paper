---
title: "Vòng đời một Request: Từ trình duyệt đến Database và quay về"
description: "Theo dấu từng chặng đường của một HTTP request từ trình duyệt qua DNS, TLS, CDN/WAF, Reverse Proxy/LB, vào các tầng Backend (Middleware, Controller, Service, Cache, Pool) xuống PostgreSQL và quay về kèm ngân sách độ trễ."
pubDatetime: 2026-11-23T06:00:00Z
featured: true
tags:
  - backend
  - system-design
  - networking
  - database
---

# Vòng đời một Request: Từ trình duyệt đến Database và quay về

**Mục đích:** Nhìn thấy bức tranh toàn cảnh (end-to-end) đường đi của một request trong hệ thống web hiện đại (lấy cảm hứng từ mô hình trực quan của *Designed to Scale* áp dụng cho LearnHub/QuestionHub) — để biết chính xác **chậm ở đâu**, **lỗi ở tầng nào**, và **trách nhiệm của từng lớp code**.

**Liên quan:** [08-thiet-ke-api.md](08-thiet-ke-api.md) · [09-scale-trieu-user.md](09-scale-trieu-user.md) · [11-bao-mat.md](11-bao-mat.md) · [12-observability-reliability.md](12-observability-reliability.md) · [14-realtime-testing-va-kien-truc-thuc-chien.md](14-realtime-testing-va-kien-truc-thuc-chien.md) · [../06-database-chuyen-sau/01-postgres-internals.md](../06-database-chuyen-sau/01-postgres-internals.md) · [../07-he-thong-server/02-mang-network.md](../07-he-thong-server/02-mang-network.md) · [../07-he-thong-server/03-load-balancer-reverse-proxy.md](../07-he-thong-server/03-load-balancer-reverse-proxy.md)

---

## 1. Sơ đồ tổng thể 8 chặng của một Request

Ví dụ thực tế trên LearnHub/QuestionHub: học sinh mở bài viết `GET /api/blogs/25` hoặc bấm nộp bài thi `POST /api/exams/12/submit`.

```mermaid
sequenceDiagram
    autonumber
    participant B as 1. Browser (Client)
    participant D as 2. DNS Resolver
    participant E as 4. CDN / WAF (Edge)
    participant L as 5. Reverse Proxy / LB
    participant A as 6a. Backend (Route→MW→Ctrl→Svc)
    participant C as 6b. Cache (RAM / Redis)
    participant P as 6c. Pool + PostgreSQL
    participant Q as 8. Queue / Worker

    B->>D: Tra cứu api.learnhub.vn
    D-->>B: IP của Cloudflare Edge (TTL)
    B->>E: 3. TCP + TLS 1.3 Handshake + HTTP Request
    E->>E: Chặn Bot/DDoS, trả ảnh tĩnh từ Edge
    E->>L: Chuyển tiếp HTTPS qua Private/Tunnel
    L->>A: Gắn X-Request-Id, X-Forwarded-For
    A->>A: RateLimit → Auth JWT → Validate DTO
    A->>C: Kiểm tra Cache-Aside (GET /blogs/25)
    alt Cache Hit (đọc)
        C-->>A: Trả JSON (~0.5ms)
    else Cache Miss hoặc Write (POST /submit)
        A->>P: Mượn connection từ pg.Pool
        P->>P: Index Scan / Transaction BEGIN..COMMIT
        P-->>A: Kết quả + trả connection về Pool
    end
    A-->>L: JSON DTO (không lộ stack/PII) + Set-Cookie
    L-->>B: HTTP 200/201 Response
    A--)Q: Bắn job nền (Email OTP, Reputation, Visit Log)
```

---

## 2. Chi tiết 8 chặng (Từ trình duyệt tới Database)

### Chặng 1: Trình duyệt đóng gói Request (Client Initiation)
- Khi người dùng bấm xem bài hoặc nộp bài, trình duyệt (hoặc Axios/Fetch) tạo gói HTTP Request gồm: `Method` (`GET`/`POST`), `URL`, `Headers` (`Authorization: Bearer <accessToken>`, `Content-Type: application/json`), `Cookie` (`refreshToken` dạng `HttpOnly` tự động đính kèm nếu cùng site), và `Body` JSON.

### Chặng 2: Phân giải tên miền (DNS Resolution)
- Trình duyệt kiểm tra theo thứ tự: **Browser DNS Cache → OS Cache → Router → Recursive Resolver (ISP/1.1.1.1) → Root → TLD (`.vn`/`.com`) → Authoritative NS**.
- Kết quả trả về địa chỉ IP của Edge/Load Balancer kèm **TTL** (ví dụ `300s`). Nếu hết hạn domain hoặc trỏ sai bản ghi `A/CNAME` → lỗi ngay ở bước này trước khi chạm tới server.

### Chặng 3: Thiết lập kết nối bảo mật (TCP + TLS 1.3 Handshake)
- **TCP 3-way handshake** (`SYN → SYN-ACK → ACK`): tốn **1 RTT** (~30–50ms từ Việt Nam sang Singapore).
- **TLS 1.3 handshake**: tốn thêm **1 RTT** để thỏa thuận khóa mã hóa và xác minh chứng chỉ SSL.
- **Tối ưu:** Nhờ **HTTP Keep-Alive** và **HTTP/2 multiplexing**, các request tiếp theo tái sử dụng kết nối đã mở → tiết kiệm ~60–100ms mỗi request.

### Chặng 4: Edge CDN / WAF (Cloudflare)
- Đóng vai trò "lá chắn" ngoài cùng:
  - **Ẩn IP thật** của server gốc (Origin IP).
  - **Chặn DDoS / Bot** ở tầng mạng & tầng ứng dụng (WAF).
  - **Trả trực tiếp file tĩnh / ảnh** từ Edge gần người dùng nhất (giảm 80–95% băng thông về server gốc).

### Chặng 5: Load Balancer / Reverse Proxy (Nginx / ALB)
- Nhận request từ Edge, thực hiện **TLS Termination** (hoặc Re-encrypt), nén `gzip/brotli`, giới hạn `client_max_body_size` (ví dụ `1m`–`10m`), gắn header theo vết `X-Request-Id` và IP thật `X-Forwarded-For`, rồi chọn 1 instance Backend đang khỏe (theo thuật toán **Least Connections** / **Round Robin**) qua **Readiness Check**.

### Chặng 6: Backend Server Compute & Data Access (Trọng tâm)
Đây là chặng quan trọng nhất nơi code Backend quyết định tính **đúng đắn**, **bảo mật** và **hiệu năng**:

1. **Router (`src/routes/`)**: Khớp URL & HTTP method, đặt **static routes** (`/user-attempts/:userId`, `/exercise-topics`) trước **dynamic routes** (`/:examId`, `/:topicId`).
2. **Middleware (`src/middleware/`)**:
   - `rateLimit`: Chặn brute-force (`/login`, `/verify-otp`).
   - `authenticateToken`: Verify chữ ký JWT + `exp` bằng thuật toán cố định, gán `req.user = { userId, username, role }`. Tuyệt đối không tin `userId` từ `req.body`.
3. **Controller (`src/controllers/`)**:
   - Chỉ làm nhiệm vụ HTTP: đọc `req.body` / `req.params` / `req.cookies`, validate kiểu dữ liệu & độ dài (ví dụ `fullName <= 255`, `limit <= 50`), gọi Service, set/clear cookie và trả `ResponseFactory`.
4. **Service (`src/services/`)**:
   - Chứa nghiệp vụ thuần túy (chấm điểm bài thi ở server, kiểm tra `refresh_tokens_used`, kiểm tra quyền sở hữu `user_id = $2`).
   - **Cache-Aside (L1 RAM / L2 Redis):** Với dữ liệu đọc nhiều ít đổi (cây chương trình học, câu hỏi đề thi cố định), kiểm tra Cache trước (`~0.5ms`); nếu Cache Miss mới đi xuống Pool/DB và nạp lại cache kèm **TTL + Jitter** (tránh *Cache Stampede*).
5. **Connection Pool (`pg.Pool` / PgBouncer):**
   - Mượn 1 kết nối TCP đã mở sẵn tới PostgreSQL (thay vì bắt tay TCP lại mất 30ms). Cấu hình fail-fast `connectionTimeoutMillis: 3000` và `statement_timeout: 5000`.
6. **PostgreSQL Execution:**
   - Lệnh `SELECT`: dùng **B-Tree / GIN / Partial Index** (`Index Scan` ~1–5ms thay vì `Seq Scan` hàng giây).
   - Lệnh `WRITE` nhiều bước (như `submitAttempt`, `toggleLike`): bọc `BEGIN ... COMMIT / ROLLBACK`, dùng câu SQL nguyên tử (`rowCount > 0`, `FOR UPDATE` khi phụ thuộc trạng thái cũ) để chống **Lost Update**.

### Chặng 7: Đóng gói Response & Quay về Client
- Service trả kết quả → Controller map sang **DTO tối thiểu** (tuyệt đối không trả `password_hash`, `secret_key`, hay `error.stack` làm lộ đường dẫn thư mục server).
- Nếu là `login` / `refresh`, gắn cookie `HttpOnly; SameSite=Strict; Secure`.
- Trình duyệt nhận JSON `200 OK` / `201 Created` và render giao diện.

### Chặng 8: Xử lý bất đồng bộ hậu trường (Async / Message Queue)
- Những việc chậm hoặc gọi bên thứ 3 (**gửi Email OTP qua SMTP**, **tính lại `reputation_score`**, **ghi log lượt truy cập `visit_log` theo lô**) **không** nên chặn luồng trả response ở Chặng 7 — đẩy sang **Queue (BullMQ / Worker)** để chạy ngầm và tự retry khi lỗi.

---

## 3. Bảng phân tách vai trò các tầng trong Backend

| Tầng | Nên làm | Tuyệt đối tránh |
| :--- | :--- | :--- |
| **Route** | Khai báo endpoint, gắn middleware (`authenticateToken`, `rateLimit`), bind controller | Viết SQL trực tiếp, validate dài dòng |
| **Middleware** | Auth JWT, Rate limit, CORS allowlist, Helmet, giới hạn body | Chứa logic nghiệp vụ CRUD |
| **Controller** | Validate `req.body/params`, lấy `req.user.userId`, set cookie, trả DTO/status code | Viết câu query DB hay `BEGIN/COMMIT` |
| **Service** | Logic nghiệp vụ, Transaction (`BEGIN/COMMIT`), gọi Cache/Queue/Service phụ | Đọc trực tiếp `req`/`res` của Express |
| **Utils / Constants** | Tập trung `ENV`, hằng số (`SALT_ROUNDS`, `OTP_EXPIRY_MS`, cookie options) | Hardcode `process.env.*` rải rác |

---

## 4. Ngân sách độ trễ (Latency Budget) & Lỗi đặc trưng từng chặng

Mục tiêu chuẩn cho một API đọc/ghi thông thường: **p95 < 200ms** (tại server).

| Chặng | Độ trễ điển hình | Lỗi đặc trưng khi chặng này hỏng | Cách xử lý |
| :--- | :---: | :--- | :--- |
| **DNS** | `0ms` (cached) – `50ms` | `NXDOMAIN`, `SERVFAIL` | Bật auto-renew domain, giữ TTL hợp lý |
| **TCP + TLS** | `0ms` (Keep-Alive) – `80ms` | `ETIMEDOUT`, `CERT_HAS_EXPIRED` | Keep-Alive, tự gia hạn SSL (ACME/Cloudflare) |
| **CDN / WAF** | `5 – 20ms` | `403 Blocked`, `429 Too Many Requests` | Whitelist rule hợp lệ, phân tầng rate-limit |
| **Reverse Proxy / LB** | `1 – 5ms` | `502 Bad Gateway`, `504 Gateway Timeout` | Readiness check, Connection Draining khi deploy |
| **Middleware + Ctrl** | `0.5 – 2ms` | `400 Bad Request`, `401`, `403` | Schema validation, fail-closed auth |
| **Cache (RAM / Redis)** | `0.05 – 1ms` | Stale data, Stampede, Penetration | Xóa cache khi update, TTL + Jitter, cache `null` ngắn |
| **pg.Pool + PostgreSQL** | `1 – 15ms` (có index) | `40P01` Deadlock, `40001` Serialization, `statement_timeout` | Index chuẩn, Transaction ngắn, Retry `40P01/40001` |

---

## 5. Ví dụ thực chiến từ Trip-Tracker: Edge Middleware → Node Guard → Dual-Driver DB

Khác với mô hình Express truyền thống ở LearnHub, **Trip-Tracker (`v0.3`)** vận hành Next.js 15 App Router phía sau **Cloudflare Edge → `cloudflared` → `docker/Caddyfile`**, với ranh giới tách biệt giữa **Edge Runtime** (`middleware.ts`), **Node.js Runtime** (`guard.ts`), và **Dual-Driver DB / Admin Gateway**.

```mermaid
sequenceDiagram
    autonumber
    participant C as "Client (Browser / Expo)"
    participant CF as "Cloudflare Edge (WAF/TLS)"
    participant TUN as "cloudflared (edge_net)"
    participant CD as "Caddyfile (:80)"
    participant MW as "middleware.ts (Edge Runtime)"
    participant GD as "guard.ts (Node.js Runtime)"
    participant DB as "Drizzle (PGlite / PG16)"
    participant ADM as "apps/admin (:3100 Dual-Driver)"

    C->>CF: "HTTPS (HTTP/2 or HTTP/3 QUIC)"
    CF->>TUN: "Tunnel + x-origin-verify secret"
    TUN->>CD: "HTTP tren edge_net"
    CD->>CD: "Block /api/internal/* (403), strip -Server, set X-Trip-Trusted-IP"
    alt "SSE stream route (@sse)"
        CD->>GD: "Proxy voi flush_interval -1, read_timeout 0 (khong gzip)"
    else "Standard API (<= 2MB) or Photo Upload (<= 12MB)"
        CD->>MW: "Forward request kem read_header 5s / read_body 15s"
    end
    MW->>MW: "Block /.git /.env (404), xoa x-trip-trusted-ip gia, check x-origin-verify (403)"
    MW->>GD: "Route handler (runtime='nodejs', dynamic='force-dynamic')"
    GD->>GD: "X-Request-Id, L1 MemoryRateLimitStore, ban/404 enum, CSRF, Session"
    GD->>DB: "pg.Pool (hoac PGlite WASM) voi statement/connection timeout"
    DB-->>GD: "Query result"
    GD-->>C: "JSON DTO + RateLimit-* + Referrer-Policy / X-Robots-Tag"
    Note over ADM,DB: "Admin Portal (:3100) dung PostgresAdminGateway (prod) hoac HMAC RPC qua backend_net (dev)"
```

### 5.1 Điểm kiểm soát từng chặng trong codebase Trip-Tracker

1. **Network Lockdown (`docker-compose.prod.yml`)**: `postgres`, `mailpit`, `minio` chỉ gắn vào `backend_net` (`internal: true`, `ports: !reset []`). `app` (`:3000`) và `admin` (`:3100`) bind `127.0.0.1`, chạy non-root với `cap_drop: [ALL]`, `no-new-privileges: true`, `ulimits.nofile: 65536`.
2. **Reverse Proxy (`docker/Caddyfile`)**: Ép `read_header 5s`, `read_body 15s`, `idle 120s`, `max_header_size 16KB` (chặn Slowloris). Chặn `/.git*`, `/.env*`, `/api/internal/*` với `403`. Xóa và ghi đè `X-Trip-Trusted-IP {remote_host}` để tầng app không tin header giả từ ngoài. Tách riêng 4 đường dẫn SSE vào `@sse` (`flush_interval -1`, không qua `encode zstd gzip`).
3. **Edge Gatekeeper (`apps/web/src/middleware.ts`)**: Chạy `applyMiddlewarePolicy` trên Edge Runtime (chỉ dùng Web Standard APIs). Xóa `x-bot-suspicion` và `x-trip-trusted-ip` giả nếu `TRUSTED_PROXY_MODE !== 'caddy'`, kiểm tra `x-origin-verify` bằng `constantTimeEqualsAscii` với `CLOUDFLARE_ORIGIN_SECRET` ở production (trừ `/api/health` và `/api/health/live`), chặn bot UA trên `/api/*` (`403`), gắn `Referrer-Policy: no-referrer` cho capability URLs và `X-Robots-Tag: noindex, nofollow, noarchive, nosnippet`.
4. **Node.js Route Guard (`apps/web/src/server/authz/guard.ts`)**: Mọi API route đều được bọc bằng `withAuthenticatedRoute`, `withOptionalAuthRoute`, `withPublicRoute` (allowlist), hoặc `withWorkerRoute` (`timingSafeEqual` trên `x-worker-secret`). `enforceIngressGuards` chuẩn hóa `X-Request-Id` (`resolveSafeRequestId` chỉ nhận UUID hợp lệ), kiểm tra `ban:ip:<ipHmac>` (24h), `enum404:<policy>:<ipHmac>` (10 lần 404 trong 5 phút → chặn 15 phút), và L1 `MemoryRateLimitStore`.
5. **Dual-Driver DB (`apps/web/src/server/db/index.ts`)**: Ở production (`postgres`), dùng `pg.Pool` (`idleTimeoutMillis: 30_000`, `connectionTimeoutMillis: 5_000`) + `getReadDb()` trỏ sang `DATABASE_READ_URL` (nếu cấu hình) + `DATABASE_DIRECT_URL` giữ `pg_advisory_lock(84729104)` khi chạy migration. Ở chế độ `$0` (`pglite`), dùng WASM Postgres kèm `citext`, `pg_trgm`, `unaccent`.

### 5.2 Edge Runtime vs Node.js Runtime, V8/Native RAM và HTTP/1.1–HTTP/2–HTTP/3

| Khía cạnh | Edge Runtime (`middleware.ts`) | Node.js Runtime (`guard.ts`, `route.ts`) |
|---|---|---|
| **API hỗ trợ** | Web Standard (`Request`, `Response`, `crypto.subtle`) | Đầy đủ Node (`node:crypto`, `fs`, `zlib`, `pg`, TCP sockets) |
| **Truy cập DB / Native C++** | **Không** (cấm import `db/index.ts`, `@node-rs/argon2`, `sharp`, `pino`) | **Có** (`pg.Pool`, `PGlite` WASM, `sharp`, `argon2`) |
| **Đặc thù bộ nhớ & CPU** | Footprint nhỏ, cold start cực nhanh | **V8 Heap** tách biệt với **Native/WASM RAM** (`sharp` C++ buffers, `PGlite` WASM heap) — dễ OOM nếu thiếu `Semaphore` hoặc streaming |
| **Rủi ro Event Loop** | Không được block bằng crypto nặng | V8 đơn luồng: JSON.parse khổng lồ, regex catastrophic, hoặc ZIP nén đồng bộ sẽ làm đứng toàn bộ request khác |

Về giao thức truyền tải:
- **HTTP/1.1**: Bị Head-of-Line (HoL) blocking ở tầng ứng dụng; trình duyệt phải mở 6 kết nối TCP/host → SSE rất dễ chạm giới hạn 6 tab/domain.
- **HTTP/2**: Multiplexing nhiều stream trên **1 kết nối TCP** + nén header HPACK → giải quyết giới hạn tab SSE; nhưng vẫn còn HoL blocking ở tầng TCP nếu rớt 1 gói tin.
- **HTTP/3 (QUIC trên UDP)**: Loại bỏ TCP HoL blocking, hỗ trợ 0-RTT reconnect khi người dùng di chuyển giữa Wi-Fi và 4G/5G (đặc biệt hữu ích cho mobile/Expo khi bật Cloudflare Edge).

---

## 6. Cây tri thức Request Lifecycle & Đối chiếu roadmap.sh

```text
Request Lifecycle Knowledge Tree
├── Internet & Transport (roadmap.sh/backend: Internet)
│   ├── DNS Hierarchy & TTL Caching
│   ├── TCP 3-Way Handshake, TLS 1.3 & HTTP/1.1 -> HTTP/2 -> HTTP/3 QUIC
│   └── CDN/WAF Edge Termination & Origin Hiding (Cloudflare + cloudflared)
├── Web Servers & Reverse Proxy (roadmap.sh/backend: Web Servers; /linux)
│   ├── Slowloris Timeouts (read_header / read_body), Body Caps & Header Stripping
│   └── SSE Buffering Bypass (flush_interval -1, no gzip)
└── OS & Runtime Internals (roadmap.sh/backend: OS & General Knowledge; /docker)
    ├── Edge Runtime (L7 Filter) vs Node.js Event Loop (V8 Heap vs Native/WASM RAM)
    └── Connection Pooling (pg.Pool / PgBouncer) & Cascading Latency Budgets
```

- Đối chiếu **`roadmap.sh/backend`**: Phủ trực tiếp cụm *Internet*, *OS and General Knowledge* (Processes, Concurrency, I/O & Memory Management), và *Web Servers* (`Caddy`, `Nginx`).
- Đối chiếu **`roadmap.sh/linux` & `/docker`**: Giải thích lý do cần `ulimits.nofile: 65536`, `cap_drop: [ALL]`, và cô lập mạng `internal: true`.

---

## 7. Nhánh phát triển tiếp theo (Future Evolution Branches)

1. **Nhánh A — Single-Cluster HA (Near-Term Scale):** Khi lưu lượng vượt 1 VPS, chạy nhiều replica `app` sau Load Balancer, chuyển DB sang Managed PG16 + PgBouncer + Valkey HA, và bật Cloudflare Turnstile/WAF rules nâng cao ở Edge.
2. **Nhánh B — Edge Compute & Offloaded Media CDN:** Đưa các route đọc tĩnh/geo-routing lên Edge Workers và offload tải ảnh sang Cloudflare R2/S3 với `307` presigned URL để giải phóng hoàn toàn Node.js worker khỏi I/O ảnh.
3. **Nhánh C — Multi-Region Active-Active & Kubernetes Ingress:** Tách lưu lượng theo vùng địa lý với HTTP/3 Anycast, Kubernetes Ingress + HPA, và Connection Draining tự động theo Readiness Probe.

---

## Checklist review

- [ ] Mọi logic kiểm tra auth/DB/native crypto nằm ở Node.js runtime (`runtime = 'nodejs'`), không import nhầm vào `middleware.ts` (Edge Runtime).
- [ ] Reverse proxy (Caddy/Nginx) xóa/ghi đè `X-Trip-Trusted-IP` / `X-Forwarded-For` và tắt buffering/gzip cho SSE; backend chỉ tin header proxy khi cấu hình `TRUSTED_PROXY_MODE` khớp hạ tầng thật.
- [ ] Origin được ẩn hoàn toàn khỏi public internet (`backend_net` `internal: true` hoặc firewall + `x-origin-verify` kiểm tra hằng thời gian).
- [ ] Có timeout giảm dần từ ngoài vào trong (proxy read/body → HTTP handler → `pg.Pool` `connectionTimeoutMillis` / `statement_timeout`).
- [ ] Không có tác vụ đồng bộ nặng CPU/RAM (nén ZIP lớn, xử lý ảnh không giới hạn, `JSON.parse` body không trần) chặn Event Loop của Node.js.
