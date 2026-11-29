# 🔐 Phase 1 Spec — Spring Security, JWT Rotation & Granular RBAC

> **Mục đích:** Tài liệu thiết kế kỹ thuật chi tiết cho **Phase 1 (Bảo mật & Phân quyền)** — phần bạn sẽ code đầu tiên trước khi xây dựng các module nghiệp vụ khách sạn trong [01-hotel-business-requirements.md](file:///c:/Users/anh97/Desktop/room-booking-system/docs/01-hotel-business-requirements.md).

---

## 1. Kiến Trúc Bảo Mật Tổng Thể

Hệ thống sử dụng mô hình **Stateless REST API Security** với các cơ chế đạt chuẩn production (rất có giá trị khi trình bày phỏng vấn):

1. **Access Token (JWT ngắn hạn — 15 phút):**
   - Ký bằng HMAC-SHA256 (`HS256`) với secret >= 256-bit lưu qua biến môi trường (`JWT_SECRET`).
   - Chỉ mang claims tối thiểu: `sub` (userId), `email`, `tv` (`tokenVersion`), `jti` (JWT ID), `iat`, `exp`. **Không** nhúng `roles`/`permissions` — authorities được load từ DB/cache theo `userId` (xem 4.2.D) để quyền luôn đồng bộ và token gọn nhẹ.
2. **Refresh Token Rotation (dài hạn — 7 ngày, lưu hash SHA-256 trong DB):**
   - **Không bao giờ lưu Refresh Token dạng plain-text** trong DB (chỉ lưu `token_hash = SHA-256(rawToken)`).
   - Mỗi lần gọi `/api/auth/refresh`: token cũ bị đánh dấu `revoked = true` và cấp ra cặp Access + Refresh Token mới trong cùng một `token_family`.
   - **Token Reuse Detection (Phát hiện đánh cắp token):** Nếu một Refresh Token đã `revoked` lại bị gửi lên lần nữa → hệ thống hiểu là token đã bị lộ → **thu hồi toàn bộ `token_family` đó ngay lập tức** (buộc cả kẻ tấn công lẫn user đăng nhập lại) và trả `401 TOKEN_REUSE_DETECTED`.
3. **Logout & Revoke All Sessions:**
   - `/api/auth/logout`: thu hồi Refresh Token hiện tại.
   - `/api/auth/logout-all`: thu hồi toàn bộ Refresh Token của user (đăng xuất khỏi mọi thiết bị) + tăng `token_version` trên bảng `users` để vô hiệu hoá ngay lập tức mọi Access Token còn hạn mà không cần Redis.
4. **Password Security & Brute-Force Protection:**
   - Mã hoá mật khẩu bằng `BCryptPasswordEncoder` (strength `12`).
   - Đếm số lần đăng nhập sai (`failed_login_attempts`): sai liên tiếp **5 lần** → tự động khoá tạm thời **15 phút** (`locked_until`). Đăng nhập thành công → reset về `0`.
5. **Granular Permission-based RBAC + Ownership Check:**
   - Dùng `@EnableMethodSecurity` và kiểm tra `@PreAuthorize("hasAuthority('...')")` thay vì hard-code role.
   - Chống lỗi bảo mật **IDOR** (Insecure Direct Object Reference): user thường chỉ được thao tác trên `Booking`/`Payment` của chính mình (kiểm tra bằng custom security bean `@bookingSecurity.isOwner(#id, authentication)` hoặc trong Service).

---

## 2. Phân Quyền RBAC (Roles & Permissions)

### 2.1 Danh Sách 5 Roles Chuẩn Khách Sạn

| Role | Mô tả |
|---|---|
| `GUEST` | Khách hàng mặc định khi tự đăng ký |
| `HOUSEKEEPING` | Nhân viên buồng phòng — cập nhật tình trạng dọn phòng |
| `RECEPTIONIST` | Lễ tân — vận hành check-in/out, phụ thu, walk-in, đổi phòng |
| `ADMIN` | Quản lý khách sạn — quản lý hạng phòng, phòng, giá, chính sách, user, hoàn tiền |
| `SUPER_ADMIN` | Quản trị hệ thống — toàn quyền + tạo tài khoản nhân sự & gán Role |

### 2.2 Permission Matrix Đầy Đủ

| Nhóm | Permission | GUEST | HOUSEKEEPING | RECEPTIONIST | ADMIN | SUPER_ADMIN |
|---|---|:---:|:---:|:---:|:---:|:---:|
| **Room Type** | `ROOM_TYPE_VIEW` *(public)* | ✅ | ✅ | ✅ | ✅ | ✅ |
| | `ROOM_TYPE_MANAGE` | ❌ | ❌ | ❌ | ✅ | ✅ |
| **Room** | `ROOM_VIEW` | ❌ | ✅ | ✅ | ✅ | ✅ |
| | `ROOM_MANAGE` | ❌ | ❌ | ❌ | ✅ | ✅ |
| | `ROOM_OPERATIONAL_UPDATE` | ❌ | ❌ | ✅ | ✅ | ✅ |
| | `ROOM_HOUSEKEEPING_UPDATE` | ❌ | ✅ | ✅ | ✅ | ✅ |
| **Booking** | `BOOKING_CREATE_OWN` | ✅ | ❌ | ✅ | ✅ | ✅ |
| | `BOOKING_VIEW_OWN` | ✅ | ❌ | ✅ | ✅ | ✅ |
| | `BOOKING_CANCEL_OWN` | ✅ | ❌ | ✅ | ✅ | ✅ |
| | `BOOKING_VIEW_ALL` | ❌ | ❌ | ✅ | ✅ | ✅ |
| | `BOOKING_CREATE_WALK_IN` | ❌ | ❌ | ✅ | ✅ | ✅ |
| | `BOOKING_CANCEL_ANY` | ❌ | ❌ | ✅ | ✅ | ✅ |
| **Front Desk** | `CHECKIN_MANAGE` | ❌ | ❌ | ✅ | ✅ | ✅ |
| | `CHECKOUT_MANAGE` | ❌ | ❌ | ✅ | ✅ | ✅ |
| | `BOOKING_ROOM_MOVE` | ❌ | ❌ | ✅ | ✅ | ✅ |
| | `BOOKING_CHARGE_MANAGE` | ❌ | ❌ | ✅ | ✅ | ✅ |
| | `BOOKING_MARK_NO_SHOW` | ❌ | ❌ | ✅ | ✅ | ✅ |
| **Payment** | `PAYMENT_INITIATE_OWN` | ✅ | ❌ | ✅ | ✅ | ✅ |
| | `PAYMENT_VIEW_OWN` | ✅ | ❌ | ✅ | ✅ | ✅ |
| | `PAYMENT_RECORD_COUNTER` | ❌ | ❌ | ✅ | ✅ | ✅ |
| | `PAYMENT_VIEW_ALL` | ❌ | ❌ | ✅ | ✅ | ✅ |
| | `PAYMENT_REFUND` | ❌ | ❌ | ❌ | ✅ | ✅ |
| **Policy** | `POLICY_MANAGE` | ❌ | ❌ | ❌ | ✅ | ✅ |
| **User & Role** | `USER_VIEW` | ❌ | ❌ | ❌ | ✅ | ✅ |
| | `USER_STATUS_MANAGE` | ❌ | ❌ | ❌ | ✅ | ✅ |
| | `STAFF_CREATE` | ❌ | ❌ | ❌ | ❌ | ✅ |
| | `ROLE_ASSIGN` | ❌ | ❌ | ❌ | ❌ | ✅ |
| | `ROLE_VIEW` | ❌ | ❌ | ❌ | ✅ | ✅ |

> **Lưu ý thiết kế:** Trong Spring Security, mỗi `UserDetails` sẽ load danh sách `GrantedAuthority` bao gồm **cả Role (`ROLE_ADMIN`) lẫn toàn bộ Permission của các Role đó (`ROOM_MANAGE`, `BOOKING_VIEW_ALL`...)**. Nhờ vậy bạn vừa có thể dùng `hasAuthority('CHECKIN_MANAGE')` ở từng API, vừa dễ mở rộng thêm Role mới mà không cần sửa code Controller.

---

## 3. Database Schema (Flyway Migrations — Phase 1)

### 3.1 `V1__create_security_tables.sql`

```sql
CREATE TABLE users (
    id                    BIGINT AUTO_INCREMENT PRIMARY KEY,
    email                 VARCHAR(150) NOT NULL UNIQUE,
    password_hash         VARCHAR(255) NOT NULL,
    full_name             VARCHAR(120) NOT NULL,
    phone                 VARCHAR(20),
    status                VARCHAR(20) NOT NULL DEFAULT 'ACTIVE', -- ACTIVE, LOCKED, DISABLED
    failed_login_attempts INT NOT NULL DEFAULT 0,
    locked_until          DATETIME(6) NULL,
    token_version         INT NOT NULL DEFAULT 0, -- Tăng lên khi logout-all / đổi mật khẩu / bị khoá
    created_at            DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
    updated_at            DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6) ON UPDATE CURRENT_TIMESTAMP(6),
    INDEX idx_users_status (status)
);

CREATE TABLE roles (
    id          BIGINT AUTO_INCREMENT PRIMARY KEY,
    code        VARCHAR(50) NOT NULL UNIQUE, -- GUEST, HOUSEKEEPING, RECEPTIONIST, ADMIN, SUPER_ADMIN
    name        VARCHAR(100) NOT NULL,
    description VARCHAR(255)
);

CREATE TABLE permissions (
    id          BIGINT AUTO_INCREMENT PRIMARY KEY,
    code        VARCHAR(80) NOT NULL UNIQUE, -- VD: CHECKIN_MANAGE, ROOM_MANAGE
    module      VARCHAR(50) NOT NULL,        -- VD: ROOM, BOOKING, FRONT_DESK, PAYMENT, USER
    description VARCHAR(255)
);

CREATE TABLE user_roles (
    user_id BIGINT NOT NULL,
    role_id BIGINT NOT NULL,
    assigned_at DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
    PRIMARY KEY (user_id, role_id),
    CONSTRAINT fk_user_roles_user FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    CONSTRAINT fk_user_roles_role FOREIGN KEY (role_id) REFERENCES roles(id) ON DELETE RESTRICT
);

CREATE TABLE role_permissions (
    role_id       BIGINT NOT NULL,
    permission_id BIGINT NOT NULL,
    PRIMARY KEY (role_id, permission_id),
    CONSTRAINT fk_role_perm_role FOREIGN KEY (role_id) REFERENCES roles(id) ON DELETE CASCADE,
    CONSTRAINT fk_role_perm_perm FOREIGN KEY (permission_id) REFERENCES permissions(id) ON DELETE CASCADE
);

CREATE TABLE refresh_tokens (
    id                BIGINT AUTO_INCREMENT PRIMARY KEY,
    user_id           BIGINT NOT NULL,
    token_hash        VARCHAR(64) NOT NULL UNIQUE, -- SHA-256 hex (64 chars)
    token_family      VARCHAR(36) NOT NULL,        -- UUID nhóm các token xoay vòng từ 1 lần login
    expires_at        DATETIME(6) NOT NULL,
    revoked           BOOLEAN NOT NULL DEFAULT FALSE,
    revoked_at        DATETIME(6) NULL,
    replaced_by_hash  VARCHAR(64) NULL,
    ip_address        VARCHAR(45) NULL,
    user_agent        VARCHAR(255) NULL,
    created_at        DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
    CONSTRAINT fk_refresh_tokens_user FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    INDEX idx_refresh_tokens_user (user_id),
    INDEX idx_refresh_tokens_family (token_family),
    INDEX idx_refresh_tokens_expires (expires_at)
);
```

### 3.2 `V2__seed_rbac_data.sql`
- Seed đủ **5 Roles** (`GUEST`, `HOUSEKEEPING`, `RECEPTIONIST`, `ADMIN`, `SUPER_ADMIN`).
- Seed toàn bộ **28 Permissions** theo bảng mục 2.2 và mapping vào `role_permissions`.
- Tài khoản `SUPER_ADMIN` khởi tạo nên tạo qua `ApplicationRunner` đọc từ biến môi trường (`APP_BOOTSTRAP_ADMIN_EMAIL`, `APP_BOOTSTRAP_ADMIN_PASSWORD`) nếu DB chưa có Super Admin — **không hard-code mật khẩu admin trong file SQL commit lên Git**.

---

## 4. Chi Tiết Các Luồng Auth & API Phase 1

### 4.1 Endpoints Phase 1

| Method | Endpoint | Quyền truy cập | Mô tả |
|---|---|---|---|
| `POST` | `/api/auth/register` | Public | Đăng ký tài khoản mới (mặc định role `GUEST`) |
| `POST` | `/api/auth/login` | Public | Đăng nhập, trả `accessToken`, `refreshToken`, `expiresIn`, thông tin user + permissions |
| `POST` | `/api/auth/refresh` | Public *(kèm refresh token)* | Xoay vòng Refresh Token & cấp Access Token mới (có Reuse Detection) |
| `POST` | `/api/auth/logout` | Authenticated | Thu hồi Refresh Token hiện tại |
| `POST` | `/api/auth/logout-all` | Authenticated | Thu hồi toàn bộ Refresh Token & tăng `token_version` |
| `GET` | `/api/auth/me` | Authenticated | Xem hồ sơ bản thân, roles và danh sách permissions |
| `PUT` | `/api/auth/change-password` | Authenticated | Đổi mật khẩu (verify mật khẩu cũ, tăng `token_version`, revoke toàn bộ phiên cũ) |
| `GET` | `/api/users` | `USER_VIEW` | Danh sách users (phân trang, lọc theo email/role/status) |
| `GET` | `/api/users/{id}` | `USER_VIEW` | Chi tiết 1 user |
| `POST` | `/api/users/staff` | `STAFF_CREATE` | Super Admin tạo tài khoản nhân viên (`RECEPTIONIST`, `HOUSEKEEPING`, `ADMIN`) |
| `PATCH` | `/api/users/{id}/status` | `USER_STATUS_MANAGE` | Khoá / Mở khoá tài khoản (khi khoá phải tăng `token_version` + revoke hết refresh token; không cho tự khoá mình hoặc khoá `SUPER_ADMIN`) |
| `PUT` | `/api/users/{id}/roles` | `ROLE_ASSIGN` | Gán danh sách roles cho user (tăng `token_version` để quyền mới có hiệu lực ngay; không cho tự gỡ quyền `SUPER_ADMIN` của chính mình) |
| `GET` | `/api/roles` | `ROLE_VIEW` | Danh sách các roles cùng tập permissions của từng role |

### 4.2 Quy Tắc Xử Lý Quan Trọng

#### A. Đăng ký (`POST /api/auth/register`)
- Validate: `email` đúng định dạng, `password` tối thiểu 8 ký tự gồm chữ hoa, chữ thường, số; `fullName` không rỗng.
- Chuẩn hoá email (`trim().toLowerCase()`).
- Kiểm tra trùng email → `409 Conflict` (`EMAIL_ALREADY_EXISTS`).
- Luôn gán duy nhất role `GUEST` — **tuyệt đối không nhận field `role` từ request body** (chống lỗ hổng Privilege Escalation).

#### B. Đăng nhập (`POST /api/auth/login`)
1. Tìm user theo email. Nếu không tồn tại → vẫn chạy một lần `PasswordEncoder.matches()` với hash giả (cân bằng thời gian phản hồi) rồi trả `401 INVALID_CREDENTIALS` (chống User Enumeration).
2. **Kiểm tra khoá TRƯỚC khi verify mật khẩu** (chống Password Oracle, CPU DoS và gia hạn khoá vô hạn):
   - `status` là `DISABLED`/`LOCKED` (Admin khoá) hoặc `lockedUntil != null && lockedUntil.isAfter(now)` → trả ngay `423 ACCOUNT_LOCKED` (kèm thời điểm mở khoá nếu là khoá tạm). **Không** chạy `matches()` và **không** gia hạn `lockedUntil`.
   - Trade-off: `423` cho biết email tồn tại trong lúc bị khoá; chấp nhận và giảm thiểu bằng rate-limit theo IP ở tầng gateway/filter.
3. Nếu `lockedUntil != null && lockedUntil <= now` (khoá tạm đã hết hạn) → reset `failedLoginAttempts = 0`, `lockedUntil = null` rồi mới verify.
4. Verify password bằng `PasswordEncoder.matches()`:
   - **Sai:** tăng `failedLoginAttempts` bằng `UPDATE ... SET failed_login_attempts = failed_login_attempts + 1` (atomic). Khi đạt `>= 5` → `lockedUntil = now + 15 phút` (chỉ set một lần vì bước 2 chặn mọi request sau đó). Trả `401 INVALID_CREDENTIALS`. **Transaction:** bộ đếm phải commit dù ném exception (`@Transactional(noRollbackFor = AppException.class)` hoặc `REQUIRES_NEW`), nếu không sẽ bị rollback và lockout không hoạt động.
   - **Đúng:** reset `failedLoginAttempts = 0`, `lockedUntil = null`.
5. Sinh `accessToken` (chứa `userId`, `tokenVersion`) và `refreshToken` (random 64 bytes Base64URL, lưu `SHA-256(refreshToken)` vào bảng `refresh_tokens` với `tokenFamily = UUID.randomUUID()`).

#### C. Xoay vòng Token (`POST /api/auth/refresh`)
1. Hash token gửi lên (`SHA-256`) và tìm trong `refresh_tokens` bằng `SELECT ... FOR UPDATE` (khoá dòng token để hai request refresh song song không cùng thành công).
2. Không tìm thấy → `401 INVALID_REFRESH_TOKEN`.
3. **Nếu `revoked == true`:**
   - **Token đã bị xoay vòng** (`replacedByHash != null`) và `revokedAt` trong vòng `<= 10 giây` (Grace Period do trình duyệt gửi nhiều request song song) → trả `409 REFRESH_IN_PROGRESS` (client retry với token mới), **không** huỷ family.
   - **Token đã bị xoay vòng** nhưng ngoài Grace Period → xác định là bị đánh cắp: thu hồi toàn bộ `token_family` (`UPDATE refresh_tokens SET revoked = true, revoked_at = now WHERE token_family = :family AND revoked = false`), ghi warning security log và trả `401 TOKEN_REUSE_DETECTED`. **Bắt buộc commit việc thu hồi trước khi trả lỗi** bằng `REQUIRES_NEW` hoặc `@Transactional(noRollbackFor = AppException.class)`; nếu không, exception sẽ rollback câu `UPDATE` và family không bị thu hồi. Chỉ thu hồi family đó, **không** tăng `tokenVersion` toàn cục (không đá văng thiết bị khác). *Trade-off:* Access Token của family bị lộ vẫn sống tối đa 15 phút (xem ADR-04).
   - **Token bị revoke do logout/logout-all/Admin khoá** (`replacedByHash == null`) → chỉ trả `401 INVALID_REFRESH_TOKEN`, không kích hoạt cơ chế reuse.
4. Nếu `expiresAt < now` → `401 REFRESH_TOKEN_EXPIRED`.
5. Nếu `user.status != ACTIVE` → `423 ACCOUNT_LOCKED`.
6. **Hợp lệ:**
   - Sinh `newRefreshToken` mới (cùng `token_family`), lưu bản ghi mới.
   - Đánh dấu token cũ `revoked = true`, `revokedAt = now`, `replacedByHash = newTokenHash`.
   - Cấp `newAccessToken` và trả về client.

#### D. `JwtAuthenticationFilter` (Kiểm tra mỗi request)
1. Đọc header `Authorization: Bearer <token>`. Nếu không có → bỏ qua để filter chain xử lý tiếp (cho public endpoints).
2. Verify chữ ký & `exp` của JWT. Nếu hết hạn → delegating sang `AuthenticationEntryPoint` trả `401 TOKEN_EXPIRED`.
3. Lấy `userId` và `tokenVersion` từ claims:
   - Load `UserPrincipal` (gồm status, `tokenVersion`, roles, permissions).
   - Nếu `user.status != ACTIVE` hoặc `!jwtTokenVersion.equals(user.tokenVersion)` → từ chối ngay (`401 TOKEN_REVOKED`)! *(Cơ chế `tokenVersion` giúp revoke Access Token ngay lập tức khi user logout-all, đổi mật khẩu, bị Admin khoá hoặc bị đổi Role — không bị trễ 15 phút!)*
4. Set `UsernamePasswordAuthenticationToken` vào `SecurityContextHolder`.

---

## 5. Cấu Hình Spring Security (Tương Thích Spring Boot 4)

### 5.1 Cấu Trúc Package Đề Xuất Cho Phase 1 (Modular Monolith — Theo Quy tắc 1)

```text
com.room_booking_system.demo
├── common/
│   ├── config/
│   │   └── ClockConfig.java               # Bean Clock + HotelZoneId (Quy tắc 7)
│   ├── exception/
│   │   ├── GlobalExceptionHandler.java
│   │   ├── ErrorResponse.java
│   │   └── AppException.java              # + các exception con chuẩn hoá
│   └── web/
│       └── TraceIdFilter.java             # Gắn traceId vào MDC & Response header
└── auth/
    ├── config/
    │   ├── SecurityConfig.java            # SecurityFilterChain, PasswordEncoder, CORS
    │   ├── JwtProperties.java             # @ConfigurationProperties("app.jwt")
    │   └── DataBootstrapConfig.java       # Tạo SUPER_ADMIN từ env nếu DB chưa có
    ├── security/
    │   ├── JwtService.java                # Generate / Parse / Validate JWT (claims tối giản)
    │   ├── JwtAuthenticationFilter.java   # OncePerRequestFilter + check tokenVersion
    │   ├── CustomUserDetails.java         # Chứa id, email, tokenVersion, authorities
    │   ├── CustomUserDetailsService.java  # Load user + roles + permissions (JOIN FETCH)
    │   ├── RestAuthenticationEntryPoint.java  # Trả JSON 401 chuẩn
    │   └── RestAccessDeniedHandler.java       # Trả JSON 403 chuẩn
    ├── entity/
    │   ├── User.java, UserStatus.java
    │   ├── Role.java, Permission.java
    │   └── RefreshToken.java
    ├── repository/
    │   ├── UserRepository.java
    │   ├── RoleRepository.java
    │   ├── PermissionRepository.java
    │   └── RefreshTokenRepository.java
    ├── service/
    │   ├── AuthService.java
    │   └── UserManagementService.java
    ├── controller/
    │   ├── AuthController.java
    │   ├── UserController.java
    │   └── RoleController.java
    └── dto/
        └── (Java 21 records cho Auth, User, Role)
```

### 5.2 Quy Tắc `SecurityFilterChain`
- `csrf(AbstractHttpConfigurer::disable)` (REST API stateless dùng Bearer token).
- `sessionManagement(sm -> sm.sessionCreationPolicy(SessionCreationPolicy.STATELESS))`.
- `exceptionHandling`: gắn `RestAuthenticationEntryPoint` (401) và `RestAccessDeniedHandler` (403) để luôn trả JSON đúng chuẩn `ErrorResponse` thay vì trang lỗi mặc định của Spring.
- Public routes:
  - `POST /api/auth/register`, `POST /api/auth/login`, `POST /api/auth/refresh`
  - `GET /api/room-types/**` *(cho khách vãng lai xem hạng phòng trước khi đăng nhập — mở ở Phase 2)*
  - `POST /api/webhooks/payment` *(xác thực bằng chữ ký HMAC-SHA256 riêng — mở ở Phase 4)*
  - `/v3/api-docs/**`, `/swagger-ui/**`, `/actuator/health`
- Mọi route còn lại: `.anyRequest().authenticated()` + kiểm soát chi tiết bằng `@PreAuthorize("hasAuthority('...')")`.

### 5.3 Dependency Cần Bổ Sung Vào `pom.xml` Cho Phase 1
Hiện tại [pom.xml](file:///c:/Users/anh97/Desktop/room-booking-system/pom.xml) đã có `spring-boot-starter-security`, `spring-boot-starter-data-jpa`, `spring-boot-starter-flyway`, `spring-boot-starter-validation`, `spring-boot-starter-webmvc`, `mysql-connector-j`. Cần bổ sung cho Phase 1:
- **JWT:** `io.jsonwebtoken:jjwt-api/impl/jackson:0.12.6`, hoặc `spring-security-oauth2-jose` (Nimbus). *Lưu ý:* Spring Boot 4 dùng Jackson 3 còn `jjwt-jackson` 0.12.6 dùng Jackson 2 — cần chạy thử sớm; nếu xung đột thì chuyển sang Nimbus.
- **Test:** `org.testcontainers:mysql` + `org.testcontainers:junit-jupiter` (hoặc `spring-boot-testcontainers`) — bắt buộc theo Quy tắc 10 / ADR-06 cho integration test Phase 1.
- **`spring-boot-starter-actuator`** — vì `/actuator/health` nằm trong danh sách public route.
- Các phase sau: springdoc-openapi, ShedLock, websocket, mail, thymeleaf.

---

## 6. Checklist Hoàn Thành Phase 1 (Definition of Done)

Trước khi chuyển sang Phase 2, Phase 1 cần pass toàn bộ các kiểm thử sau:

- [ ] Flyway `V1` & `V2` chạy sạch trên MySQL 8, seed đủ 5 roles & 28 permissions, tạo `SUPER_ADMIN` từ env.
- [ ] Đăng ký thành công → mật khẩu lưu dạng BCrypt, mặc định role `GUEST`, đăng ký trùng email trả `409`.
- [ ] Đăng nhập đúng → trả Access + Refresh Token; sai 5 lần liên tiếp → bị khoá tạm 15 phút (`423`).
- [ ] Gọi `/api/auth/refresh` → nhận cặp token mới, token cũ bị `revoked = true`.
- [ ] **Test Reuse Detection:** Gửi lại Refresh Token cũ đã revoked → nhận `401 TOKEN_REUSE_DETECTED` và Refresh Token mới trong cùng family cũng bị thu hồi luôn.
- [ ] Gọi `/api/auth/logout-all` hoặc bị Admin khoá tài khoản → Access Token cũ (dù chưa hết 15 phút) bị từ chối ngay (`401`) nhờ cơ chế `token_version`.
- [ ] **Test RBAC:**
  - `GUEST` gọi `GET /api/users` → `403 INSUFFICIENT_PERMISSION`.
  - `ADMIN` gọi `GET /api/users` → `200 OK`, nhưng gọi `PUT /api/users/{id}/roles` → `403`.
  - `SUPER_ADMIN` gọi `PUT /api/users/{id}/roles` → `200 OK`, và không thể tự gỡ quyền `SUPER_ADMIN` của chính mình.
- [ ] Có Unit Test cho `JwtService`, `AuthService` và Integration/Security Test cho `AuthController` & `UserController`.
