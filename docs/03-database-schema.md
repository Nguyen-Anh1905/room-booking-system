# 🗄️ Database Schema — Hotel Room Booking System (MySQL 8)

> **Trạng thái:** Trước đây chỉ có DDL chi tiết cho các bảng Phase 1 (trong [02-security-rbac-spec.md](02-security-rbac-spec.md)). File này là **nguồn tham chiếu duy nhất cho toàn bộ bảng DB** (Phase 1 → 6), được viết theo các quy tắc trong [00-architecture-rules-and-adr.md](00-architecture-rules-and-adr.md) và nghiệp vụ trong [01-hotel-business-requirements.md](01-hotel-business-requirements.md). Khi có khác biệt, cập nhật file này cùng lúc với migration.

## 0. Quy ước chung

| Hạng mục | Quy ước |
|---|---|
| Engine / charset | InnoDB, `utf8mb4` (`utf8mb4_0900_ai_ci`) |
| Khoá chính | `BIGINT AUTO_INCREMENT` |
| Thời điểm sự kiện (`*_at`) | `DATETIME(6)` lưu **UTC** ↔ `Instant` (Quy tắc 7) |
| Ngày ở (`check_in_date`, `check_out_date`) | `DATE`, hiểu theo `Asia/Ho_Chi_Minh` |
| Tiền tệ | `DECIMAL(15,0)` đơn vị VND (không dùng float/double); % lưu `INT` |
| Enum | `VARCHAR` + `CHECK` (dễ thêm giá trị bằng migration, không dùng `ENUM` của MySQL) |
| Quan hệ xuyên module | FK ở mức DB để bảo toàn dữ liệu; tầng JPA chỉ lưu ID (Quy tắc 1) |
| Cấm | `ddl-auto=update`; mọi thay đổi schema qua Flyway |

**Thứ tự migration (Flyway):**

| File | Module | Nội dung |
|---|---|---|
| `V1__create_security_tables.sql` | auth | `users`, `roles`, `permissions`, `user_roles`, `role_permissions`, `refresh_tokens` |
| `V2__seed_rbac_data.sql` | auth | 5 roles, 28 permissions, mapping |
| `V3__create_inventory_tables.sql` | inventory | `cancellation_policies`, `room_types`, `amenities`, `room_type_amenities`, `rooms` (+ seed 3 chính sách huỷ) |
| `V4__create_booking_tables.sql` | booking / frontdesk | `bookings`, `booking_charges` |
| `V5__create_payment_tables.sql` | payment | `payments` |
| `V6__create_notification_and_shedlock.sql` | notification / common | `notification_logs`, `shedlock` |

## 1. Sơ đồ quan hệ (ERD)

```mermaid
erDiagram
    users ||--o{ user_roles : has
    roles ||--o{ user_roles : has
    roles ||--o{ role_permissions : has
    permissions ||--o{ role_permissions : has
    users ||--o{ refresh_tokens : owns
    cancellation_policies ||--o{ room_types : applies
    room_types ||--o{ rooms : contains
    room_types ||--o{ room_type_amenities : has
    amenities ||--o{ room_type_amenities : has
    room_types ||--o{ bookings : booked_as
    rooms |o--o{ bookings : assigned_to
    users |o--o{ bookings : customer
    users ||--o{ bookings : created_by
    bookings ||--o{ booking_charges : incurs
    bookings ||--o{ payments : paid_by
    bookings ||--o{ notification_logs : notifies
    users ||--o{ booking_charges : recorded_by
```

---

## 2. Module `auth` (Phase 1)

