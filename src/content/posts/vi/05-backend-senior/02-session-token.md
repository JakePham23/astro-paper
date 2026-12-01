---
title: "Session và Token – duy trì đăng nhập"
description: "chọn và thiết kế đúng cơ chế duy trì đăng nhập (session phía server hay JWT), cookie, CSRF, access/refresh token, thu hồi, logout một/mọi thiết bị, timeout, và vận hành ở quy..."
pubDatetime: 2026-11-19T07:00:00Z
modDatetime: 2026-12-01T04:00:00Z
featured: false
tags:
  - backend
  - system-design
  - security
---
# Session và Token – duy trì đăng nhập

**Mục đích:** chọn và thiết kế đúng cơ chế duy trì đăng nhập (session phía server hay JWT), cookie, CSRF, access/refresh token, thu hồi, logout một/mọi thiết bị, timeout, và vận hành ở quy mô 200k user đồng thời.
**Liên quan:** [00-README.md](00-README.md) · [01-authentication.md](01-authentication.md) · [03-phan-quyen.md](03-phan-quyen.md) · [04-module-tai-khoan.md](04-module-tai-khoan.md) · [08-thiet-ke-api.md](08-thiet-ke-api.md) · [09-scale-trieu-user.md](09-scale-trieu-user.md) · [11-bao-mat.md](11-bao-mat.md) · [13-checklist-review-backend.md](13-checklist-review-backend.md)
**Roadmap.sh:** [`roadmap.sh/backend`](https://roadmap.sh/backend) (Web Security: Cookie/Session, JWT, OAuth 2.0) · [`roadmap.sh/api-design`](https://roadmap.sh/api-design) (Authentication: Cookies, Bearer Tokens, Token Rotation, BFF)

> Ví dụ nền dùng TypeScript + PostgreSQL + Redis, đối chiếu trực tiếp với **Case study thực chiến từ Trip-Tracker (`v0.3`)** cho mô hình Dual Cookie/Bearer và Admin Portal Isolation. Khái niệm áp dụng cho mọi stack.

### Bản đồ kiến thức (Knowledge Tree)

```text
Session & Token Architecture (/backend: Web Security + /api-design)
├── 1. Session Models (Opaque Server Session vs Stateless JWT)
│   ├── Trade-offs: Revocation speed, payload size, CPU vs I/O
│   └── Phantom Token / BFF pattern (edge cookie -> internal short-lived JWT)
├── 2. Web Cookie Hardening & CSRF Defense
│   ├── __Host- prefix, HttpOnly, Secure, SameSite=Lax vs Strict
│   └── Origin / Referer / Sec-Fetch-Site verification (vs Bearer exemption)
├── 3. Mobile / API Token Lifecycle
│   ├── Opaque Bearer / Short-lived Access + Refresh Token Rotation (FOR UPDATE)
│   └── Token Family reuse detection, JWT alg allowlist & JWKS (kid)
├── 4. Session Scale & Eviction
│   ├── SHA-256 token hashing at rest, lastUsedAt write throttling
│   └── Concurrent session cap eviction, security_version / user_ver invalidation
└── 5. Admin & Privileged Isolation
    ├── Separate __Host-trip_admin_session (SameSite=Strict, 15m/8h, cap 3)
    └── Single-use HMAC Handoff (60s nonce) & Cloudflare Access RS256 JWKS
```

---

## 1. Hai mô hình

| | **Session phía server (opaque)** | **Token tự chứa (JWT)** |
|---|---|---|
| Client giữ gì | ID ngẫu nhiên vô nghĩa (cookie) | Token chứa claim, có chữ ký |
| Server kiểm tra | Tra Redis/DB theo ID | Kiểm tra chữ ký + `exp`, không cần tra |
| Thu hồi tức thì | **Dễ** — xóa bản ghi | **Khó** — token còn hạn vẫn hợp lệ, phải có denylist hoặc TTL ngắn |
| Chi phí mỗi request | 1 lượt Redis (~0.2–1 ms) | CPU kiểm chữ ký (~0.05 ms với ES256/EdDSA) |
| Đổi quyền có hiệu lực | Ngay | Khi token hết hạn |
| Kích thước | ~32 byte | 300 B – vài KB, gửi mỗi request |
| Phù hợp | Web app first-party (LearnHub web) | API phân tán nhiều service, bên thứ ba, mobile với access token ngắn |

### Quy tắc quyết định

- **Web first-party (cùng domain/site) → session opaque trong cookie.** Đơn giản, thu hồi được, không có bí mật ở JavaScript.
- **Nhiều service nội bộ cần danh tính mà không gọi về auth** → gateway đổi session thành **JWT ngắn hạn (1–5 phút)** chuyển vào trong (pattern "phantom token"/token exchange). Client không giữ JWT dài hạn.
- **Mobile / bên thứ ba** → access token ngắn (5–15 phút) + refresh token xoay vòng.
- **Không dùng** JWT dài hạn (vài ngày) lưu `localStorage` "cho stateless" — mất khả năng logout, bị XSS là mất token.

"Stateless" là lý do sai phổ biến: ở 200k người đồng thời, 1 lượt Redis/request là việc nhỏ (một cụm Redis xử lý hàng trăm nghìn ops/giây). Khả năng thu hồi quan trọng hơn.

---

## 2. Cookie đúng chuẩn

```http
Set-Cookie: __Host-lh_sid=<32 byte ngẫu nhiên base64url>; Path=/; Secure; HttpOnly; SameSite=Lax; Max-Age=1209600
```

| Thuộc tính | Tác dụng | Bỏ đi thì |
|---|---|---|
| `HttpOnly` | JS không đọc được | XSS lấy cắp session |
| `Secure` | Chỉ gửi qua HTTPS | Lộ trên mạng không mã hóa |
| `SameSite=Lax` | Không gửi trong request POST cross-site | CSRF dễ hơn |
| `SameSite=Strict` | Không gửi cả khi bấm link từ site khác | Người dùng bấm link email vào bị "chưa đăng nhập" — thường dùng cho cookie phụ của thao tác nhạy cảm |
| `__Host-` prefix | Bắt buộc `Secure`, `Path=/`, không `Domain` → subdomain khác không ghi đè được | Subdomain bị chiếm (ví dụ blog) có thể cài cookie fixation |
| Không đặt `Domain` | Cookie chỉ cho đúng host | Gửi sang mọi subdomain |

Session ID: ≥ 128 bit entropy từ CSPRNG (`crypto.randomBytes(32)`). **Lưu hash của ID** trong Redis/DB (SHA-256) — dump Redis bị lộ cũng không dùng được.

---

## 3. CSRF

Cookie tự gửi theo request → site độc có thể khiến trình duyệt nạn nhân gửi request thay đổi trạng thái.

| Lớp phòng thủ | Ghi chú |
|---|---|
| `SameSite=Lax` | Chặn phần lớn, nhưng không chặn GET thay đổi trạng thái và request từ subdomain cùng site |
| **Không thay đổi trạng thái bằng GET** | Bắt buộc |
| Kiểm tra `Origin` / `Sec-Fetch-Site` với request ghi | Rẻ, hiệu quả: từ chối nếu `Origin` không nằm trong allowlist |
| CSRF token (synchronizer hoặc double-submit có ký) | Bắt buộc khi phải hỗ trợ trình duyệt cũ, hoặc form đăng nhập/đăng xuất |
| API thuần dùng header `Authorization: Bearer` (không cookie) | Không bị CSRF, nhưng token phải nằm ở nơi JS đọc được → rủi ro XSS |

```ts
// Middleware: kiểm tra Origin cho mọi phương thức ghi
const ALLOWED = new Set(["https://learnhub.example"]);
app.use((req, res, next) => {
  if (["GET", "HEAD", "OPTIONS"].includes(req.method)) return next();
  const origin = req.get("origin") ?? "";
  const site = req.get("sec-fetch-site");
  if (ALLOWED.has(origin) || site === "same-origin") return next();
  return res.status(403).json({ error: "csrf_rejected" });
});
```

CORS **không** phải chống CSRF: CORS chỉ chặn đọc phản hồi, request vẫn được gửi. Không bao giờ cấu hình `Access-Control-Allow-Origin` phản chiếu theo `Origin` kèm `Allow-Credentials: true`.

---

## 4. Thiết kế lưu session

### 4.1 Redis (đường nóng) + PostgreSQL (danh sách thiết bị, audit)

```sql
CREATE TABLE sessions (
  id              UUID PRIMARY KEY,                 -- id nội bộ, hiển thị trong "thiết bị của tôi"
  user_id         BIGINT NOT NULL REFERENCES users(id),
  token_hash      BYTEA  NOT NULL UNIQUE,           -- SHA-256(session token)
  created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
  last_seen_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
  absolute_expiry TIMESTAMPTZ NOT NULL,
  auth_time       TIMESTAMPTZ NOT NULL,             -- cho step-up
  amr             TEXT[] NOT NULL,                  -- {'pwd','totp'}
  ip              INET,
  user_agent      TEXT,
  revoked_at      TIMESTAMPTZ,
  revoke_reason   TEXT
);
CREATE INDEX ON sessions (user_id) WHERE revoked_at IS NULL;
```

Redis:

```
sess:{token_hash}        HASH  {sid, uid, auth_time, amr, ver}   TTL = idle timeout
user_sess:{uid}          SET   {token_hash,...}                    -- để logout tất cả
user_ver:{uid}           STRING  số phiên bản quyền/bảo mật      -- tăng khi đổi mật khẩu, đổi role
```

### 4.2 Xác thực mỗi request

```ts
async function authenticate(req, res, next) {
  const raw = req.cookies["__Host-lh_sid"];
  if (!raw) return res.status(401).json({ error: "unauthenticated" });
  const key = `sess:${sha256hex(raw)}`;
  const s = await redis.hgetall(key);
  if (!s.uid) return res.status(401).json({ error: "unauthenticated" });

  // Absolute timeout
  if (Date.now() > Number(s.abs_exp)) { await revoke(raw, "absolute_timeout"); return res.status(401).json({ error: "session_expired" }); }

  // Gia hạn idle timeout (sliding), nhưng không quá thường xuyên để giảm ghi
  if (Date.now() - Number(s.touched) > 60_000) {
    await redis.multi().expire(key, IDLE_SECONDS).hset(key, "touched", Date.now()).exec();
    queue.publish("session.touched", { sid: s.sid }); // cập nhật last_seen_at bất đồng bộ, không ghi DB mỗi request
  }
  req.auth = { userId: s.uid, sessionId: s.sid, authTime: Number(s.auth_time), amr: s.amr.split(",") };
  next();
}
```

### 4.3 Timeout

| Loại | LearnHub (học viên) | LearnHub (admin) | Ý nghĩa |
|---|---|---|---|
| Idle timeout | 7 ngày ("ghi nhớ") / 2 giờ (không ghi nhớ) | 30 phút | Không hoạt động quá lâu → hết hạn |
| Absolute timeout | 30 ngày | 8 giờ | Hết hạn dù đang hoạt động — giới hạn thiệt hại nếu bị đánh cắp |
| Step-up window | 10 phút | 5 phút | Hành động nhạy cảm cần xác thực lại |

---

## 5. Access token + Refresh token (mobile, API)

### 5.1 Thiết kế

| Token | Dạng | Thời hạn | Lưu ở client |
|---|---|---|---|
| Access token | JWT ký ES256/EdDSA, ngắn | 5–15 phút | Bộ nhớ (web) / Keychain-Keystore (mobile) |
| Refresh token | Opaque ngẫu nhiên, lưu hash ở server | 30 ngày, xoay vòng | Cookie `HttpOnly` (web, path `/v1/auth/refresh`) / Keychain-Keystore (mobile) |

### 5.2 Rotation + phát hiện tái sử dụng (token family)

Mỗi lần dùng refresh token → cấp **cặp mới**, đánh dấu token cũ đã dùng. Nếu một token **đã dùng** lại được trình lên → có kẻ đánh cắp → **thu hồi cả family**.

```mermaid
sequenceDiagram
    participant C as Client hợp lệ
    participant X as Kẻ tấn công
    participant A as Auth
    C->>A: refresh RT1
    A-->>C: AT2 + RT2 (RT1 đánh dấu used, cùng family F)
    X->>A: refresh RT1 (đã đánh cắp trước đó)
    A->>A: RT1 đã used → tái sử dụng!
    A->>A: thu hồi toàn bộ family F (RT2 cũng chết)
    A-->>X: 401
    C->>A: refresh RT2
    A-->>C: 401 → đăng nhập lại
```

```sql
CREATE TABLE refresh_tokens (
  id          UUID PRIMARY KEY,
  family_id   UUID   NOT NULL,
  session_id  UUID   NOT NULL REFERENCES sessions(id),
  token_hash  BYTEA  NOT NULL UNIQUE,
  parent_id   UUID,
  used_at     TIMESTAMPTZ,
  expires_at  TIMESTAMPTZ NOT NULL,
  revoked_at  TIMESTAMPTZ
);
CREATE INDEX ON refresh_tokens (family_id);
```

```ts
async function refresh(rawToken: string) {
  return db.tx(async (t) => {
    const rt = await t.oneOrNone(
      "SELECT * FROM refresh_tokens WHERE token_hash = $1 FOR UPDATE", [sha256(rawToken)]);
    if (!rt || rt.revoked_at || rt.expires_at < new Date()) throw new Unauthorized();

    if (rt.used_at) {
      // Cho phép "grace" vài giây khi client gửi 2 request refresh đồng thời (mạng chập chờn) — tùy chọn, có ghi log
      if (Date.now() - rt.used_at.getTime() > 10_000) {
        await t.none("UPDATE refresh_tokens SET revoked_at = now() WHERE family_id = $1", [rt.family_id]);
        await revokeSession(t, rt.session_id, "refresh_reuse");
        audit.log("refresh_token_reuse", { family: rt.family_id });
        throw new Unauthorized();
      }
    }
    await t.none("UPDATE refresh_tokens SET used_at = now() WHERE id = $1", [rt.id]);
    const next = newOpaqueToken();
    await t.none(`INSERT INTO refresh_tokens (id, family_id, session_id, token_hash, parent_id, expires_at)
                  VALUES ($1,$2,$3,$4,$5, now() + interval '30 days')`,
      [uuid(), rt.family_id, rt.session_id, sha256(next), rt.id]);
    return { accessToken: signAccessToken(rt.session_id), refreshToken: next };
  });
}
```

`FOR UPDATE` là bắt buộc: không có nó, hai request refresh đồng thời đều thấy `used_at IS NULL` và cùng nhận token mới (race condition).

---

## 6. JWT – những bẫy phải biết

| Bẫy | Đúng |
|---|---|
| Chấp nhận `alg: none` hoặc để token tự chọn thuật toán | **Cố định** thuật toán cho phép khi verify: `jwt.verify(t, key, { algorithms: ["ES256"] })` |
| Nhầm HS256/RS256 (dùng public key làm HMAC secret) | Như trên — allowlist thuật toán |
| Không kiểm `iss`, `aud`, `exp`, `nbf` | Kiểm đủ; cho phép lệch giờ ≤ 60 s |
| Đưa email, số điện thoại, quyền chi tiết vào payload | JWT chỉ **ký**, không mã hóa — ai cũng đọc được. Chỉ để `sub`, `sid`, `scope`, `exp`, `iat`, `jti` |
| Token quá to (nhét cả danh sách quyền) | Header vượt giới hạn 8 KB của proxy; tra quyền ở server |
| Một khóa ký mãi mãi | Xoay khóa: header `kid`, công bố **JWKS** (`/.well-known/jwks.json`) chứa khóa hiện tại + khóa trước; ký bằng khóa mới, giữ khóa cũ đến khi token cũ hết hạn |
| Tự viết code parse/verify | Dùng thư viện chuẩn (`jose`) |
| Dùng JWT làm session dài hạn + "logout" chỉ xóa phía client | Token vẫn dùng được; cần TTL ngắn + kiểm `sid` còn sống hoặc denylist `jti` |

Thu hồi JWT: (1) TTL ngắn; (2) mỗi token có `sid` → service kiểm `sid` trong Redis khi thao tác nhạy cảm; (3) `user_ver` — token mang `ver`, nếu `ver` < `user_ver:{uid}` trong Redis thì từ chối (đổi mật khẩu → tăng ver → mọi token cũ chết).

---

## 7. Logout

| Thao tác | Việc phải làm |
|---|---|
| Logout thiết bị này | Xóa `sess:{hash}` trong Redis, `revoked_at` trong DB, thu hồi refresh family của session, `Set-Cookie` với `Max-Age=0` |
| Logout thiết bị khác (từ danh sách) | Kiểm tra session đó **thuộc user hiện tại** (không thì IDOR), rồi thu hồi như trên |
| Logout tất cả | Thu hồi mọi session của user (`user_sess:{uid}`), tăng `user_ver` |
| Tự động logout tất cả | Khi đổi mật khẩu, reset mật khẩu, tắt MFA, phát hiện refresh reuse, admin khóa tài khoản |

```http
POST /v1/auth/logout                 → 204
POST /v1/auth/logout-all             → 204   (cần step-up)
GET  /v1/me/sessions                 → 200 [{ "id": "...", "current": true, "device": "Chrome trên Windows", "ip_city": "Hà Nội", "last_seen_at": "..." }]
DELETE /v1/me/sessions/{sessionId}   → 204 | 404 (không thuộc user cũng trả 404)
```

Logout dùng `POST` (không `GET` — tránh bị kích hoạt bởi `<img src>`) và có kiểm tra CSRF.

---

## 8. Session ở quy mô lớn

| Vấn đề | Giải pháp |
|---|---|
| 200k user đồng thời, ~5–10 triệu session còn hạn | Mỗi session ~300 B trong Redis → vài GB: Redis Cluster hoặc dịch vụ quản lý (ElastiCache, Memorystore); bật persistence AOF hoặc chấp nhận mất session khi sự cố (user đăng nhập lại) — quyết định có ý thức |
| **Sticky session** (gắn user vào 1 server) | **Anti-pattern**: server chết là mất session, phân tải lệch, khó autoscale. Session phải ở store dùng chung, server stateless |
| Redis chết | Fail closed (từ chối) với thao tác ghi; cân nhắc cho phép đọc nội dung công khai. Có replica + failover tự động |
| Ghi `last_seen_at` mỗi request | Gom/throttle (1 lần/phút), cập nhật bất đồng bộ |
| Nhiều region | Session store theo region của user hoặc replicate; JWT ngắn hạn giúp service ở region khác verify không cần gọi về |
| Hot key | Không có key dùng chung cho mọi user trong đường nóng |

---

## 9. Web vs Mobile vs SPA

| Client | Khuyến nghị |
|---|---|
| Web server-rendered / SPA cùng site | Session cookie `__Host-`, `HttpOnly`, `SameSite=Lax`, kiểm tra Origin |
| SPA khác domain với API | **BFF (Backend-for-Frontend)**: BFF cùng site giữ token, trình duyệt chỉ có cookie session với BFF. Tránh lưu token trong `localStorage` |
| Mobile native | OAuth Authorization Code + PKCE qua system browser; access token ngắn trong bộ nhớ, refresh token trong Keychain/Keystore; rotation; có thể DPoP để gắn token với thiết bị |
| CLI / thiết bị TV | Device Authorization Grant (RFC 8628) |

---

## 9.1 Case study thực chiến từ Trip-Tracker (v0.3): Dual Cookie/Bearer & Admin Isolation

Trip-Tracker vận hành đồng thời **Web App (`apps/web`, `:3000`)**, **iOS Mobile App (`apps/mobile`)**, và **Admin Portal tách biệt (`apps/admin`, `:3100`)** trên một lớp session opaque thống nhất nhưng cô lập nghiêm ngặt theo ngữ cảnh rủi ro:

### 1. Consumer Web Cookie & Sliding Renewal (`apps/web/src/server/auth/session.ts`)

- **Lưu hash, không lưu raw token**: `createSession()` sinh `rawToken = generateSecureToken(32)` (256 bit CSPRNG), băm `sessionId = sha256Hex(rawToken)` làm khóa chính `sessions.id` trong PostgreSQL/PGlite. Kể cả khi DB bị dump, kẻ tấn công không tái tạo được `rawToken`.
- **Cookie prefix chuẩn bảo mật**: Trong production HTTPS (`isHttpsApp`), dùng `PROD_SESSION_COOKIE_NAME = '__Host-trip_session'` (local dev: `DEV_SESSION_COOKIE_NAME = 'trip_session'`), cấu hình `httpOnly: true`, `sameSite: 'lax'`, `path: '/'`, không đặt `Domain`.
- **Sliding renewal + `lastUsedAt` write throttle**:
  - `SESSION_DURATION_MS = 30 * 24 * 60 * 60 * 1000` (30 ngày).
  - Chỉ gia hạn `expiresAt` khi thời gian còn lại `< SESSION_RENEW_THRESHOLD_MS` (`15` ngày) trong `validateSessionToken()`.
  - Để tránh viết DB ở mỗi request đọc, cập nhật `lastUsedAt` bị throttle **5 phút** (`now - session.lastUsedAt > 5 * 60 * 1000` và kiểm tra thêm `lastUsedWriteAt` Map in-memory).
- **Giới hạn phiên đồng thời**: `MAX_ACTIVE_SESSIONS_PER_USER = 10`. Khi tạo phiên mới vượt quá 10, `createSession()` tự động thu hồi các phiên cũ nhất sắp xếp theo `desc(sessions.lastUsedAt), desc(sessions.createdAt)`.

### 2. Mobile `Authorization: Bearer` & Miễn trừ CSRF có điều kiện (`csrf.ts`)

- `extractAuthTokenFromRequest()` ưu tiên đọc `Authorization: Bearer <token>` trước cookie.
- Endpoint `POST /api/auth/mobile/login` (`apps/web/src/app/api/auth/mobile/login/route.ts`) tạo session với `deviceKind = 'ios'` và trả `{ requiresMfa: false, accessToken: result.rawToken, tokenType: 'Bearer', expiresAt, user }` (không gắn cookie).
- Trong `verifyCsrfOrigin()` (`apps/web/src/server/auth/csrf.ts`), các request mang thuần `Authorization: Bearer` **được miễn kiểm tra `Origin`/`Referer`** vì Bearer token không tự động đính kèm bởi trình duyệt (ambient authority). Ngược lại, mọi mutation dùng cookie (`POST/PUT/PATCH/DELETE`) đều phải khớp `Origin`/`Referer` với `APP_URL`, `Host`, hoặc `X-Forwarded-Host` — nếu sai trả `403 CSRF_REJECTED`.

### 3. Cô lập hoàn toàn phiên Admin (`packages/server-core/src/`)

`apps/admin` (`:3100`) **không dùng chung cookie với `apps/web`** (`:3000`). Cơ chế chuyển tiếp và phiên quản trị được tách qua 3 module trong `packages/server-core`:

- **60s Single-Use Handoff (`admin-handoff.ts`)**: Admin đã đăng nhập trên Web gọi `POST /api/admin/handoff` (`roles: ['admin']`, rate limit 20/60s) để ký token `base64url(payload).base64url(HMAC-SHA256)` chứa `nonce` 16 byte hex và `ADMIN_HANDOFF_TTL_SEC = 60`. Khi redirect sang `apps/admin`, `POST /api/auth/handoff` xác minh chữ ký bằng `crypto.timingSafeEqual`, kiểm tra `iat`/`exp`, và tiêu thụ `nonce` một lần duy nhất trong `createNonceReplayStore(120_000, 10_000)` (`HANDOFF_REPLAYED` / `HANDOFF_EXPIRED`).
- **Admin Session siêu chặt (`admin-security.ts`)**: Cookie riêng `ADMIN_PROD_SESSION_COOKIE_NAME = '__Host-trip_admin_session'` với `sameSite: 'strict'`, `ADMIN_SLIDING_TTL_MS = 15 * 60 * 1000` (15 phút idle), `ADMIN_ABSOLUTE_TTL_MS = 8 * 60 * 60 * 1000` (8 giờ tuyệt đối), `ADMIN_MAX_SESSIONS_PER_USER = 3`. Đặc biệt, `verifyAdminCsrfOrigin()` **KHÔNG BAO GIỜ miễn trừ Bearer token** cho các route mutation của Admin BFF.
- **3 Chế độ triển khai Fail-Closed (`cf-access.ts`)**: `ADMIN_DEPLOYMENT_MODES = ['loopback', 'cloudflare-access', 'session-handoff']`. `validateAdminStartupSecurity()` buộc crash fail-closed nếu thiếu khóa ký hoặc chạy `pglite` ở production. Ở chế độ `cloudflare-access`, `verifyCloudflareAccessJwt()` bắt buộc `alg === 'RS256'` + `kid`, kiểm tra `exp`/`nbf`/`iss`/`aud`, và cache JWKS từ `https://<teamDomain>/cdn-cgi/access/certs` trong `JWKS_CACHE_TTL_MS = 15 * 60 * 1000` (có singleflight `jwksInFlight` và force-refresh khi gặp `kid` lạ).

```mermaid
sequenceDiagram
    participant B as "Browser (Admin)"
    participant W as "apps/web (:3000)"
    participant A as "apps/admin (:3100)"
    participant S as "NonceReplayStore + DB"

    B->>W: "POST /api/admin/handoff (cookie __Host-trip_session, role=admin)"
    W->>W: "signAdminHandoffToken (TTL=60s, 16-byte nonce, HMAC-SHA256)"
    W-->>B: "200 { redirectUrl }"
    B->>A: "POST /api/auth/handoff { token } (Origin = apps/admin)"
    A->>A: "verifyAdminCsrfOrigin() (no Bearer exemption)"
    A->>S: "verifyAdminHandoffToken() + consume nonce (single-use)"
    alt "Hết hạn >60s hoặc nonce đã dùng"
        S-->>A: "HANDOFF_EXPIRED / HANDOFF_REPLAYED"
        A-->>B: "403 Forbidden (HANDOFF_EXPIRED / HANDOFF_REPLAYED)"
    else "Hợp lệ"
        A->>S: "Tạo admin session (cap=3, sliding=15m, abs=8h)"
        A-->>B: "200 + Set-Cookie __Host-trip_admin_session (SameSite=Strict)"
    end
```

---

## 9.2 Nhánh phát triển tiếp theo (Future Evolution Branches)

| Nhánh tiến hóa | Ngưỡng kích hoạt (Trigger) | Đánh đổi (Trade-offs) | Lộ trình nâng cấp từ Trip-Tracker `v0.3` |
|---|---|---|---|
| **Nhánh A — Valkey/Redis Hot Session Cache + `user_ver`** | Khi DB đọc `sessions` ở mỗi request vượt >20% CPU primary hoặc chạy nhiều pod Web | Thêm đồng bộ invalidation giữa Redis và Postgres; cần HA cho Valkey | (1) Cache `sess:<sha256>` trong Valkey TTL 15 phút (fallback đọc PG nếu miss); (2) Lưu `user_ver` để thu hồi tức thì toàn bộ phiên khi đổi mật khẩu/role; (3) Batch cập nhật `lastUsedAt` |
| **Nhánh B — Short-Lived JWT + Refresh Token Family cho Mobile** | Khi tách API gateway/microservice hoặc cần xác thực offline tại edge | Tăng phức tạp `refresh_tokens` table + `FOR UPDATE` reuse detection & xoay JWKS (`kid`) | (1) Giữ Web dùng cookie `__Host-trip_session` (BFF); (2) Chuyển `apps/mobile` từ opaque 30d sang Access JWT 15 phút (EdDSA/ES256) + Refresh Token xoay vòng phát hiện reuse; (3) Public `/.well-known/jwks.json` |
| **Nhánh C — Sender-Constrained Tokens (DPoP / mTLS)** | Khi yêu cầu tuân thủ tài chính/zero-trust cao, chống đánh cắp Bearer token từ thiết bị | Client Mobile phải sinh cặp khóa trong Secure Enclave/Keystore và ký proof mỗi request | (1) Triển khai DPoP (RFC 9449) gắn `jkt` thumbprint vào session/token của `apps/mobile`; (2) Bật mTLS cho kết nối giữa Edge proxy và `apps/admin` nội bộ |

---

## 10. Lỗi agent AI hay mắc

| Lỗi | Hậu quả |
|---|---|
| JWT 7–30 ngày trong `localStorage`, "logout" chỉ xóa phía client | XSS lấy token; không thu hồi được |
| `jwt.verify` không truyền `algorithms` | Tấn công đổi thuật toán |
| Không tạo session mới sau login | Session fixation |
| Session ID là `userId` + timestamp, hoặc UUIDv1/v4 từ thư viện không phải CSPRNG | Đoán được |
| Lưu session token thô trong DB | DB lộ = chiếm mọi phiên |
| Refresh không xoay vòng hoặc không `FOR UPDATE` | Token bị đánh cắp dùng mãi; race condition |
| Logout bằng `GET` | CSRF đăng xuất |
| `DELETE /sessions/{id}` không kiểm tra chủ sở hữu | Đăng xuất người khác |
| Đổi mật khẩu không thu hồi session khác | Kẻ đã chiếm phiên vẫn ở lại |
| CORS `origin: true, credentials: true` | Mọi site đọc được dữ liệu người dùng |

## Checklist review

- [ ] Có ghi rõ (ADR) lý do chọn session opaque hay JWT; web first-party dùng cookie session.
- [ ] Cookie: `__Host-` (hoặc `Secure`), `HttpOnly`, `SameSite=Lax/Strict`, không `Domain`.
- [ ] Session ID ≥ 128 bit CSPRNG; lưu hash; tạo mới sau login và sau tăng quyền.
- [ ] CSRF: không GET thay đổi trạng thái; kiểm Origin/`Sec-Fetch-Site` hoặc CSRF token; CORS không phản chiếu origin với credentials.
- [ ] Có idle timeout và absolute timeout; `auth_time` cho step-up.
- [ ] Refresh token opaque, lưu hash, xoay vòng, phát hiện reuse → thu hồi family, có khóa hàng (`FOR UPDATE`).
- [ ] JWT: allowlist thuật toán, kiểm `iss`/`aud`/`exp`, payload không chứa dữ liệu nhạy cảm, có `kid` + JWKS để xoay khóa, TTL ngắn.
- [ ] Logout một/tất cả thiết bị hoạt động; kiểm chủ sở hữu khi xóa session; đổi/reset mật khẩu thu hồi các phiên khác.
- [ ] Không sticky session; session store có HA; hành vi khi Redis lỗi được định nghĩa.
- [ ] Không ghi DB mỗi request cho `last_seen_at`.
- [ ] Test: hết hạn idle/absolute, refresh reuse, refresh đồng thời, logout-all, cookie flags, CSRF bị từ chối.
