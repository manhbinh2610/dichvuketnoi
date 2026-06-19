# Biên bản đàm phán hợp đồng API

- Cặp đàm phán: Pair-03 Core Business → Access Gate
- Product: B
- Provider: Access Gate
- Consumer: Core Business
- Phiên: v1.0
- Ngày: 2026-05-19

---

## Issue #1

- Raised by: Consumer
- Endpoint: `GET /access/logs/recent`
- Concern: Consumer cần giới hạn số lượng log trả về.
- Proposal: Thêm query parameter `limit`.
- Resolution: Accepted
- Rationale: Giảm payload và tránh timeout.
- Impact: Endpoint hỗ trợ pagination đơn giản.

---

## Issue #2

- Raised by: Provider
- Endpoint: `GET /cards/{cardId}`
- Concern: Card có nhiều loại khác nhau.
- Proposal: Sử dụng `oneOf` và discriminator cho PhysicalCard và MobileCard.
- Resolution: Accepted
- Rationale: Hỗ trợ polymorphism và mở rộng schema.
- Impact: Consumer cần parse theo `cardType`.

---

## Issue #3

- Raised by: Consumer
- Endpoint: `GET /gates/{gateId}/status`
- Concern: Khi gate offline cần trạng thái rõ ràng.
- Proposal: Thêm enum `OFFLINE`.
- Resolution: Accepted
- Rationale: Consumer cần phân biệt maintenance và offline.
- Impact: Schema GateStatus được mở rộng.

---

## Issue #4

- Raised by: Provider
- Endpoint: Tất cả endpoint
- Concern: Thiếu chuẩn xử lý lỗi thống nhất.
- Proposal: Dùng Problem Details cho 4xx/5xx response.
- Resolution: Accepted
- Rationale: Dễ debug và thống nhất integration.
- Impact: Tất cả error response dùng schema `Problem`.

---

## Issue #5

- Raised by: Consumer
- Endpoint: `GET /access/logs/{logId}`
- Concern: Timestamp không thống nhất timezone.
- Proposal: Chuẩn hóa ISO-8601 UTC.
- Resolution: Accepted
- Rationale: Tránh sai lệch audit log.
- Impact: Tất cả timestamp dùng `date-time`.

---

## Issue #6

- Raised by: Provider
- Endpoint: Tất cả endpoint
- Concern: Request không xác thực có thể gây lộ dữ liệu.
- Proposal: Yêu cầu Bearer token authentication.
- Resolution: Accepted
- Rationale: Tăng bảo mật cho hệ thống Smart Campus.
- Impact: Consumer cần gửi Authorization header.

---

# Chốt hợp đồng v1.0

Provider sign-off: Access Gate Team  
Consumer sign-off: Core Business Team  
Witness (GV/TA): Pending  
Date: 2026-05-19

---

## Ghi chú warning nếu Spectral còn cảnh báo

| Warning | Lý do chấp nhận tạm thời | Kế hoạch sửa |
|---|---|---|
| Không có warning nghiêm trọng | API đã pass lint không có error | Tiếp tục cải thiện documentation |