### 2.1 `users`
| Cột | Kiểu | Null | Mặc định | Mô tả |
|---|---|:---:|---|---|
| `id` | BIGINT PK | ✗ | auto | |
| `email` | VARCHAR(150) UNIQUE | ✗ | | Chuẩn hoá `trim().toLowerCase()` |
| `password_hash` | VARCHAR(255) | ✗ | | BCrypt strength 12 |
| `full_name` | VARCHAR(120) | ✗ | | |
| `phone` | VARCHAR(20) | ✓ | | |
| `status` | VARCHAR(20) | ✗ | `ACTIVE` | `ACTIVE`, `LOCKED`, `DISABLED` |
| `failed_login_attempts` | INT | ✗ | `0` | Reset khi login đúng / hết khoá |
| `locked_until` | DATETIME(6) | ✓ | | Khoá tạm 15 phút sau 5 lần sai |
| `token_version` | INT | ✗ | `0` | Tăng khi logout-all, đổi mật khẩu, khoá, đổi role |
| `created_at` / `updated_at` | DATETIME(6) | ✗ | `CURRENT_TIMESTAMP(6)` | `updated_at` tự cập nhật |

Index: `idx_users_status(status)`.

### 2.2 `roles`
| Cột | Kiểu | Null | Mô tả |
|---|---|:---:|---|
| `id` | BIGINT PK | ✗ | |
| `code` | VARCHAR(50) UNIQUE | ✗ | `GUEST`, `HOUSEKEEPING`, `RECEPTIONIST`, `ADMIN`, `SUPER_ADMIN` |
| `name` | VARCHAR(100) | ✗ | Tên hiển thị |
| `description` | VARCHAR(255) | ✓ | |

### 2.3 `permissions`
| Cột | Kiểu | Null | Mô tả |
|---|---|:---:|---|
| `id` | BIGINT PK | ✗ | |
| `code` | VARCHAR(80) UNIQUE | ✗ | VD `CHECKIN_MANAGE` (28 permission, xem bảng ma trận ở doc 02) |
| `module` | VARCHAR(50) | ✗ | `ROOM`, `BOOKING`, `FRONT_DESK`, `PAYMENT`, `POLICY`, `USER` |
| `description` | VARCHAR(255) | ✓ | |

### 2.4 `user_roles`
PK `(user_id, role_id)`; `assigned_at DATETIME(6) DEFAULT CURRENT_TIMESTAMP(6)`.
FK `user_id → users(id) ON DELETE CASCADE`, `role_id → roles(id) ON DELETE RESTRICT`.

### 2.5 `role_permissions`
PK `(role_id, permission_id)`. FK `role_id → roles(id) ON DELETE CASCADE`, `permission_id → permissions(id) ON DELETE CASCADE`.

### 2.6 `refresh_tokens`
| Cột | Kiểu | Null | Mô tả |
|---|---|:---:|---|
| `id` | BIGINT PK | ✗ | |
| `user_id` | BIGINT FK → `users(id)` CASCADE | ✗ | |
| `token_hash` | VARCHAR(64) UNIQUE | ✗ | SHA-256 hex, **không** lưu plain-text |
| `token_family` | VARCHAR(36) | ✗ | UUID nhóm token xoay vòng từ 1 lần login |
| `expires_at` | DATETIME(6) | ✗ | 7 ngày |
| `revoked` | BOOLEAN | ✗ | Mặc định `FALSE` |
| `revoked_at` | DATETIME(6) | ✓ | |
| `replaced_by_hash` | VARCHAR(64) | ✓ | Có giá trị ⇒ token đã được xoay vòng (dùng cho Grace Period / Reuse Detection) |
| `ip_address` | VARCHAR(45) | ✓ | IPv6 tối đa 45 ký tự |
| `user_agent` | VARCHAR(255) | ✓ | |
| `created_at` | DATETIME(6) | ✗ | |

Index: `idx_refresh_tokens_user(user_id)`, `idx_refresh_tokens_family(token_family)`, `idx_refresh_tokens_expires(expires_at)` (phục vụ job dọn token hết hạn).

> DDL đầy đủ của 6 bảng trên: xem [02-security-rbac-spec.md §3.1](02-security-rbac-spec.md).

---

