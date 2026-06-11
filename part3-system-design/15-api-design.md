[← Trang chủ](../README.md) | **Phần III — System Design**

---

## 15. API Design

> **TL;DR:** API là contract giữa client và server. REST/JSON là mặc định tốt cho public API vì dễ debug và tương thích rộng. gRPC/Protobuf hợp internal service-to-service cần contract chặt và latency thấp. GraphQL hợp client cần query linh hoạt nhưng làm caching/authorization/rate limit khó hơn. Webhook là callback async nên phải có signature, retry, idempotency và event versioning. Versioning chỉ nên dùng cho breaking changes.

Thiết kế API tốt không chỉ là URL đẹp. Nó phải rõ:

- Resource/action là gì?
- Operation có idempotent không?
- Error format thế nào?
- Pagination/filter/sort ra sao?
- Compatibility khi client cũ còn chạy?
- Authn/authz ở đâu?
- Rate limit và retry contract thế nào?

### 1. HTTP methods và idempotency

| Method | Dùng cho | Idempotent? | Ghi chú |
|--------|----------|-------------|---------|
| **GET** | Đọc | Có | Không tạo side effect nghiệp vụ |
| **POST** | Tạo resource hoặc action không idempotent mặc định | Không | Có thể thêm idempotency key |
| **PUT** | Replace toàn bộ resource tại URI | Có | Gọi lặp cùng payload cho cùng state |
| **PATCH** | Cập nhật một phần | Tùy thiết kế | Có thể không idempotent nếu patch dạng increment |
| **DELETE** | Xóa | Có | Response lần sau có thể khác, effect vẫn là đã xóa |

Idempotent nghĩa là hiệu ứng server sau nhiều lần gọi giống một lần gọi. Không có nghĩa response luôn giống nhau.

### 2. REST/JSON

REST/JSON thường là lựa chọn mặc định cho public API.

```
GET /users/123
POST /orders
PATCH /orders/456
DELETE /sessions/current
```

**Hợp khi:**

- Public API.
- Browser/mobile/third-party client.
- Cần dễ debug bằng curl/browser/log.
- Team muốn contract đơn giản.

**Đánh đổi:**

- Over-fetching/under-fetching với màn hình phức tạp.
- Không có schema bắt buộc nếu không dùng OpenAPI/JSON Schema.
- Performance không tối ưu bằng binary RPC trong một số internal workload.

Best practices:

- Dùng status code nhất quán.
- Response error có format chuẩn.
- Pagination rõ: cursor tốt hơn offset cho dataset lớn/thay đổi liên tục.
- Filter/sort whitelist field cho phép.
- Không lộ internal exception/raw stack trace.

Ví dụ error response:

```json
{
  "error": {
    "code": "ORDER_NOT_FOUND",
    "message": "Order not found",
    "request_id": "req_abc123"
  }
}
```

### 3. gRPC/Protobuf

gRPC dùng Protobuf làm contract và thường chạy trên HTTP/2.

```protobuf
service PaymentService {
  rpc Charge(ChargeRequest) returns (ChargeResponse);
}

message ChargeRequest {
  string order_id = 1;
  int64 amount_cents = 2;
  string idempotency_key = 3;
}
```

**Hợp khi:**

- Internal microservices.
- Cần schema/type rõ.
- Cần streaming.
- Muốn code generation cho nhiều ngôn ngữ.
- Payload nhỏ và latency thấp quan trọng.

**Đánh đổi:**

- Binary khó debug hơn JSON.
- Browser cần gRPC-Web/proxy trong nhiều trường hợp.
- Compatibility phụ thuộc kỷ luật schema evolution.
- Public third-party API có thể khó dùng hơn REST.

### REST vs gRPC

| | REST/JSON | gRPC/Protobuf |
|-|-----------|---------------|
| Client public | Rất hợp | Khó hơn |
| Debug thủ công | Dễ | Khó hơn |
| Contract | OpenAPI nếu có | Bắt buộc qua `.proto` |
| Streaming | Hạn chế hơn | Mạnh |
| Internal service | Đủ tốt | Rất hợp nếu team vận hành được |
| Compatibility | Quản lý qua version/docs | Quản lý qua field number/schema |

