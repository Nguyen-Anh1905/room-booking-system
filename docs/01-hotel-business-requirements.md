# 🏨 Tài Liệu Nghiệp Vụ Chuẩn Khách Sạn — Hotel Room Booking System

> **Mục tiêu dự án:** Xây dựng hệ thống Backend quản lý đặt phòng khách sạn chuẩn nghiệp vụ thực tế (PMS/Booking Core) bằng Spring Boot 4 / Java 21, tập trung vào các bài toán kỹ thuật chuyên sâu: **Concurrency Control, State Machine, Async Payment & Webhook Idempotency, Granular RBAC, Event-Driven Async Email và Real-time WebSocket**.

---

## 1. Tổng Quan & Phạm Vi Dự Án

### 1.1 Mô Hình Vận Hành Khách Sạn Thực Tế
Hệ thống áp dụng đúng nguyên tắc của các khách sạn ngoài đời thực (như mô hình của các PMS hiện đại):
- **Khách đặt theo Hạng phòng (`RoomType`)**, không khoá cứng số phòng khi đặt online (ví dụ: đặt *Deluxe King*, *Superior Twin*, *Executive Suite*).
- **Lễ tân gán Phòng vật lý (`Room` — ví dụ `301`, `302`) lúc Check-in** (hoặc gán trước trong ngày check-in). Điều này giải quyết bài toán thực tế: nếu phòng `301` đột ngột hỏng điều hoà, lễ tân chỉ cần chuyển sang phòng `305` cùng hạng mà không làm hỏng booking của khách.
- **Tách bạch hoàn toàn 2 trạng thái của phòng vật lý:**
  - `operationalStatus` (`ACTIVE`, `MAINTENANCE`, `INACTIVE`): quyết định phòng có nằm trong tổng quỹ phòng kinh doanh hay không.
  - `housekeepingStatus` (`CLEAN`, `DIRTY`, `INSPECTING`): phục vụ vận hành buồng phòng & check-in tại quầy hôm nay — **không bao giờ** làm ẩn phòng khỏi tìm kiếm cho các ngày trong tương lai.

### 1.2 Phân Tách Phạm Vi (MVP cho CV vs Future Scope)

| Phạm vi | Tính năng |
|---|---|
| **Phase 1 — Security & RBAC** *(Làm trước)* | JWT Access + Refresh Token Rotation (Reuse Detection), Logout Revocation, Account Lockout, Permission-based RBAC (5 roles), Ownership Check (chống IDOR) |
| **Phase 2 — Hotel Inventory** | Quản lý `RoomType`, `Room`, `Amenity`, `CancellationPolicy`, cập nhật trạng thái buồng phòng (`CLEAN`/`DIRTY`), truy vấn quỹ phòng trống theo khoảng ngày |
| **Phase 3 — Booking & Concurrency** | Đặt phòng online (Soft-lock 15 phút), chống Overbooking bằng `SELECT ... FOR UPDATE` trên `RoomType`, đặt phòng hộ Walk-in tại quầy, Scheduled Expiry Job |
| **Phase 4 — Payment & Refund** | Mock Payment Gateway bất đồng bộ, Webhook HMAC-SHA256 + Idempotency, Retry tối đa 3 lần (`Booking 1-N Payment`), xử lý Race Condition Webhook vs Expiry (Auto-Refund), chính sách hoàn tiền theo mốc giờ |
| **Phase 5 — Front Desk (Check-in / Check-out)** | Check-in gán phòng vật lý (có lock phòng vật lý), nhận thông tin CCCD/Passport, ghi nhận phụ thu (minibar, late check-out...), đổi phòng khi đang ở (Room Move), quyết toán công nợ & Check-out, Night Audit xử lý No-show |
| **Phase 6 — Async Email & Real-time** | Email HTML (Thymeleaf) gửi qua `@TransactionalEventListener(AFTER_COMMIT)` + `@Async`, WebSocket STOMP cập nhật quỹ phòng & trạng thái thanh toán theo user |
| **Phase 7 — Production & Testing** | Flyway Migrations, Concurrency Test đa luồng với Testcontainers (MySQL thật), Global Exception Handling, Swagger/OpenAPI, Docker Compose |
| **Future Scope** *(Ngoài MVP)* | Giá động theo mùa/cuối tuần, đa chi nhánh (Multi-property), voucher/mã giảm giá, đặt phòng đoàn nhiều phòng cùng lúc (Group Booking), đồng bộ OTA (Booking.com/Agoda) |

---

## 2. Đối Tượng Sử Dụng (Actors)