## 3. Module `inventory` (Phase 2) — `V3__create_inventory_tables.sql`

```sql
CREATE TABLE cancellation_policies (
    id                         BIGINT AUTO_INCREMENT PRIMARY KEY,
    code                       VARCHAR(30)  NOT NULL UNIQUE,   -- FLEXIBLE, MODERATE, NON_REFUNDABLE
    name                       VARCHAR(100) NOT NULL,
    full_refund_hours_before   INT NOT NULL,                   -- >= X giờ trước check-in: hoàn 100%
    partial_refund_hours_before INT NULL,                      -- >= X giờ: hoàn partial_refund_percent
    partial_refund_percent     INT NULL,
    late_partial_hours_before  INT NULL,                       -- >= X giờ: hoàn late_partial_percent
    late_partial_percent       INT NULL,
    created_at                 DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
    updated_at                 DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6) ON UPDATE CURRENT_TIMESTAMP(6),
    CONSTRAINT ck_cp_percent CHECK (
        (partial_refund_percent IS NULL OR partial_refund_percent BETWEEN 0 AND 100) AND
        (late_partial_percent   IS NULL OR late_partial_percent   BETWEEN 0 AND 100))
);

CREATE TABLE room_types (
    id                   BIGINT AUTO_INCREMENT PRIMARY KEY,
    code                 VARCHAR(30)  NOT NULL UNIQUE,          -- STD_TWIN, DLX_KING, SUITE
    name                 VARCHAR(120) NOT NULL,
    description          TEXT NULL,
    max_adults           INT NOT NULL,
    max_children         INT NOT NULL DEFAULT 0,
    base_price_per_night DECIMAL(15,0) NOT NULL,                -- VND
    size_sqm             INT NULL,
    bed_type             VARCHAR(10) NOT NULL,                  -- SINGLE, TWIN, QUEEN, KING
    cancellation_policy_id BIGINT NOT NULL,
    thumbnail_url        VARCHAR(500) NULL,
    active               BOOLEAN NOT NULL DEFAULT TRUE,
    created_at           DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
    updated_at           DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6) ON UPDATE CURRENT_TIMESTAMP(6),
    CONSTRAINT fk_room_types_policy FOREIGN KEY (cancellation_policy_id) REFERENCES cancellation_policies(id),
    CONSTRAINT ck_room_types_bed   CHECK (bed_type IN ('SINGLE','TWIN','QUEEN','KING')),
    CONSTRAINT ck_room_types_price CHECK (base_price_per_night > 0),
    CONSTRAINT ck_room_types_cap   CHECK (max_adults >= 1 AND max_children >= 0)
);

CREATE TABLE amenities (
    id          BIGINT AUTO_INCREMENT PRIMARY KEY,
    code        VARCHAR(50)  NOT NULL UNIQUE,                   -- WIFI, AIR_CON, BATHTUB
    name        VARCHAR(100) NOT NULL,
    icon        VARCHAR(100) NULL
);

CREATE TABLE room_type_amenities (
    room_type_id BIGINT NOT NULL,
    amenity_id   BIGINT NOT NULL,
    PRIMARY KEY (room_type_id, amenity_id),
    CONSTRAINT fk_rta_room_type FOREIGN KEY (room_type_id) REFERENCES room_types(id) ON DELETE CASCADE,
    CONSTRAINT fk_rta_amenity   FOREIGN KEY (amenity_id)   REFERENCES amenities(id)  ON DELETE CASCADE
);

CREATE TABLE rooms (
    id                  BIGINT AUTO_INCREMENT PRIMARY KEY,
    room_number         VARCHAR(10) NOT NULL UNIQUE,            -- "201", "305"
    floor               INT NOT NULL,
    room_type_id        BIGINT NOT NULL,
    operational_status  VARCHAR(15) NOT NULL DEFAULT 'ACTIVE',  -- ACTIVE, MAINTENANCE, INACTIVE
    housekeeping_status VARCHAR(15) NOT NULL DEFAULT 'CLEAN',   -- CLEAN, DIRTY, INSPECTING
    notes               VARCHAR(500) NULL,
    created_at          DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
    updated_at          DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6) ON UPDATE CURRENT_TIMESTAMP(6),
    CONSTRAINT fk_rooms_room_type FOREIGN KEY (room_type_id) REFERENCES room_types(id),
    CONSTRAINT ck_rooms_operational  CHECK (operational_status  IN ('ACTIVE','MAINTENANCE','INACTIVE')),
    CONSTRAINT ck_rooms_housekeeping CHECK (housekeeping_status IN ('CLEAN','DIRTY','INSPECTING')),
    INDEX idx_rooms_type_status (room_type_id, operational_status),
    INDEX idx_rooms_housekeeping (housekeeping_status)
);
```