### 4. GraphQL

GraphQL cho client chọn đúng field cần lấy.

```graphql
query {
  user(id: "123") {
    name
    posts(first: 5) {
      title
      createdAt
    }
  }
}
```

**Hợp khi:**

- Nhiều client có nhu cầu dữ liệu khác nhau.
- Mobile/web cần giảm round trip.
- Backend for Frontend.
- Product UI thay đổi nhanh.

**Đánh đổi:**

- Caching theo URL không tự nhiên như REST.
- Dễ gặp N+1 query nếu resolver không batch.
- Authorization field-level phức tạp.
- Query quá sâu/quá đắt cần complexity limit/rate limit.
- Monitoring theo endpoint khó hơn vì nhiều query đi qua một endpoint.

GraphQL không thay thế database query trực tiếp. Server vẫn cần kiểm soát resolver, authz, pagination và cost.

### 5. Webhook

Webhook là server gọi ngược lại client khi có event.

```
Client đăng ký endpoint:
  https://client.example.com/webhooks/orders

Server gửi event:
  POST /webhooks/orders
  event = order.paid
```

Webhook luôn cần giả định network không ổn định và receiver có thể xử lý lặp.

Best practices:

- HMAC signature để receiver verify.
- Timestamp trong signature để chống replay.
- Event id/idempotency key.
- Retry với exponential backoff.
- Timeout ngắn; receiver nên enqueue rồi trả 2xx nhanh.
- DLQ/manual replay cho event gửi thất bại lâu.
- Event versioning.

Ví dụ header:

```http
X-Webhook-Id: evt_123
X-Webhook-Timestamp: 2026-06-11T10:00:00Z
X-Webhook-Signature: sha256=...
```

### 6. API versioning

Không phải thay đổi nào cũng cần version mới.

**Thường non-breaking:**

- Thêm optional field vào response.
- Thêm endpoint mới.
- Thêm enum value nếu client xử lý unknown tốt.

**Thường breaking:**

- Xóa field.
- Đổi type field.
- Đổi meaning field.
- Biến optional thành required.
- Thay đổi auth/error semantics.

Cách versioning:

| Cách | Ví dụ | Trade-off |
------|-------|----------|
| URL version | `/api/v1/users` | Dễ hiểu, phổ biến |
| Header version | `Accept: application/vnd.app.v2+json` | URL sạch, khó test hơn |
| Field/event version | `event_version: 2` | Hợp event/webhook |

Deprecation period phải phụ thuộc loại client và hợp đồng. Public API thường cần thông báo dài hơn internal API; đừng hard-code một con số nếu không có policy tổ chức.

### 7. Pagination

Offset pagination:

```http
GET /orders?limit=20&offset=100
```

Dễ dùng nhưng chậm và có thể trùng/mất item khi dữ liệu thay đổi.

Cursor pagination:

```http
GET /orders?limit=20&cursor=eyJjcmVhdGVkX2F0Ijoi..."}
```

Hợp hơn cho feed/list lớn. Cursor nên encode sort key ổn định, ví dụ `(created_at, id)`.

### Checklist API Design

- [ ] API phục vụ public client hay internal service?
- [ ] Operation nào cần idempotency key?
- [ ] Error response có format chuẩn không?
- [ ] Pagination có ổn khi dữ liệu thay đổi không?
- [ ] Authn/authz kiểm tra ở đâu?
- [ ] Rate limit theo user/app/IP hay tenant?
- [ ] Breaking change được version/deprecate thế nào?
- [ ] Client cũ có bỏ qua field mới không?
- [ ] Webhook có signature, retry và dedupe không?

### Kết luận

REST, gRPC, GraphQL và webhook giải quyết các bài toán khác nhau. Chọn theo boundary: public hay internal, synchronous hay async, contract chặt hay linh hoạt, human-debuggable hay machine-efficient.

---

[← 14. Mở rộng hệ thống](./14-scaling-lb-cache-queue.md) | [16. Idempotency & Locking →](./16-idempotency-locking.md)
