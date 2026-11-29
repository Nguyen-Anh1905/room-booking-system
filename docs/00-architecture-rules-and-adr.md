# 🏛️ Quy Tắc Kiến Trúc & Chống Lỗi Production — Hotel Room Booking System

> **Mục đích:** Đây là bộ **quy tắc kiến trúc bắt buộc (Engineering Guardrails)** cho toàn bộ dự án. Mọi code sinh ra (dù do người viết hay AI hỗ trợ) đều **phải tuân thủ tuyệt đối** các quy tắc bên dưới để tránh các lỗi ngầm ở môi trường Production và đảm bảo chất lượng dự án ở mức kỹ sư Backend thực thụ.

---

## Phần 1: 10 Quy Tắc Kiến Trúc Bắt Buộc (Non-Negotiable Rules)

### Quy tắc 1 — Kiến trúc Modular Monolith (Cấm "trộn bừa" Repository)
- **MUST:** Tổ chức code theo **Domain Module** (feature-first), không gom chung toàn bộ hệ thống vào 1 thư mục `entity/` hay `service/` phẳng:
  ```text
  com.room_booking_system.demo
  ├── common/         # BaseEntity, Clock config, ErrorResponse, GlobalExceptionHandler, Audit/Trace
  ├── auth/           # Phase 1: Security, JWT, RefreshToken, RBAC, User/Role management
  ├── inventory/      # Phase 2: RoomType, Room, Amenity, CancellationPolicy, Housekeeping
  ├── booking/        # Phase 3: Booking Core, Availability Engine, Overbooking Lock, Expiry
  ├── payment/        # Phase 4: Payment Gateway, Webhook HMAC, Idempotency, Refund Engine
  ├── frontdesk/      # Phase 5: Check-in, Room Move, BookingCharge, Check-out, Night Audit
  └── notification/   # Phase 6: Async Email (Thymeleaf), WebSocket STOMP
  ```
- **MUST NOT:** Module A **tuyệt đối không** inject trực tiếp `Repository` của Module B (ví dụ `BookingService` không được gọi `RoomRepository` trực tiếp).
- **MUST:** Giao tiếp giữa các module đi qua **Service Interface công khai** của module đó (đồng bộ) hoặc **Spring Domain Event** (bất đồng bộ).
- **MUST:** Khi module A cần khoá/đọc dữ liệu thuộc module B (VD: `booking` cần `SELECT ... FOR UPDATE` dòng `RoomType` của `inventory`), module B phải mở method công khai (VD: `InventoryService.lockRoomType(id)` với `@Transactional(propagation = MANDATORY)`). Entity của module A tham chiếu module B bằng **ID** (`roomTypeId`), không dùng quan hệ JPA xuyên module.

---

### Quy tắc 2 — Transaction Boundary Ngắn Nhất Có Thể (Chống cạn Connection Pool)
- **MUST NOT:** Tuyệt đối **không** đặt HTTP call (Payment Gateway), SMTP Email, File I/O, hoặc `Thread.sleep()` bên trong method có `@Transactional`.
  - *Lý do:* HikariCP mặc định chỉ có ~10 DB connections. Giữ DB connection trong lúc chờ mạng 2–5 giây sẽ làm treo toàn bộ hệ thống khi có tải đồng thời.
- **MUST:** Tách rõ luồng:
  1. Mở transaction ngắn (chỉ đọc/ghi DB, vài ms) → commit.
  2. Gọi I/O bên ngoài (nếu có) hoặc phát `ApplicationEvent` để xử lý ở `@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)` + `@Async`.
  3. Mở transaction mới để cập nhật kết quả sau khi I/O hoàn tất.
- **MUST:** Các hàm chỉ đọc bắt buộc gắn `@Transactional(readOnly = true)` để Hibernate bỏ qua dirty-checking và tối ưu hiệu năng.

---