**Ghi chú**
- `operational_status` và `housekeeping_status` độc lập tuyệt đối; huỷ booking **không** được ghi đè hai cột này (Quy tắc 4).
- Seed `cancellation_policies` trong V3: `FLEXIBLE` (100% nếu ≥ 72h, 50% nếu ≥ 24h), `MODERATE` (100% ≥ 168h, 70% ≥ 72h, 50% ≥ 24h), `NON_REFUNDABLE` (0%).
- Dòng `room_types` là đối tượng bị `SELECT ... FOR UPDATE` khi đặt phòng (ADR-03) — luôn truy cập qua `InventoryService`.

---

## 4. Module `booking` & `frontdesk` (Phase 3, 5) — `V4__create_booking_tables.sql`

```sql
CREATE TABLE bookings (
    id                          BIGINT AUTO_INCREMENT PRIMARY KEY,
    booking_code                VARCHAR(25) NOT NULL UNIQUE,        -- BK-YYYYMMDD-XXXXXX
    source                      VARCHAR(10) NOT NULL,               -- ONLINE, WALK_IN, PHONE
    user_id                     BIGINT NULL,                        -- NULL nếu walk-in không có tài khoản
    created_by                  BIGINT NOT NULL,                    -- guest tự đặt hoặc lễ tân đặt hộ
    room_type_id                BIGINT NOT NULL,
    assigned_room_id            BIGINT NULL,                        -- gán lúc check-in
    check_in_date               DATE NOT NULL,
    check_out_date              DATE NOT NULL,
    number_of_nights            INT NOT NULL,                       -- 1..30
    adults_count                INT NOT NULL,
    children_count              INT NOT NULL DEFAULT 0,
    guest_full_name             VARCHAR(120) NOT NULL,
    guest_email                 VARCHAR(150) NULL,
    guest_phone                 VARCHAR(20)  NULL,
    guest_id_document_type      VARCHAR(10)  NULL,                  -- CCCD, PASSPORT (điền khi check-in)
    guest_id_document_number    VARCHAR(30)  NULL,                  -- PII: không log đầy đủ
    price_per_night_snapshot    DECIMAL(15,0) NOT NULL,
    room_subtotal               DECIMAL(15,0) NOT NULL,
    tax_amount                  DECIMAL(15,0) NOT NULL,
    incidental_charges_total    DECIMAL(15,0) NOT NULL DEFAULT 0,
    total_amount                DECIMAL(15,0) NOT NULL,
    paid_amount                 DECIMAL(15,0) NOT NULL DEFAULT 0,
    cancellation_policy_snapshot JSON NOT NULL,
    status                      VARCHAR(20) NOT NULL,               -- xem state machine
    expires_at                  DATETIME(6) NULL,                   -- hạn thanh toán (UTC)
    actual_check_in_time        DATETIME(6) NULL,
    actual_check_out_time       DATETIME(6) NULL,
    special_requests            VARCHAR(500) NULL,
    cancellation_reason         VARCHAR(500) NULL,
    cancelled_at                DATETIME(6) NULL,
    payment_retry_count         INT NOT NULL DEFAULT 0,             -- tối đa 3
    created_at                  DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
    updated_at                  DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6) ON UPDATE CURRENT_TIMESTAMP(6),
    CONSTRAINT fk_bookings_user      FOREIGN KEY (user_id)          REFERENCES users(id),
    CONSTRAINT fk_bookings_creator   FOREIGN KEY (created_by)       REFERENCES users(id),
    CONSTRAINT fk_bookings_room_type FOREIGN KEY (room_type_id)     REFERENCES room_types(id),
    CONSTRAINT fk_bookings_room      FOREIGN KEY (assigned_room_id) REFERENCES rooms(id),
    CONSTRAINT ck_bookings_source CHECK (source IN ('ONLINE','WALK_IN','PHONE')),
    CONSTRAINT ck_bookings_status CHECK (status IN
        ('PENDING_PAYMENT','CONFIRMED','CHECKED_IN','COMPLETED','CANCELLED','EXPIRED','FAILED','NO_SHOW')),
    CONSTRAINT ck_bookings_dates  CHECK (check_out_date > check_in_date AND number_of_nights BETWEEN 1 AND 30),
    CONSTRAINT ck_bookings_guests CHECK (adults_count >= 1 AND children_count >= 0),
    CONSTRAINT ck_bookings_money  CHECK (paid_amount >= 0 AND total_amount >= 0 AND incidental_charges_total >= 0),
    CONSTRAINT ck_bookings_retry  CHECK (payment_retry_count BETWEEN 0 AND 3),
    -- availability: lọc theo hạng phòng + trạng thái + khoảng ngày giao nhau
    INDEX idx_bookings_availability (room_type_id, status, check_in_date, check_out_date),
    INDEX idx_bookings_user (user_id, created_at),
    INDEX idx_bookings_status_expires (status, expires_at),         -- job expirePendingBookings
    INDEX idx_bookings_checkin_status (check_in_date, status),      -- Night Audit, reminder
    INDEX idx_bookings_assigned_room (assigned_room_id, status),    -- kiểm tra phòng đang có khách
    INDEX idx_bookings_guest_phone (guest_phone)
);

CREATE TABLE booking_charges (
    id            BIGINT AUTO_INCREMENT PRIMARY KEY,
    booking_id    BIGINT NOT NULL,
    charge_type   VARCHAR(20) NOT NULL,   -- EARLY_CHECK_IN, LATE_CHECK_OUT, MINIBAR, LAUNDRY, EXTRA_BED, DAMAGE, OTHER
    description   VARCHAR(255) NULL,
    amount        DECIMAL(15,0) NOT NULL, -- đã gồm thuế
    recorded_by   BIGINT NOT NULL,
    created_at    DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
    CONSTRAINT fk_charges_booking  FOREIGN KEY (booking_id)  REFERENCES bookings(id),
    CONSTRAINT fk_charges_user     FOREIGN KEY (recorded_by) REFERENCES users(id),
    CONSTRAINT ck_charges_amount   CHECK (amount > 0),
    CONSTRAINT ck_charges_type     CHECK (charge_type IN
        ('EARLY_CHECK_IN','LATE_CHECK_OUT','MINIBAR','LAUNDRY','EXTRA_BED','DAMAGE','OTHER')),
    INDEX idx_charges_booking (booking_id)
);
```

