# Bài 05 - Thiết kế REST API cho Hệ thống Đặt Vé Xe

## 1. Bối cảnh & Nghiệp vụ

Một startup vận tải muốn xây dựng hệ thống đặt vé xe khách trực tuyến. Ứng dụng mobile sẽ kết nối qua REST API. Dưới đây là thiết kế API spec trước khi triển khai code.

## 2. API Spec

| HTTP Method | Endpoint URL | Mô tả | Request Body / Param | Response |
|---|---|---|---|---|
| `GET` | `/api/v1/trips` | Lấy danh sách tất cả chuyến xe có sẵn | Query params tùy chọn: `page`, `size`, `status=available` | `200 OK` - Danh sách chuyến xe |
| `GET` | `/api/v1/trips/{tripId}` | Lấy thông tin chi tiết một chuyến xe theo ID | Path param: `tripId` | `200 OK` - Chi tiết chuyến xe, `404 Not Found` nếu không tồn tại |
| `GET` | `/api/v1/trips/search?from=Hanoi&to=HCM` | Tìm chuyến xe theo tuyến đường | Query params: `from`, `to`, có thể thêm `date` | `200 OK` - Danh sách chuyến xe phù hợp |
| `POST` | `/api/v1/trips/{tripId}/tickets` | Đặt vé mới cho một chuyến xe cụ thể | Body: `passengerName`, `phoneNumber`, `seatCount`, `pickupPoint` | `201 Created` - Thông tin vé vừa tạo |
| `DELETE` | `/api/v1/tickets/{ticketId}` | Hủy vé đã đặt | Path param: `ticketId` | `204 No Content` nếu hủy thành công, `404 Not Found` nếu không tồn tại |
| `PATCH` | `/api/v1/tickets/{ticketId}` | Cập nhật thông tin hành khách trên vé | Body: `passengerName`, `phoneNumber` | `200 OK` - Vé sau khi cập nhật |

## 3. Ví dụ dữ liệu

### Trip
```json
{
  "tripId": "TRIP001",
  "from": "Hanoi",
  "to": "Ho Chi Minh City",
  "departureTime": "2026-05-20T08:00:00",
  "arrivalTime": "2026-05-20T20:00:00",
  "price": 450000,
  "availableSeats": 12,
  "status": "available"
}
```

### Ticket
```json
{
  "ticketId": "TICKET001",
  "tripId": "TRIP001",
  "passengerName": "Nguyen Van A",
  "phoneNumber": "0901234567",
  "seatCount": 1,
  "pickupPoint": "Ben xe My Dinh",
  "status": "booked"
}
```

## 4. Giải thích quyết định thiết kế

### `GET /api/v1/trips`
Chọn `GET` vì đây là thao tác đọc dữ liệu, không làm thay đổi trạng thái hệ thống. Danh sách chuyến xe là một collection nên `GET` là phù hợp nhất.

### `GET /api/v1/trips/{tripId}`
Chọn `GET` vì mục tiêu là lấy một tài nguyên cụ thể theo định danh `tripId`. Đây là cách truy xuất chi tiết chuẩn REST.

### `GET /api/v1/trips/search`
Chọn `GET` vì tìm kiếm cũng là truy vấn dữ liệu. Các điều kiện như `from`, `to`, `date` đưa vào query string là hợp lý vì không làm thay đổi dữ liệu và dễ dùng trên mobile.

### `POST /api/v1/trips/{tripId}/tickets`
Chọn `POST` vì đặt vé là thao tác tạo mới một resource là `ticket`. Đặt `ticket` dưới ngữ cảnh của chuyến xe cụ thể giúp URL rõ nghĩa và đúng REST.

### `DELETE /api/v1/tickets/{ticketId}`
Chọn `DELETE` vì hủy vé là hành vi loại bỏ hoặc vô hiệu hóa một resource đã tồn tại. Trong thực tế có thể soft delete hoặc đổi trạng thái nội bộ, nhưng về mặt API thì `DELETE` thể hiện đúng ý nghĩa nghiệp vụ.

### `PATCH /api/v1/tickets/{ticketId}`
Chọn `PATCH` vì chỉ cần cập nhật một phần dữ liệu của vé, cụ thể là họ tên và số điện thoại. `PATCH` phù hợp hơn `PUT` vì không cần gửi lại toàn bộ ticket và tránh ghi đè các trường không liên quan.

## 5. Các điểm có thể phân vân giữa 2 method

### Hủy vé: `DELETE` hay `PATCH`
- `DELETE` phù hợp nếu coi vé đã hủy là resource không còn hiệu lực.
- `PATCH` phù hợp nếu hệ thống chỉ đổi `status = canceled` và muốn giữ lịch sử giao dịch.

Tôi chọn `DELETE` vì đề bài dùng đúng từ "hủy vé", và đây là cách biểu đạt ngắn gọn, rõ ràng trong REST.

### Cập nhật thông tin hành khách: `PUT` hay `PATCH`
- `PUT` yêu cầu gửi lại toàn bộ resource.
- `PATCH` chỉ cập nhật phần cần thay đổi.

Tôi chọn `PATCH` vì đề bài chỉ yêu cầu sửa họ tên và số điện thoại, không có lý do phải gửi toàn bộ vé.