### Quy tắc 3 — Concurrency & Khóa DB Chuẩn Xác (Chống Double-Booking & Deadlock)
- **MUST NOT:** Không dùng `SELECT ... FOR UPDATE` trên bảng `bookings` để chặn trùng lịch khi chưa có bản ghi (dễ bị Phantom Read hoặc Gap-Lock Deadlock trong MySQL InnoDB).
- **MUST:** Áp dụng đúng chiến lược khoá theo từng nghiệp vụ:
  - **Đặt phòng (chống Overbooking):** Khoá dòng cha `RoomType` (`SELECT ... FROM room_types WHERE id = :id FOR UPDATE`), sau đó tính `maxOccupiedOnAnyNight` trên tập booking giao nhau trước khi `INSERT`.
  - **Gán phòng lúc Check-in:** Khoá dòng `Room` (`SELECT ... FROM rooms WHERE id = :roomId FOR UPDATE`) để ngăn 2 lễ tân gán cùng 1 phòng vật lý cho 2 khách.
  - **Đổi phòng (Room Move — khoá >= 2 dòng):** Bắt buộc áp dụng **Canonical Lock Ordering** — luôn khoá theo thứ tự `id` tăng dần (`min(oldId, newId)` trước, `max(oldId, newId)` sau) để **triệt tiêu hoàn toàn Deadlock**.
  - **Webhook vs Expiry Job:** Cả hai phải khoá cùng 1 dòng `Booking` (`FOR UPDATE`) trước khi đọc và chuyển trạng thái.
- **MUST:** Thứ tự khoá toàn cục (Global Lock Order) khi một transaction cần nhiều loại khoá: **`RoomType` → `Room` (id tăng dần) → `Booking`**. Cấm khoá ngược thứ tự này (VD: webhook Case B đã khoá `Booking` mà cần kiểm tra quỹ phòng phải nhả/khởi tạo lại transaction theo đúng thứ tự, hoặc khoá `RoomType` trước ngay từ đầu).

---

### Quy tắc 4 — State Machine Khép Kín & Bất Biến Dữ Liệu (Data Integrity)
- **MUST NOT:** Không được `booking.setStatus(...)` tuỳ tiện từ bên ngoài Service/Entity.
- **MUST:** Mọi chuyển trạng thái của `Booking` và `Payment` phải đi qua phương thức kiểm tra hợp lệ theo State Machine (sai luồng → ném `InvalidStateTransitionException` — HTTP `400`).
- **MUST:** Tại thời điểm tạo `Booking`, bắt buộc **snapshot** `pricePerNightSnapshot` và `cancellationPolicySnapshot` — việc Admin đổi giá hoặc đổi chính sách sau đó **không được phép** làm thay đổi đơn đã đặt.
- **MUST:** Tách bạch hoàn toàn `Room.operationalStatus` (`ACTIVE`/`MAINTENANCE`/`INACTIVE`) với `Room.housekeepingStatus` (`CLEAN`/`DIRTY`/`INSPECTING`). Việc huỷ booking **không bao giờ** được ghi đè `Room.operationalStatus` hay `housekeepingStatus`.

---

### Quy tắc 5 — Bảo Mật Thực Chiến (Chống Lỗ Hổng Thường Gặp)
- **MUST:** Access Token ngắn hạn (15 phút) chứa tối thiểu claims (`sub`, `email`, `tv` = `tokenVersion`, `jti`, `iat`, `exp`). **Tuyệt đối không** nhồi `roles`/`permissions` (28 permissions) vào JWT — authorities luôn được load từ DB/cache theo `userId` để token không phình to và không lệch quyền.
- **MUST:** Cơ chế `token_version` trong DB (hoặc cache evict ngay khi đổi quyền/khoá/logout-all) để **vô hiệu hoá ngay lập tức Access Token cũ**, không để "15 phút bất tử".
- **MUST:** Refresh Token lưu dưới dạng **hash SHA-256** (không lưu plain-text), áp dụng **Token Rotation + Reuse Detection** kèm **Grace Period 5–10 giây** cho `replaced_by_hash` để tránh đá văng oan user khi trình duyệt bắn nhiều API song song lúc Access Token vừa hết hạn.
- **MUST:** Chống **Privilege Escalation** (`POST /api/auth/register` không nhận field `role`), chống **User Enumeration** (sai email hay sai mật khẩu đều trả cùng 1 lỗi `401 INVALID_CREDENTIALS`), và chống **IDOR** (kiểm tra quyền sở hữu tài nguyên với mọi thao tác của `GUEST`).
- **MUST:** Không bao giờ hard-code mật khẩu Admin hoặc `JWT_SECRET` trong code hay file Flyway SQL commit lên Git (phải nạp qua biến môi trường).

---

