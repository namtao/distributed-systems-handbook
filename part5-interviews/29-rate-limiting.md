[← Trang chủ](../README.md) | **Phần V — Topics chuyên sâu & Interview**

## 29. Rate Limiting

> **TL;DR:** Rate limiting giới hạn request theo user/IP/API key/tenant để bảo vệ hệ thống khỏi abuse, brute force và overload. Token bucket cho phép burst ngắn. Leaky bucket làm output đều hơn. Fixed window đơn giản nhưng có boundary spike. Sliding window/log chính xác hơn nhưng tốn memory hơn. Trong distributed system, cần store chung như Redis hoặc rate limiter ở gateway/CDN; nếu store lỗi phải chọn fail open hay fail close theo mức rủi ro endpoint.

Rate limiting không thay thế WAF, CDN hoặc DDoS protection, nhưng là lớp quan trọng để bảo vệ API và tài nguyên đắt.

### Rate limit dùng để làm gì?

- Chống brute force login/OTP.
- Giới hạn API public theo plan.
- Bảo vệ endpoint đắt như search/report/export.
- Giảm blast radius khi client bug gửi request quá nhiều.
- Fair usage giữa tenants/users.

### Thuật toán

| Thuật toán | Cách nghĩ | Hợp khi | Điểm đau |
|-----------|-----------|---------|----------|
| **Fixed window** | Đếm request trong từng window cố định | Đơn giản | Boundary spike |
| **Sliding log** | Lưu timestamp từng request | Chính xác | Tốn memory khi traffic lớn |
| **Sliding window counter** | Ước lượng bằng current + previous window | Cân bằng memory/độ chính xác | Không chính xác tuyệt đối |
| **Token bucket** | Token refill theo tốc độ, request tiêu token | Cho phép burst | Cần tính refill đúng |
| **Leaky bucket** | Queue rò ra tốc độ cố định | Bảo vệ downstream cần rate đều | Không linh hoạt với burst |

### Fixed window boundary problem

```
Limit: 100 req/min

12:00:59 -> 100 requests
12:01:00 -> 100 requests

Trong 1 giây có thể có 200 requests
```

Nếu endpoint nhạy cảm, fixed window có thể quá thô.

### Token bucket

```
capacity = 100 tokens
refill = 10 tokens/second
request cost = 1 token

Nếu bucket còn token -> allow
Nếu hết token -> reject/throttle
```

Token bucket hợp cho API public vì cho phép burst ngắn nhưng vẫn giới hạn tốc độ trung bình.

### Redis implementation

Redis thường được dùng vì atomic operations và latency thấp.

Fixed window đơn giản:

```
key = rate:{user_id}:{minute}
INCR key
EXPIRE key nếu mới tạo
count > limit -> 429
```

`INCR` và `EXPIRE` nên nằm trong Lua script/transaction để tránh key không có TTL nếu process crash giữa hai lệnh.

Sliding window counter thường đọc current window và previous window, sau đó tính weighted count.

### Distributed rate limiting

Nếu mỗi app server tự đếm trong memory:

```
Server A allow 100 req/min
Server B allow 100 req/min
Server C allow 100 req/min

Tổng có thể thành 300 req/min
```

Cần một điểm đếm chung:

- CDN/edge rate limit.
- API gateway.
- Redis/cluster store.
- Service-level limiter cho endpoint đặc biệt.

### Fail open vs fail close

Khi Redis/rate-limit store lỗi:

| Cách | Nghĩa | Hợp khi |
|------|------|---------|
| **Fail open** | Cho request đi qua | Endpoint đọc/UX quan trọng, abuse không quá nguy hiểm |
| **Fail close** | Reject request | Login, payment, OTP, endpoint dễ abuse |
| **Local fallback** | Dùng limiter local tạm thời | Cân bằng availability và protection |

Không có default đúng cho mọi endpoint.

### Key design

Rate limit thường cần nhiều chiều:

```
Per IP
Per user
Per API key
Per tenant
Per route
Global system limit
```

Ví dụ:

| Endpoint | Limit dimension |
|----------|-----------------|
| Login | IP + username/account |
| OTP/SMS | phone/user + global provider quota |
| Search | user/API key + route |
| Payment | user/account + risk score |
| Public API | API key/tenant + plan |

### Response contract

Trả `429 Too Many Requests`.

Có thể thêm headers:

```http
Retry-After: 30
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 0
X-RateLimit-Reset: 1710000000
```

Header cụ thể tùy API, nhưng client cần biết có nên retry không và khi nào.

### Pitfalls

- Chỉ limit theo IP: NAT/proxy có thể làm nhiều user bị chung quota.
- Không limit login/OTP/password reset.
- Không có global limit khi downstream provider có quota.
- App server local limiter trong hệ nhiều instance.
- Fail close toàn bộ API khi Redis lỗi.
- Không đo số request bị limit, không biết block abuse hay user thật.

### Checklist

- [ ] Limit theo dimension nào: IP, user, tenant, API key?
- [ ] Thuật toán có cho burst không?
- [ ] Endpoint này fail open hay fail close?
- [ ] Redis/script operation có atomic không?
- [ ] Có global/provider quota không?
- [ ] Response `429` có `Retry-After` không?
- [ ] Có metrics cho allowed/blocked/throttled không?

### Kết luận

Rate limiting là control về fairness và overload. Thiết kế tốt phải theo từng endpoint: login khác search, payment khác feed. Đừng chỉ đặt một limit toàn hệ thống rồi coi là xong.

---

[← 28. Architecture Decision Making](../part4-advanced-architecture/28-architecture-decisions.md) | [30. Real-time Communication →](./30-realtime-communication.md)