Chi tiết phân quyền từng endpoint và permission xem tại [02-security-rbac-spec.md](file:///c:/Users/anh97/Desktop/room-booking-system/docs/02-security-rbac-spec.md).

| Role | Vai trò trong khách sạn |
|---|---|
| `GUEST` | Khách hàng tự tìm kiếm hạng phòng, đặt phòng, thanh toán online, xem lịch sử và huỷ đơn của mình |
| `HOUSEKEEPING` | Nhân viên buồng phòng: xem danh sách phòng cần dọn (`DIRTY`), cập nhật trạng thái dọn xong (`CLEAN` / `INSPECTING`) |
| `RECEPTIONIST` | Lễ tân tại quầy: xem toàn bộ booking, tạo booking Walk-in hộ khách, thu tiền tại quầy (`CASH`/`POS`), thực hiện Check-in, gán/đổi phòng, thêm phụ thu, Check-out và đánh dấu No-show |
| `ADMIN` | Quản lý khách sạn: quản lý Hạng phòng, Phòng vật lý, Tiện nghi, Chính sách huỷ, khoá/mở tài khoản khách, xem toàn bộ giao dịch & hoàn tiền thủ công |
| `SUPER_ADMIN` | Quản trị hệ thống: quản lý tài khoản nhân sự/Admin và gán Role |

---

## 3. Domain Model Chuẩn Khách Sạn

### 3.1 Sơ Đồ Quan Hệ Chính

```text
User ──< UserRole >── Role ──< RolePermission >── Permission
 │
 ├──< RefreshToken
 │
 └──< Booking (customer, nullable nếu Walk-in không có tài khoản)
        │
        ├──> RoomType ──< RoomTypeAmenity >── Amenity
        │       │
        │       ├──> CancellationPolicy
        │       └──< Room (phòng vật lý: 101, 102...)
        │
        ├──> Room (assignedRoom — gán khi Check-in, nullable trước đó)
        ├──< Payment (1 Booking có thể có nhiều lần thanh toán: tiền phòng, retry, thanh toán phụ thu)
        ├──< BookingCharge (phụ thu phát sinh trong kỳ ở: minibar, giặt ủi, late check-out, đền bù)
        └──< NotificationLog (lịch sử email đã gửi)
```

### 3.2 Các Entity Cốt Lõi

> **Ghi chú:** Các bảng dưới đây là **Logical Domain Model** (mô tả quan hệ nghiệp vụ, dùng kiểu `User`, `RoomType`, `Room`...). Khi implement JPA Entity, quan hệ **xuyên module** được lưu bằng FK ID (`userId`, `roomTypeId`, `assignedRoomId`...) theo Quy tắc 1; chỉ quan hệ trong cùng module mới dùng `@ManyToOne(fetch = LAZY)`.

#### `RoomType` (Hạng phòng — đơn vị bán phòng)
| Field | Type | Mô tả |
|---|---|---|
| `id` | Long | PK |
| `code` | String | Mã hạng phòng unique (VD: `STD_TWIN`, `DLX_KING`, `SUITE`) |
| `name` | String | Tên hiển thị (VD: "Deluxe Hướng Biển") |
| `description` | Text | Mô tả chi tiết |
| `maxAdults` | Integer | Số người lớn tối đa |
| `maxChildren` | Integer | Số trẻ em tối đa |
| `basePricePerNight` | BigDecimal | Giá niêm yết mỗi đêm (VND) |
| `sizeSqm` | Integer | Diện tích ($m^2$) |
| `bedType` | Enum | `SINGLE`, `TWIN`, `QUEEN`, `KING` |
| `cancellationPolicy` | CancellationPolicy | Chính sách huỷ mặc định |
| `thumbnailUrl` | String | Ảnh đại diện |
| `active` | Boolean | Còn kinh doanh hay không |

#### `Room` (Phòng vật lý)
| Field | Type | Mô tả |
|---|---|---|
| `id` | Long | PK |
| `roomNumber` | String | Số phòng unique (VD: `"201"`, `"305"`) |
| `floor` | Integer | Tầng |
| `roomType` | RoomType | FK hạng phòng |
| `operationalStatus` | Enum | `ACTIVE`, `MAINTENANCE`, `INACTIVE` |
| `housekeepingStatus` | Enum | `CLEAN`, `DIRTY`, `INSPECTING` |
| `notes` | String | Ghi chú kỹ thuật/buồng phòng |

#### `CancellationPolicy` (Chính sách huỷ phòng)
| Field | Type | Mô tả |
|---|---|---|
| `id` | Long | PK |
| `code` | String | `FLEXIBLE`, `MODERATE`, `NON_REFUNDABLE` |
| `name` | String | Tên chính sách |
| `fullRefundHoursBefore` | Integer | Số giờ trước check-in được hoàn 100% (VD: `168` = 7 ngày) |
| `partialRefundHoursBefore` | Integer | Số giờ trước check-in được hoàn một phần (VD: `72` = 3 ngày) |
| `partialRefundPercent` | Integer | % hoàn ở mốc một phần (VD: `50` hoặc `70`) |
| `latePartialHoursBefore` | Integer | Mốc cận ngày (VD: `24` = 1 ngày), null nếu không áp dụng |
| `latePartialPercent` | Integer | % hoàn ở mốc cận ngày (VD: `50`) |

#### `Booking` (Đơn đặt phòng)
| Field | Type | Mô tả |
|---|---|---|
| `id` | Long | PK |
| `bookingCode` | String | Unique, format `BK-YYYYMMDD-XXXXXX` |
| `source` | Enum | `ONLINE`, `WALK_IN`, `PHONE` |
| `user` | User | Tài khoản đặt (nullable nếu Walk-in không có tài khoản) |
| `createdBy` | User | Người thao tác tạo đơn (Guest tự tạo hoặc Receptionist tạo hộ) |
| `roomType` | RoomType | Hạng phòng đã đặt (bắt buộc) |
| `assignedRoom` | Room | Phòng vật lý được gán lúc Check-in (nullable cho tới khi gán) |
| `checkInDate` | LocalDate | Ngày nhận phòng dự kiến |
| `checkOutDate` | LocalDate | Ngày trả phòng dự kiến |
| `numberOfNights` | Integer | `checkOutDate - checkInDate` (tối thiểu 1, tối đa 30) |
| `adultsCount` | Integer | Số người lớn |
| `childrenCount` | Integer | Số trẻ em |
| **Thông tin khách lưu trú** | | |
| `guestFullName` | String | Họ tên khách nhận phòng |
| `guestEmail` | String | Email nhận xác nhận |
| `guestPhone` | String | SĐT liên hệ |
| `guestIdDocumentType` | Enum | `CCCD`, `PASSPORT` (điền khi Check-in) |
| `guestIdDocumentNumber` | String | Số CCCD/Hộ chiếu (xác minh khi Check-in) |
| **Snapshot Giá & Chính sách** | | |
| `pricePerNightSnapshot` | BigDecimal | Giá/đêm tại thời điểm đặt (không bị ảnh hưởng khi admin đổi giá sau này) |
| `roomSubtotal` | BigDecimal | `pricePerNightSnapshot * numberOfNights` |
| `taxAmount` | BigDecimal | Thuế VAT + phí dịch vụ (10%) tính trên `roomSubtotal`, làm tròn `HALF_UP` về VND (0 chữ số thập phân). Phụ thu (`BookingCharge.amount`) là **giá đã gồm thuế**, không tính thêm VAT |
| `incidentalChargesTotal` | BigDecimal | Tổng phụ thu phát sinh trong kỳ ở (mặc định `0`) |
| `totalAmount` | BigDecimal | `roomSubtotal + taxAmount + incidentalChargesTotal` |
| `paidAmount` | BigDecimal | Tổng số tiền đã thanh toán thành công |
| `cancellationPolicySnapshot` | JSON/String | Snapshot chính sách huỷ lúc đặt |
| **Trạng thái & Thời gian** | | |
| `status` | Enum | `PENDING_PAYMENT`, `CONFIRMED`, `CHECKED_IN`, `COMPLETED`, `CANCELLED`, `EXPIRED`, `FAILED`, `NO_SHOW` |
| `expiresAt` | Instant | Hạn thanh toán (tạo + 15 phút với booking online), lưu UTC |
| `actualCheckInTime` | Instant | Giờ nhận phòng thực tế (UTC) |
| `actualCheckOutTime` | Instant | Giờ trả phòng thực tế (UTC) |
| `specialRequests` | String | Yêu cầu đặc biệt (tầng cao, không hút thuốc...) |
| `cancellationReason` | String | Lý do huỷ |
| `cancelledAt` | Instant | Thời điểm huỷ (UTC) |
| `paymentRetryCount` | Integer | Số lần thanh toán thất bại (tối đa 3) |

#### `BookingCharge` (Phụ thu phát sinh trong kỳ ở)
| Field | Type | Mô tả |
|---|---|---|
| `id` | Long | PK |
| `booking` | Booking | FK booking |
| `chargeType` | Enum | `EARLY_CHECK_IN`, `LATE_CHECK_OUT`, `MINIBAR`, `LAUNDRY`, `EXTRA_BED`, `DAMAGE`, `OTHER` |
| `description` | String | Chi tiết (VD: "2 lon bia Heineken", "Trả phòng muộn lúc 15:30") |
| `amount` | BigDecimal | Số tiền phụ thu (> 0) |
| `recordedBy` | User | Lễ tân ghi nhận |
| `createdAt` | Instant | Thời điểm ghi nhận (UTC) |

#### `Payment` (Giao dịch thanh toán — Quan hệ `Booking 1 - N Payment`)
| Field | Type | Mô tả |
|---|---|---|
| `id` | Long | PK |
| `transactionId` | String | Mã giao dịch nội bộ unique (`TXN-...`) |
| `gatewayTransactionId` | String | Mã giao dịch từ cổng thanh toán |
| `booking` | Booking | FK booking |
| `paymentPurpose` | Enum | `ROOM_BOOKING`, `INCIDENTAL_SETTLEMENT` |
| `paymentMethod` | Enum | `CREDIT_CARD`, `DEBIT_CARD`, `BANK_TRANSFER`, `E_WALLET`, `CASH`, `POS_CARD` |
| `amount` | BigDecimal | Số tiền giao dịch |
| `currency` | String | Mặc định `"VND"` |
| `status` | Enum | `PENDING`, `PROCESSING`, `COMPLETED`, `FAILED`, `REFUND_PENDING`, `REFUNDED`, `PARTIALLY_REFUNDED` |
| `refundAmount` | BigDecimal | Số tiền đã hoàn |
| `refundedAt` | Instant | Thời điểm hoàn tiền (UTC) |
| `failureReason` | String | Mã/lý do lỗi (VD: `INSUFFICIENT_FUNDS`, `CARD_EXPIRED`) |
| `processedAt` | Instant | Thời điểm hoàn tất (UTC) |
| `webhookReceivedAt` | Instant | Thời điểm nhận webhook (UTC) |

---

## 4. Quy Trình Đặt Phòng & Chống Overbooking

### 4.1 State Machine — Trạng Thái Booking

```text
                       ┌──────────────────┐
                       │  PENDING_PAYMENT │  (Online: giữ chỗ 15 phút)
                       └────────┬─────────┘
         ┌──────────────┬───────┴────────┬─────────────────┐
         │              │                │                 │
    (Khách tự huỷ)  (Quá 15p)      (Fail 3 lần)    (Thanh toán thành công)
         │              │                │                 │
         ▼              ▼                ▼                 ▼
    ┌─────────┐    ┌─────────┐      ┌────────┐       ┌───────────┐
    │CANCELLED│    │ EXPIRED │      │ FAILED │       │ CONFIRMED │ ◄── Walk-in trả tiền ngay
    └─────────┘    └─────────┘      └────────┘       └─────┬─────┘
                                         ┌─────────────────┼─────────────────┐
                                         │                 │                 │
                                  (Huỷ + tính hoàn)   (Khách tới)      (Quá hạn nhận phòng)
                                         │                 │                 │
                                         ▼                 ▼                 ▼
                                    ┌─────────┐      ┌────────────┐     ┌─────────┐
                                    │CANCELLED│      │ CHECKED_IN │     │ NO_SHOW │
                                    └─────────┘      └─────┬──────┘     └─────────┘
                                                           │
                                                 (Quyết toán = 0 & trả phòng)
                                                           │
                                                           ▼
                                                     ┌───────────┐
                                                     │ COMPLETED │
                                                     └───────────┘
```

> **Nguyên tắc chuyển trạng thái:** Mọi chuyển đổi ngoài sơ đồ trên đều phải bị từ chối bằng `400 Bad Request` (`INVALID_BOOKING_STATE_TRANSITION`).

### 4.2 Công Thức Kiểm Tra Quỹ Phòng Trống (Availability Formula)

Một booking chiếm dụng quỹ phòng nếu có khoảng ngày giao nhau với `[checkInDate, checkOutDate)` và thuộc một trong các trường hợp: `status IN ('CONFIRMED', 'CHECKED_IN')`, hoặc `status = 'PENDING_PAYMENT' AND expires_at > :now` *(booking chờ thanh toán đã quá hạn nhưng job chưa kịp chuyển `EXPIRED` thì **không** còn giữ chỗ)*:

```sql
-- Điều kiện giao nhau chuẩn khách sạn (nửa mở [checkIn, checkOut)):
-- Khách A trả phòng ngày 03/11 (12:00) và Khách B nhận phòng ngày 03/11 (14:00) KHÔNG bị trùng!
b.check_in_date < :checkOutDate AND b.check_out_date > :checkInDate
```

Số phòng còn trống của một `RoomType` trong khoảng `[checkInDate, checkOutDate)`:
$$\text{availableCount} = \text{totalActiveRooms}(\text{roomTypeId}) - \text{maxOccupiedOnAnyNight}(\text{roomTypeId}, \text{checkInDate}, \text{checkOutDate})$$

- **Tại sao tính theo từng đêm (`maxOccupiedOnAnyNight`) thay vì đếm tổng booking giao nhau?**
  - *Ví dụ:* Hạng Deluxe có **2 phòng**. Khách A ở đêm `01/11 → 02/11`, Khách B ở đêm `02/11 → 03/11`. Khách C tìm `01/11 → 03/11`: có 2 booking giao nhau nên `COUNT(*) = 2` và `2 - 2 = 0` → báo hết phòng **oan**. Thực tế mỗi đêm chỉ có **1** phòng bị chiếm (`maxOccupiedOnAnyNight = 1`) → còn `2 - 1 = 1` phòng trống cho cả kỳ.
  - Duyệt từng ngày `d` từ `checkInDate` đến `checkOutDate - 1` trên tập booking giao nhau đã load vào memory vừa chính xác vừa nhanh (tối đa 30 đêm).

### 4.3 Chống Overbooking Đồng Thời (Concurrency Control)

Khi nhiều khách bấm đặt hạng phòng `Deluxe` (chỉ còn 1 phòng trống) ở cùng 1 thời điểm:
1. Mở `@Transactional` trên hàm tạo Booking.
2. **Khoá bi quan (Pessimistic Lock) trên dòng `RoomType`:**
   ```sql
   SELECT * FROM room_types WHERE id = :roomTypeId FOR UPDATE;
   ```
    *(Khoá dòng cha `room_types` (thông qua `InventoryService.lockRoomType`, xem Quy tắc 1) giúp tuần tự hoá mọi giao dịch đặt cùng hạng phòng và tránh gap-lock / không khoá được khi bảng `bookings` đang rỗng.)*
3. Trong transaction đã khoá:
   - Đếm số `Room` có `room_type_id = :roomTypeId AND operational_status = 'ACTIVE'`.
    - Load các `Booking` giao nhau có `status IN ('CONFIRMED', 'CHECKED_IN') OR (status = 'PENDING_PAYMENT' AND expires_at > :now)` (đúng điều kiện ở 4.2) và tính `maxOccupiedOnAnyNight`.
   - Nếu `maxOccupiedOnAnyNight >= totalActiveRooms` → throw `409 Conflict` (`ROOM_TYPE_SOLD_OUT`).
4. Validate nghiệp vụ:
    - `checkInDate >= hotelToday` và `checkInDate <= hotelToday + 365 ngày`, với `hotelToday = LocalDate.now(clock)` theo `HotelZoneId` (inject `Clock`, không gọi `LocalDate.now()` tĩnh).
   - `checkOutDate > checkInDate`, số đêm từ `1` đến `30`.
   - `adultsCount <= roomType.maxAdults`, `childrenCount <= roomType.maxChildren`.
5. Snapshot giá (`basePricePerNight`) & chính sách huỷ (`cancellationPolicy`), tạo `Booking` với `status = PENDING_PAYMENT`, `expiresAt = now + 15 phút`.
6. Commit transaction → giải phóng lock → đẩy WebSocket cập nhật số phòng còn lại.

### 4.4 Đặt Phòng Walk-in Tại Quầy (Receptionist)
- Khách đến trực tiếp quầy (có thể không có tài khoản).
- Lễ tân tạo booking với `source = WALK_IN`, nhập `guestFullName`, `guestPhone`, `guestEmail` (tuỳ chọn), chọn `roomType`, ngày ở.
- Hệ thống vẫn áp dụng **đúng cơ chế lock chống overbooking** như đặt online.
- Nếu khách trả tiền ngay tại quầy (`CASH` hoặc `POS_CARD`), lễ tân xác nhận thanh toán → `Payment = COMPLETED`, `Booking = CONFIRMED` ngay lập tức (không qua webhook) và có thể tiến hành Check-in luôn.
- Nếu khách chưa trả ngay, booking Walk-in vẫn ở `PENDING_PAYMENT` và chịu `expiresAt` 15 phút như booking online; lễ tân có thể ghi nhận thanh toán tại quầy (`POST /api/bookings/{id}/payments/counter`) bất kỳ lúc nào trước khi hết hạn.

---

## 5. Quy Trình Thanh Toán, Webhook & Hoàn Tiền

### 5.1 Thanh Toán Online (Pay-First Flow)
1. **Initiate (`POST /api/payments/initiate`):**
   - Kiểm tra `Booking` đang `PENDING_PAYMENT`, chưa quá `expiresAt`, và `paymentRetryCount < 3`.
   - Không có `Payment` nào khác của booking này đang `PROCESSING` hoặc `COMPLETED`.
   - Tạo `Payment` mới (`status = PENDING`, `transactionId = TXN-...`), trả về `gatewayPaymentUrl` của Mock Gateway.
2. **Mock Gateway xử lý (`POST /api/mock-gateway/pay`):**
   - Đổi `Payment` sang `PROCESSING`, mô phỏng độ trễ 2 giây bất đồng bộ, sau đó gọi Webhook về Backend kèm chữ ký `HMAC-SHA256`.
3. **Webhook Handler (`POST /api/webhooks/payment` — Source of Truth):**
   - **Bước 1 — Xác thực chữ ký:** Verify `X-Webhook-Signature` bằng `HMAC-SHA256(payload, webhookSecret)`. Sai → trả `400 INVALID_WEBHOOK_SIGNATURE`.
   - **Bước 2 — Khoá Booking (`SELECT ... FOR UPDATE`):** Khoá dòng `Booking` tương ứng để tránh race condition với Scheduled Expiry Job.
   - **Bước 3 — Idempotency Check:** Nếu `Payment` đã ở trạng thái kết thúc (`COMPLETED`, `FAILED`, `REFUNDED`) → trả `200 OK` ngay, không xử lý lại.
   - **Bước 4 — Xử lý kết quả:**
     - **Case A: Webhook `SUCCESS` & Booking còn `PENDING_PAYMENT`:**
       - `Payment.status = COMPLETED`, cập nhật `Booking.paidAmount += payment.amount`, `Booking.status = CONFIRMED`.
       - Publish `BookingConfirmedEvent` → sau khi DB commit, gửi email xác nhận bất đồng bộ + đẩy WebSocket về `/user/queue/payments`.
      - **Case B: Webhook `SUCCESS` nhưng Booking đã `EXPIRED` / `CANCELLED` (Late Payment Race Condition!):**
        - Ghi nhận `Payment.status = COMPLETED` (không mất dấu vết dòng tiền) và **giữ nguyên booking ở `EXPIRED`/`CANCELLED`** — không bao giờ khôi phục booking, nên không cần khoá `RoomType` (tuân thủ Global Lock Order).
        - **Auto-Refund 100%**, tách khỏi DB transaction theo Quy tắc 2: (1) trong transaction ngắn đặt `Payment.status = REFUND_PENDING` rồi commit và phát `RefundRequestedEvent`; (2) ngoài transaction (`AFTER_COMMIT` + `@Async`) gọi Mock Gateway hoàn tiền; (3) mở transaction mới cập nhật `REFUNDED`, `refundAmount`, `refundedAt` và gửi email hoàn tiền 100%. Job định kỳ quét `REFUND_PENDING` quá lâu để retry.
     - **Case C: Webhook `FAILED`:**
       - `Payment.status = FAILED`, ghi `failureReason`.
       - Tăng `Booking.paymentRetryCount += 1`.
       - Nếu `paymentRetryCount >= 3` → đổi `Booking.status = FAILED` (nhả quỹ phòng ngay), gửi email thông báo.
       - Nếu `paymentRetryCount < 3` và chưa quá `expiresAt` → **giữ nguyên `Booking.status = PENDING_PAYMENT`** để khách thử lại phương thức thanh toán khác.

### 5.2 Chính Sách Huỷ Phòng & Hoàn Tiền

Mốc thời gian được tính chính xác bằng **số giờ từ thời điểm yêu cầu huỷ đến giờ check-in chuẩn (`checkInDate 14:00`)** để tránh mơ hồ biên:

| Mốc thời gian trước `checkInDate 14:00` | Chính sách `MODERATE` (Mặc định) | Chính sách `FLEXIBLE` | Chính sách `NON_REFUNDABLE` |
|---|---|---|---|
| `>= 168 giờ` (≥ 7 ngày) | Hoàn **100%** | Hoàn **100%** | Không hoàn (**0%**) |
| `72 giờ <= t < 168 giờ` (3 – <7 ngày) | Hoàn **70%** | Hoàn **100%** | Không hoàn (**0%**) |
| `24 giờ <= t < 72 giờ` (1 – <3 ngày) | Hoàn **50%** | Hoàn **50%** | Không hoàn (**0%**) |
| `< 24 giờ` hoặc `NO_SHOW` | Không hoàn (**0%**) | Không hoàn (**0%**) | Không hoàn (**0%**) |

**Quy trình huỷ 2 bước (Minh bạch cho khách):**
1. **Xem trước tiền hoàn (`GET /api/bookings/{id}/cancel-preview`):** Trả về `paidAmount`, `refundPercent`, `cancellationFee`, `refundAmount`, `policyApplied`.
2. **Xác nhận huỷ (`POST /api/bookings/{id}/cancel`):**
   - Cho phép huỷ khi booking là `PENDING_PAYMENT` (không cần hoàn tiền) hoặc `CONFIRMED` (tính hoàn tiền theo `cancellationPolicySnapshot`).
   - **Không cho phép huỷ** khi đã `CHECKED_IN` hoặc `COMPLETED`.
   - Cập nhật `Booking.status = CANCELLED`, ghi `cancellationReason`, `cancelledAt`.
    - Nếu `refundAmount > 0`: theo Quy tắc 2, **không** gọi Gateway trong transaction huỷ. Trong transaction huỷ chỉ đặt `Payment.status = REFUND_PENDING` (kèm `refundAmount`) rồi commit; sau commit gọi Mock Gateway hoàn tiền ngoài transaction, rồi mở transaction mới cập nhật `REFUNDED` (hoàn 100%) hoặc `PARTIALLY_REFUNDED`, lưu `refundedAt`.
   - Quỹ phòng tự động mở lại ngay lập tức (không cần đụng vào `Room.operationalStatus`) → push WebSocket + gửi email xác nhận huỷ.

---

## 6. Quy Trình Lễ Tân Thực Tế: Check-in, Lưu Trú, Check-out & Buồng Phòng

Đây là phần thể hiện rõ nhất sự khác biệt giữa một hệ thống khách sạn thực tế với bài tập CRUD thông thường.

### 6.1 Giờ Tiêu Chuẩn Khách Sạn
- **Giờ Check-in chuẩn:** `14:00` ngày `checkInDate`.
- **Giờ Check-out chuẩn:** `12:00` ngày `checkOutDate`.

### 6.2 Quy Trình Check-in (`POST /api/bookings/{id}/check-in`)
1. **Điều kiện:**
   - Booking phải ở trạng thái `CONFIRMED`.
   - Chỉ được check-in từ ngày `checkInDate` cho đến trước lần chạy Night Audit `02:00` sáng hôm sau (khách đến trễ trong đêm vẫn nhận phòng bình thường). Sau mốc đó booking đã bị `NO_SHOW` và không thể check-in; lễ tân phải tạo booking mới.
   - Tiền phòng cơ bản (`roomSubtotal + taxAmount`) phải đã thanh toán đủ (`paidAmount >= roomSubtotal + taxAmount`).
2. **Lễ tân thao tác tại quầy:**
   - Tìm booking theo `bookingCode`, SĐT hoặc tên khách.
   - Xác minh giấy tờ tuỳ thân → nhập `guestIdDocumentType` (`CCCD`/`PASSPORT`), `guestIdDocumentNumber`, xác nhận số lượng khách thực tế (`<= maxAdults + maxChildren`).
   - **Chọn Phòng vật lý (`assignedRoomId`):**
     - Hệ thống gợi ý danh sách các phòng đáp ứng đủ 4 điều kiện:
       1. Cùng `roomType` với booking (hoặc cho phép nâng hạng miễn phí/có phí nếu lễ tân có quyền, mặc định MVP: cùng `roomType`).
       2. `operationalStatus == ACTIVE`.
       3. `housekeepingStatus == CLEAN`.
       4. Không đang được gán cho bất kỳ booking nào có trạng thái `CHECKED_IN`.
   - **Early Check-in (nhận phòng trước 14:00):** Hệ thống cho phép nếu có phòng `CLEAN` sẵn sàng; lễ tân có thể ghi nhận thêm 1 khoản `BookingCharge` loại `EARLY_CHECK_IN` (VD: nhận trước 10:00 tính thêm 30–50% giá đêm) nếu áp dụng.
3. **Xử lý nguyên tử (Transactional + Lock phòng vật lý):**
   - Lock dòng `Room` (`SELECT * FROM rooms WHERE id = :assignedRoomId FOR UPDATE`) để ngăn 2 lễ tân gán cùng phòng `305` cho 2 khách khác nhau ở cùng 1 thời điểm.
   - Re-check phòng vẫn `ACTIVE`, `CLEAN` và chưa có booking `CHECKED_IN` nào đang dùng.
   - Cập nhật: `Booking.assignedRoom = room`, `Booking.status = CHECKED_IN`, `Booking.actualCheckInTime = now()`.

### 6.3 Trong Thời Gian Lưu Trú (In-House Operations)

1. **Ghi nhận phụ thu (`POST /api/bookings/{id}/charges`):**
   - Áp dụng khi booking đang `CHECKED_IN`.
   - Lễ tân thêm `BookingCharge` (minibar, giặt ủi, giường phụ, đền bù hỏng đồ...).
   - Hệ thống tự động cộng vào `Booking.incidentalChargesTotal` và `Booking.totalAmount`.
2. **Đổi phòng khi đang ở — Room Move (`POST /api/bookings/{id}/move-room`):**
   - Tình huống thực tế: Phòng `301` bị rò rỉ nước / hỏng điều hoà khi khách đang ở.
   - Lock cả phòng cũ và phòng mới (theo thứ tự `id` tăng dần để tránh Deadlock!).
   - Kiểm tra phòng mới cùng `roomType`, `ACTIVE`, `CLEAN`, chưa bị chiếm dụng.
   - Chuyển `Booking.assignedRoom = newRoom`.
   - Cập nhật phòng cũ: `housekeepingStatus = DIRTY` (và `operationalStatus = MAINTENANCE` nếu chuyển phòng do sự cố kỹ thuật).

### 6.4 Quy Trình Check-out (`POST /api/bookings/{id}/check-out`)
1. **Kiểm tra trạng thái:** Booking phải đang `CHECKED_IN`.
2. **Tính phụ thu trả phòng muộn (Late Check-out — gợi ý chuẩn khách sạn):**
   - Trước `12:00` ngày `checkOutDate`: `0%` phụ thu.
   - `12:00 – 15:00`: gợi ý `30%` giá 1 đêm (`pricePerNightSnapshot`).
   - `15:00 – 18:00`: gợi ý `50%` giá 1 đêm.
   - Sau `18:00`: gợi ý `100%` giá 1 đêm.
   - *(Lễ tân có thể áp dụng mức gợi ý hoặc miễn giảm/tuỳ chỉnh rồi lưu thành `BookingCharge` loại `LATE_CHECK_OUT`.)*
3. **Quyết toán công nợ (Folio Settlement):**
   - Tính `remainingBalance = totalAmount - paidAmount`.
   - Nếu `remainingBalance > 0` (còn nợ tiền minibar / late check-out): lễ tân phải gọi API ghi nhận thanh toán bổ sung (`POST /api/bookings/{id}/payments/counter` với `CASH` hoặc `POS_CARD`, `paymentPurpose = INCIDENTAL_SETTLEMENT`) trước khi hoàn tất check-out.
   - Chỉ khi `remainingBalance == 0` mới cho phép chuyển `Booking.status = COMPLETED` và ghi `actualCheckOutTime = now()`.
4. **Chuyển giao cho Buồng phòng (Housekeeping Handoff):**
   - Phòng vật lý `assignedRoom` tự động chuyển `housekeepingStatus = DIRTY`.
   - Không thể gán phòng này cho khách check-in mới cho đến khi nhân viên `HOUSEKEEPING` (hoặc lễ tân) dọn xong và gọi `PATCH /api/rooms/{id}/housekeeping` chuyển sang `CLEAN`.

### 6.5 Quản Lý Buồng Phòng & Bảo Trì Phòng Vật Lý
- **Buồng phòng (`HOUSEKEEPING`):**
  - Xem danh sách phòng `DIRTY` cần dọn (`GET /api/rooms?housekeepingStatus=DIRTY`).
  - Dọn xong chuyển `DIRTY → INSPECTING → CLEAN` (hoặc `DIRTY → CLEAN`).
- **Bảo trì phòng (`ADMIN` / `RECEPTIONIST`):**
  - Khi chuyển phòng sang `operationalStatus = MAINTENANCE`:
    - Nếu phòng đang có khách `CHECKED_IN` → **chặn**, yêu cầu thực hiện **Room Move** cho khách sang phòng khác trước.
    - Hệ thống kiểm tra xem việc giảm 1 phòng `ACTIVE` có khiến ngày nào trong tương lai bị `bookedCount > activeRooms` hay không → trả về cảnh báo `overbookedDates` trong response để Admin chủ động xử lý.

### 6.6 Xử Lý Khách Không Đến (No-Show & Night Audit)
- **Không** đánh No-show vào 15:00 (vì khách có thể bay tối muộn mới tới).
- **2 cách xử lý chuẩn khách sạn:**
  1. **Night Audit Job tự động (`@Scheduled(cron = "0 0 2 * * *", zone = "Asia/Ho_Chi_Minh")` — 02:00 sáng hôm sau):** Quét các booking `CONFIRMED` có `checkInDate < hotelToday` mà vẫn chưa `CHECKED_IN` → chuyển sang `NO_SHOW` (không hoàn tiền theo chính sách, tự động giải phóng quỹ phòng cho các đêm còn lại nếu đặt nhiều đêm). Quy tắc này khớp với mục 6.2: check-in chỉ hợp lệ trước mốc Night Audit này.
  2. **Thủ công:** Lễ tân có thể đánh dấu `NO_SHOW` sau giờ cut-off (VD: 23:00 ngày check-in sau khi đã gọi xác nhận khách không đến).

---

## 7. Scheduled Jobs, Email Bất Đồng Bộ & Real-time

### 7.1 Scheduled Jobs (Cron chuẩn Spring 6 trường)

| Job | Lịch chạy | Nghiệp vụ |
|---|---|---|
| `expirePendingBookings` | `fixedRate = 60000` (mỗi 60s) | Tìm `PENDING_PAYMENT` có `expiresAt < now`, lock booking → đổi `EXPIRED`, gửi email thông báo & đẩy WebSocket |
| `send3DayCheckInReminder` | `cron = "0 0 9 * * *", zone = "Asia/Ho_Chi_Minh"` (09:00 hằng ngày) | Gửi email nhắc cho booking `CONFIRMED` có `checkInDate = today + 3` |
| `send1DayCheckInReminder` | `cron = "0 0 10 * * *", zone = "Asia/Ho_Chi_Minh"` (10:00 hằng ngày) | Gửi email nhắc giờ check-in (14:00) & giấy tờ CCCD cho `checkInDate = today + 1` |
| `nightAuditMarkNoShow` | `cron = "0 0 2 * * *", zone = "Asia/Ho_Chi_Minh"` (02:00 hằng ngày) | Đánh dấu `NO_SHOW` các booking `CONFIRMED` có `checkInDate < today` chưa nhận phòng |

### 7.2 Email Bất Đồng Bộ (Transactional Event-Driven)
- Không gọi `JavaMailSender` trực tiếp trong hàm nghiệp vụ đang mở DB transaction.
- Phát sự kiện nội bộ bằng `ApplicationEventPublisher` và lắng nghe bằng `@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)` kết hợp `@Async`.
- Lợi ích: API phản hồi nhanh (< 200ms), và **không bao giờ gửi email xác nhận ảo** nếu transaction DB bị rollback.
- Lưu log gửi email (`SENT` / `FAILED` + `errorMessage`) vào bảng `notification_logs`.

### 7.3 WebSocket (STOMP + JWT)
- **Public topic:** `/topic/room-types/{roomTypeId}/availability` — push `{roomTypeId, checkInDate, checkOutDate, event}` khi có booking mới / huỷ / hết hạn để trình duyệt đang xem cập nhật quỹ phòng real-time.
- **Private user queue (có xác thực JWT khi `CONNECT`):**
  - `/user/queue/bookings` — cập nhật trạng thái booking của chính user đó.
  - `/user/queue/payments` — đẩy kết quả webhook thanh toán ngay lập tức về trình duyệt người thanh toán (không lộ sang user khác).

---

## 8. Chuẩn Error Response & Mã Lỗi Nghiệp Vụ

Mọi lỗi đều đi qua `@RestControllerAdvice` và trả về JSON thống nhất:

```json
{
  "timestamp": "2026-11-22T14:30:00Z",
  "status": 409,
  "errorCode": "ROOM_TYPE_SOLD_OUT",
  "message": "Hạng phòng Deluxe King đã hết phòng trống trong khoảng 01/12/2026 - 03/12/2026",
  "path": "/api/bookings",
  "traceId": "9f8c2a1b-4e12-4c31-9e6a-01a2b3c4d5e6"
}
```

| Error Code | HTTP Status | Mô tả |
|---|---|---|
| `UNAUTHORIZED` / `TOKEN_EXPIRED` | 401 | Chưa đăng nhập hoặc Access Token hết hạn |
| `TOKEN_REUSE_DETECTED` | 401 | Phát hiện Refresh Token bị dùng lại (revoked cả chuỗi phiên) |
| `ACCOUNT_LOCKED` | 423 | Tài khoản bị khoá bởi Admin hoặc nhập sai mật khẩu quá giới hạn |
| `INSUFFICIENT_PERMISSION` | 403 | Không đủ permission hoặc truy cập dữ liệu của người khác (IDOR) |
| `ROOM_TYPE_SOLD_OUT` | 409 | Hạng phòng hết quỹ phòng trống trong khoảng ngày chọn |
| `ROOM_NOT_READY_FOR_CHECKIN` | 409 | Phòng vật lý không `ACTIVE`, đang `DIRTY` hoặc đang có khách khác ở |
| `INVALID_BOOKING_STATE_TRANSITION` | 400 | Chuyển trạng thái booking không hợp lệ |
| `BOOKING_EXPIRED` | 400 | Booking đã quá hạn 15 phút thanh toán |
| `PAYMENT_RETRY_LIMIT_EXCEEDED` | 400 | Đã vượt quá 3 lần thử thanh toán |
| `UNSETTLED_BALANCE` | 400 | Không thể Check-out vì còn công nợ phụ thu chưa thanh toán |
| `INVALID_WEBHOOK_SIGNATURE` | 400 | Sai chữ ký HMAC-SHA256 từ cổng thanh toán |
| `ROOM_OCCUPIED_CANNOT_MAINTAIN` | 409 | Phòng đang có khách ở, cần chuyển phòng (Room Move) trước khi bảo trì |
| `VALIDATION_ERROR` | 400 | Dữ liệu request không hợp lệ (kèm danh sách field lỗi) |
| `NOT_FOUND` | 404 | Không tìm thấy tài nguyên |
| `INTERNAL_ERROR` | 500 | Lỗi hệ thống không xác định (không lộ stack trace) |
| `INVALID_CREDENTIALS` | 401 | Sai email hoặc mật khẩu (không phân biệt hai trường hợp) |
| `EMAIL_ALREADY_EXISTS` | 409 | Email đã được đăng ký |
| `INVALID_REFRESH_TOKEN` | 401 | Refresh Token không tồn tại |
| `REFRESH_TOKEN_EXPIRED` | 401 | Refresh Token đã hết hạn |
| `REFRESH_IN_PROGRESS` | 409 | Refresh Token vừa được xoay vòng (trong Grace Period), client dùng token mới |
| `TOKEN_REVOKED` | 401 | Access Token bị vô hiệu do `token_version` không khớp hoặc user không còn `ACTIVE` |

---

## 9. Lộ Trình Thực Hiện (Theo Thứ Tự Ưu Tiên)

```text
Phase 1 — Security & Granular RBAC (BẮT ĐẦU TẠI ĐÂY — xem 02-security-rbac-spec.md)
Phase 2 — RoomType, Room, Amenity, CancellationPolicy & Availability Engine
Phase 3 — Booking Core, Pessimistic Locking (Chống Overbooking) & Concurrency Tests
Phase 4 — Mock Payment Gateway, Webhook HMAC + Idempotency, Auto-Refund & Refund Policy
Phase 5 — Front Desk Operations (Check-in, Room Move, Incidental Charges, Check-out, Housekeeping, Night Audit)
Phase 6 — Transactional Async Email (Thymeleaf + Mailhog) & Secured WebSocket (STOMP)
Phase 7 — Swagger/OpenAPI, Testcontainers Suite, Docker Compose & Deploy Demo
```