**Ghi chú & bất biến (enforce ở Service/Entity, không chỉ ở DB)**
- `price_per_night_snapshot`, `cancellation_policy_snapshot` bất biến sau khi tạo (Quy tắc 4).
- `room_subtotal = price_per_night_snapshot × number_of_nights`; `tax_amount = 10% × room_subtotal` (HALF_UP, VND); `total_amount = room_subtotal + tax_amount + incidental_charges_total`.
- `remainingBalance = total_amount − paid_amount` phải bằng `0` mới được `COMPLETED`.
- Mọi chuyển `status` đi qua state machine (sai ⇒ `INVALID_BOOKING_STATE_TRANSITION`); không `setStatus` tuỳ tiện.
- Booking chiếm quỹ phòng khi `status IN ('CONFIRMED','CHECKED_IN') OR (status='PENDING_PAYMENT' AND expires_at > :now)`.
- Một phòng chỉ có tối đa 1 booking `CHECKED_IN` tại một thời điểm — bảo đảm bằng `FOR UPDATE` trên `rooms` + re-check (MySQL không hỗ trợ partial unique index). *Tuỳ chọn tăng cường:* cột sinh `active_room_id = IF(status='CHECKED_IN', assigned_room_id, NULL)` + `UNIQUE`.
- Nếu `ALTER` được phép trong tương lai, cân nhắc bảng `room_type_daily_inventory` (ADR-03) khi cần scale.