### Quy tắc 6 — Hiệu Năng JPA / Hibernate (Chống N+1 Query & Entity Leak)
- **MUST NOT:** Tuyệt đối không trả trực tiếp JPA `@Entity` ra Controller (tránh lộ field nhạy cảm như `passwordHash`, tránh vòng lặp JSON và `LazyInitializationException`). Luôn map sang Java 21 `record` DTO.
- **MUST:** Mặc định mọi quan hệ `@ManyToOne`, `@OneToMany`, `@ManyToMany` dùng `FetchType.LAZY` (kể cả `@ManyToOne`, vì mặc định của JPA là `EAGER` rất dễ sinh query thừa!).
- **MUST:** Khi load `User -> Roles -> Permissions` trong `JwtAuthenticationFilter` (chạy trên mọi request), bắt buộc dùng **`JOIN FETCH`** (1 query duy nhất) hoặc cache kết hợp evict khi có thay đổi — cấm để xảy ra N+1 Query.
- **MUST:** Đặt `spring.jpa.open-in-view=false` trong `application.properties` để phát hiện sớm mọi lỗi lazy-loading ngoài transaction ngay từ lúc dev.

---

### Quy tắc 7 — Thời Gian & Tiền Tệ Tuyệt Đối Chính Xác (Chống Bug Timezone & Sai Số)
- **MUST NOT:** Cấm dùng `float` / `double` cho mọi phép tính tiền, thuế, hoàn tiền. Cấm gọi tĩnh `LocalDate.now()` / `LocalDateTime.now()` rải rác trong business logic.
- **MUST:** Dùng `BigDecimal` với `RoundingMode.HALF_UP` và đơn vị tiền tệ rõ ràng (`VND`).
- **MUST:** Inject **`java.time.Clock`** bean vào các Service và định nghĩa 1 cấu hình chuẩn `app.hotel.zone-id=Asia/Ho_Chi_Minh`:
  - Mọi timestamp sự kiện (`createdAt`, `expiresAt`, `revokedAt`, `processedAt`) lưu dạng **`Instant` (UTC)** trong DB.
  - Mọi nghiệp vụ ngày ở (`checkInDate`, `checkOutDate`, mốc `14:00` check-in / `12:00` check-out, tính mốc hoàn tiền theo giờ) chuyển đổi rõ ràng qua `HotelZoneId`.
  - *Lợi ích kép:* Tránh 100% lỗi lệch ngày khi deploy Docker (UTC) và giúp Unit Test giả lập thời gian (hết hạn 15 phút, mốc 72 giờ hoàn tiền, Night Audit 02:00) cực kỳ chính xác.

---

### Quy tắc 8 — Idempotency, Scheduled Jobs & Scale Ngang
- **MUST:** Mọi Webhook thanh toán phải xác thực chữ ký `HMAC-SHA256` trước khi parse nghiệp vụ và phải **Idempotent** (gửi trùng 1 webhook N lần cho cùng 1 kết quả, không trừ tiền / không gửi email / không hoàn tiền lặp).
- **MUST:** Mọi `@Scheduled` job (`expirePendingBookings`, `sendCheckInReminder`, `nightAuditMarkNoShow`, `cleanupExpiredRefreshTokens`) khi hướng tới chạy nhiều instance phải được bảo vệ bằng **ShedLock** (DB hoặc Redis) để chỉ đúng 1 node thực thi tại mỗi thời điểm.
- **MUST:** Scheduled job phải xử lý theo batch và bắt lỗi theo từng bản ghi (1 booking lỗi không được làm sập cả vòng lặp của 99 booking còn lại).

---

### Quy tắc 9 — Chuẩn Hoá API, Error Handling & Observability
- **MUST:** Mọi lỗi (kể cả `401` từ Spring Security Filter, `403` Access Denied, `400` Validation Error) đều trả về đúng 1 cấu trúc `ErrorResponse` thống nhất có `timestamp`, `status`, `errorCode`, `message`, `path`, `traceId`.
- **MUST:** Gắn `traceId` (MDC Filter) cho mỗi HTTP request để truy vết xuyên suốt log và response lỗi.
- **MUST NOT:** Không bao giờ log mật khẩu, Access Token, Refresh Token, số CCCD đầy đủ hay `JWT_SECRET`.

---

