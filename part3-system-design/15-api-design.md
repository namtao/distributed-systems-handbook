[← Trang chủ](../README.md) | **Phần III — System Design**

---

## 15. API Design

> **TL;DR:** REST là lựa chọn mặc định cho public API với đặc điểm human-readable và browser-native. gRPC phù hợp cho internal microservices cần performance cao. GraphQL giải quyết over/under-fetching cho clients có nhu cầu data phức tạp. Webhook là pattern ngược lại — server chủ động gọi client thay vì client poll. Versioning API cần kỷ luật: chỉ tạo version mới khi có breaking change, maintain ít nhất 2 versions đồng thời.

### HTTP Methods

| Method | Mục đích | Idempotent? |
|--------|---------|------------|
| GET | Đọc dữ liệu | ✅ |
| POST | Tạo mới | ❌ |
| PUT | Cập nhật toàn bộ | ✅ |
| PATCH | Cập nhật một phần | Tùy thiết kế |
| DELETE | Xóa | ✅ |

Idempotent nghĩa là **hiệu ứng trên server** giống nhau khi gọi lặp lại, không có nghĩa response luôn giống nhau. `DELETE /users/1` gọi lần đầu có thể trả `204`, lần sau có thể trả `404`, nhưng user vẫn bị xóa như cũ.

### RESTful vs gRPC

| | REST | gRPC |
|-|------|------|
| Protocol | HTTP/1.1 + JSON | HTTP/2 + Protobuf |
| Readability | ✅ Human-readable | ❌ Binary |
| Performance | Đủ tốt cho public API, dễ debug | Thường tốt hơn cho internal RPC nhờ binary + HTTP/2 |
| Browser support | ✅ Native | Cần proxy |
| Schema | Không bắt buộc | ✅ Bắt buộc (type-safe) |
| Streaming | ❌ | ✅ Bidirectional |
| Dùng khi | Public API, web/mobile | Internal microservices |

### GraphQL — Thay thế REST cho complex queries

**Vấn đề với REST:**
```
Trang profile cần: user info + posts + followers + recommendations
→ REST: 4 separate API calls (over-fetching hoặc under-fetching)

/users/1         → {name, email, bio, phone, address, ...}  ← quá nhiều fields không cần
/users/1/posts   → {posts: [...]}
/users/1/follows → {followers: [...]}
/recommendations → {items: [...]}
```

**GraphQL giải quyết:**
```graphql
query {
  user(id: 1) {
    name
    email
    posts(last: 5) { title, createdAt }
    followers { count }
    recommendations { title, score }
  }
}
→ 1 request, chỉ lấy đúng fields cần → giảm bandwidth, giảm round trips
```

**Trade-offs GraphQL:**
- ✅ Flexible, đúng data cần
- ✅ Self-documenting (schema tự serve documentation)
- ❌ Phức tạp hơn REST (caching khó vì không có URL)
- ❌ N+1 query problem (giải bằng DataLoader)
- Dùng khi: API cho clients có nhu cầu data khác nhau (mobile vs web), BFF pattern

### Webhook — Async Callback

Thay vì client poll liên tục, server gọi lại client khi có event:

```
Client đăng ký: POST /webhooks { url: "https://myapp.com/hooks", events: ["order.paid"] }
Server: khi order paid → POST https://myapp.com/hooks { event: "order.paid", data: {...} }
```

**Best practices:**
- Retry với exponential backoff nếu client trả lỗi
- Gửi signature (HMAC) để client verify request đến từ server thật
- Idempotency key trong payload
- Timeout ngắn (< 5s) — xử lý async ở consumer

### API Versioning

**URL versioning (phổ biến nhất):**
```
/api/v1/users  → version 1
/api/v2/users  → version 2
→ Dễ hiểu, dễ test, nhưng URL không RESTful thuần túy
```

**Header versioning:**
```
GET /api/users
Accept-Version: v2
→ URL sạch, nhưng khó test bằng browser
```

**Quy tắc versioning:**
- Chỉ tạo version mới khi breaking change (xóa field, đổi type)
- Maintain ≥2 versions cùng lúc cho clients migrate
- Thông báo deprecation ít nhất 6 tháng trước sunset
- Thêm field mới thường không cần version mới nếu client cũ bỏ qua field lạ

---

[← 14. Mở rộng hệ thống](./14-scaling-lb-cache-queue.md) | [16. Idempotency & Locking →](./16-idempotency-locking.md)