---

## 5. Module `payment` (Phase 4) — `V5__create_payment_tables.sql`

```sql
CREATE TABLE payments (
    id                     BIGINT AUTO_INCREMENT PRIMARY KEY,
    transaction_id         VARCHAR(40) NOT NULL UNIQUE,          -- TXN-...
    gateway_transaction_id VARCHAR(80) NULL UNIQUE,              -- từ cổng thanh toán
    booking_id             BIGINT NOT NULL,
    payment_purpose        VARCHAR(25) NOT NULL,                 -- ROOM_BOOKING, INCIDENTAL_SETTLEMENT
    payment_method         VARCHAR(15) NOT NULL,                 -- CREDIT_CARD, DEBIT_CARD, BANK_TRANSFER, E_WALLET, CASH, POS_CARD
    amount                 DECIMAL(15,0) NOT NULL,
    currency               CHAR(3) NOT NULL DEFAULT 'VND',
    status                 VARCHAR(20) NOT NULL DEFAULT 'PENDING',
    refund_amount          DECIMAL(15,0) NOT NULL DEFAULT 0,
    refunded_at            DATETIME(6) NULL,
    failure_reason         VARCHAR(100) NULL,
    processed_at           DATETIME(6) NULL,
    webhook_received_at    DATETIME(6) NULL,
    recorded_by            BIGINT NULL,                          -- lễ tân thu tại quầy (CASH/POS_CARD)
    created_at             DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
    updated_at             DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6) ON UPDATE CURRENT_TIMESTAMP(6),
    CONSTRAINT fk_payments_booking  FOREIGN KEY (booking_id)  REFERENCES bookings(id),
    CONSTRAINT fk_payments_user     FOREIGN KEY (recorded_by) REFERENCES users(id),
    CONSTRAINT ck_payments_amount   CHECK (amount > 0 AND refund_amount >= 0 AND refund_amount <= amount),
    CONSTRAINT ck_payments_purpose  CHECK (payment_purpose IN ('ROOM_BOOKING','INCIDENTAL_SETTLEMENT')),
    CONSTRAINT ck_payments_method   CHECK (payment_method IN
        ('CREDIT_CARD','DEBIT_CARD','BANK_TRANSFER','E_WALLET','CASH','POS_CARD')),
    CONSTRAINT ck_payments_status   CHECK (status IN
        ('PENDING','PROCESSING','COMPLETED','FAILED','REFUND_PENDING','REFUNDED','PARTIALLY_REFUNDED')),
    INDEX idx_payments_booking (booking_id, status),
    INDEX idx_payments_status_created (status, created_at)       -- job quét REFUND_PENDING / PROCESSING treo
);
```

**Ghi chú**
- Idempotency webhook dựa trên `status` kết thúc (`COMPLETED`, `FAILED`, `REFUNDED`) sau khi khoá `bookings` (`FOR UPDATE`); `gateway_transaction_id UNIQUE` là lưới an toàn thứ hai.
- Tối đa 1 payment `PROCESSING`/`COMPLETED` cho `ROOM_BOOKING` của mỗi booking — kiểm tra trong Service dưới khoá booking.
- `REFUND_PENDING` là trạng thái trung gian khi hoàn tiền (không gọi Gateway trong transaction — Quy tắc 2).