### Quy tắc 10 — Kiểm Thử Chứng Minh Kiến Trúc (Verification Rules)
- **MUST:** Không dừng ở test happy path CRUD. Mỗi cơ chế kiến trúc quan trọng phải có test chứng minh nó thực sự hoạt động:
  - **Phase 1 (Security):** Test Brute-force Lockout (5 lần sai), Test Refresh Rotation + Reuse Detection, Test Grace Period khi refresh song song, Test `token_version` revoke ngay Access Token cũ, Test RBAC `401`/`403` trên từng Role.
  - **Phase 3 (Concurrency):** Integration test đa luồng (`ExecutorService` + `CountDownLatch` + **Testcontainers MySQL 8**) bắn >= 20 request đồng thời đặt phòng cuối cùng → khẳng định chỉ đúng 1 booking thành công, không overbooking.
  - **Phase 4 (Payment):** Test Webhook trùng lặp (idempotency), test sai chữ ký HMAC, test Race Condition Webhook đến sau khi Expiry Job đã chạy.
  - **Phase 5 (Front Desk):** Test Deadlock Prevention khi 2 thread Room Move đảo chiều nhau, test chặn Check-out khi `remainingBalance > 0`.

---

## Phần 2: Architecture Decision Records (ADR — Dùng Để Trả Lời Phỏng Vấn)

| ID | Quyết định | Lý do chọn | Trade-off & Cách nâng cấp khi scale |
|---|---|---|---|
| **ADR-01** | **Modular Monolith** thay vì Microservices | Phù hợp team 1 người, giữ được ACID transaction cho booking/check-in, dễ debug & deploy | Chấp nhận deploy chung 1 artifact. Khi traffic lớn, có thể tách riêng `payment` và `notification` thành service độc lập nhờ ranh giới module đã tách sẵn |
| **ADR-02** | Đặt theo **`RoomType`**, gán **`Room`** lúc Check-in | Đúng 100% thực tế khách sạn; tách được trạng thái dọn phòng/bảo trì khỏi lịch đặt tương lai; linh hoạt đổi phòng sự cố | Thêm 1 bảng `room_types` và bước gán phòng khi check-in. Nếu sau này khách muốn chọn đích danh số phòng (VIP), thêm cột `preferredRoomId` |
| **ADR-03** | **Pessimistic Lock (`FOR UPDATE`) trên `RoomType`** thay vì Optimistic Lock (`@Version`) | Dưới contention cao (flash sale / mùa cao điểm), Optimistic Lock gây retry storm hàng loạt; Pessimistic Lock tuần tự hoá dứt điểm ở DB | Giữ lock ngắn trong transaction đặt phòng (vài ms). Khi scale multi-DB / rất nhiều traffic, chuyển sang **Redis Distributed Lock** hoặc **Inventory Table theo từng ngày (`room_type_daily_inventory`)** |
| **ADR-04** | **JWT + `token_version` + DB Refresh Token Rotation** (chưa bắt buộc Redis ở Phase 1) | Vừa thu hồi được Access Token ngay lập tức (khi khoá user/đổi quyền/logout-all), vừa giữ stack Phase 1 gọn nhẹ | Tốn 1 query nhẹ (hoặc cache Caffeine) mỗi request. Khi scale nhiều instance, chỉ cần thay lớp cache in-memory bằng **Redis** mà không đổi nghiệp vụ **Trade-off Reuse Detection:** chỉ thu hồi `token_family` bị lộ (không tăng `tokenVersion` toàn cục để không đá văng thiết bị khác), nên Access Token của family đó vẫn sống tối đa 15 phút; nếu cần diệt tức thì, thêm claim `fid` (= `tokenFamily`) vào JWT và kiểm tra family còn hiệu lực. |
| **ADR-05** | **`@TransactionalEventListener(AFTER_COMMIT)` + `@Async`** cho Email/WebSocket | Không làm chậm API, không giữ DB connection pool khi gửi SMTP, không gửi email ảo khi rollback | Nếu JVM crash đúng khoảnh khắc sau commit trước khi gửi email xong thì có thể mất event. Nâng cấp lên **Transactional Outbox Pattern** khi yêu cầu độ tin cậy tuyệt đối |
| **ADR-06** | **Flyway + Testcontainers (MySQL thật)** thay vì `ddl-auto=update` + H2 | H2 không mô phỏng đúng locking, index và cú pháp MySQL 8; `ddl-auto=update` nguy hiểm ở production | Chạy integration test chậm hơn H2 vài giây nhưng đảm bảo test khớp 100% hành vi MySQL production |