---

## 6. Module `notification` & `common` (Phase 6) — `V6__create_notification_and_shedlock.sql`

```sql
CREATE TABLE notification_logs (
    id            BIGINT AUTO_INCREMENT PRIMARY KEY,
    booking_id    BIGINT NULL,
    recipient     VARCHAR(150) NOT NULL,
    template_code VARCHAR(50)  NOT NULL,   -- BOOKING_CONFIRMED, BOOKING_EXPIRED, REFUND_ISSUED, CHECKIN_REMINDER_3D, ...
    subject       VARCHAR(200) NULL,
    status        VARCHAR(10)  NOT NULL,   -- SENT, FAILED
    error_message VARCHAR(500) NULL,
    sent_at       DATETIME(6)  NULL,
    created_at    DATETIME(6)  NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
    CONSTRAINT fk_notif_booking FOREIGN KEY (booking_id) REFERENCES bookings(id) ON DELETE SET NULL,
    CONSTRAINT ck_notif_status  CHECK (status IN ('SENT','FAILED')),
    INDEX idx_notif_booking (booking_id),
    INDEX idx_notif_status_created (status, created_at)
);

-- Bảng chuẩn của ShedLock (JDBC) — chỉ chạy 1 node cho mỗi @Scheduled job (Quy tắc 8)
CREATE TABLE shedlock (
    name       VARCHAR(64)  NOT NULL PRIMARY KEY,
    lock_until TIMESTAMP(3) NOT NULL,
    locked_at  TIMESTAMP(3) NOT NULL,
    locked_by  VARCHAR(255) NOT NULL
);
```

> Không lưu nội dung email hay dữ liệu nhạy cảm vào `notification_logs` (Quy tắc 9).

---

## 7. Danh sách bảng tổng hợp

| # | Bảng | Module | Migration | Ghi chú chính |
|---|---|---|---|---|
| 1 | `users` | auth | V1 | `token_version`, lockout |
| 2 | `roles` | auth | V1/V2 | 5 roles |
| 3 | `permissions` | auth | V1/V2 | 28 permissions |
| 4 | `user_roles` | auth | V1 | N-N user–role |
| 5 | `role_permissions` | auth | V1/V2 | N-N role–permission |
| 6 | `refresh_tokens` | auth | V1 | Hash SHA-256, rotation, family |
| 7 | `cancellation_policies` | inventory | V3 | Seed 3 chính sách |
| 8 | `room_types` | inventory | V3 | Đối tượng khoá khi đặt phòng |
| 9 | `amenities` | inventory | V3 | |
| 10 | `room_type_amenities` | inventory | V3 | N-N |
| 11 | `rooms` | inventory | V3 | Tách `operational_status` / `housekeeping_status` |
| 12 | `bookings` | booking | V4 | Snapshot giá & chính sách, state machine |
| 13 | `booking_charges` | frontdesk | V4 | Phụ thu trong kỳ ở |
| 14 | `payments` | payment | V5 | 1 booking – N payment |
| 15 | `notification_logs` | notification | V6 | Log email |
| 16 | `shedlock` | common | V6 | Khoá job đa instance |

## 8. Các điểm cần xác nhận khi viết migration

1. **Độ dài/kiểu cột là đề xuất** (ví dụ `DECIMAL(15,0)`, `VARCHAR(25)` cho `booking_code`); đối chiếu lại với DTO trước khi chốt.
2. Nếu sau này cần giá lẻ (USD), đổi sang `DECIMAL(15,2)` + cột `currency` thực sự đa tiền tệ.
3. `CHECK` constraint yêu cầu MySQL ≥ 8.0.16 (đã thoả với MySQL 8 trong ADR-06).
