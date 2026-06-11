[← Trang chủ](../README.md) | **Phần V — Topics chuyên sâu & Interview**

## 29. Rate Limiting

> **TL;DR:** Rate limiting kiểm soát số requests/client trong khoảng thời gian để bảo vệ hệ thống khỏi abuse và DDoS. Token Bucket phù hợp khi cho phép burst, Sliding Window Counter là default tốt khi muốn giới hạn mượt hơn Fixed Window. Dùng Redis với thao tác atomic/Lua script cho implementation đơn giản, hiệu quả. Áp dụng theo nhiều tầng: CDN → API Gateway → Service.

Kiểm soát số requests/client trong khoảng thời gian. Mục đích: bảo vệ khỏi abuse, DDoS, đảm bảo fair usage.

Rate limiting không thay thế WAF/CDN/DDoS protection, nhưng là lớp phòng thủ quan trọng để bảo vệ API và tài nguyên đắt như login, search, payment, SMS/email.

### Thuật toán

**Token Bucket:** Bucket chứa tối đa N tokens. Mỗi giây thêm R tokens. Mỗi request dùng 1 token. Hết token → reject.
- Cho phép **burst** (dùng hết tokens tích lũy)
- Phổ biến nhất (AWS API Gateway dùng)

**Leaky Bucket:** Requests vào bucket, "nhỏ giọt" ra ở tốc độ cố định. Bucket đầy → reject.
- Output rate tuyệt đối ổn định
- Không cho phép burst

**Fixed Window Counter:** Đếm trong mỗi window (1 phút). Reset về 0 ở đầu window mới.
- Vấn đề **boundary attack:** Gửi N request cuối window + N request đầu window = 2N trong 1 giây.

**Sliding Window Counter (Default tốt trong nhiều hệ thống):**
```
rate = prev_window_count × overlap_ratio + current_window_count
```
- Gần chính xác như sliding log, dùng ít memory

| Thuật toán | Khi dùng |
|-----------|----------|
| Token Bucket | Cho phép burst ngắn, API public |
| Leaky Bucket | Muốn output rate đều, bảo vệ downstream yếu |
| Fixed Window | Đơn giản, chấp nhận boundary spike |
| Sliding Window Counter | Cân bằng giữa độ chính xác và memory |

### Implementation với Redis

```
Request đến → Redis INCR "rate:{user_id}:{minute}" → count
                      nếu count == 1 thì EXPIRE key
              Count > limit? → Reject 429
```

`INCR` và `EXPIRE` nên nằm trong Lua script hoặc transaction để tránh case process crash sau `INCR` nhưng trước `EXPIRE`, làm key sống mãi. Với Sliding Window Counter, script thường đọc cả current window và previous window rồi tính weighted count.

**Tầng áp dụng:**
```
Client → CDN (global limit) → API Gateway (per-route limit) → Service (per-user limit)
```

### Distributed Rate Limiting (Multi-server)

Vấn đề: Sliding window counter lưu trong 1 Redis node — nếu dùng nhiều API servers:
- Server 1 và Server 2 đều nhận request của user X
- Mỗi server đọc Redis độc lập → count đúng (vì dùng cùng Redis key)
- Nhưng: nếu Redis down → fail open hay fail close?

**Giải pháp thực tế:**
```
Fail open: Nếu Redis không available → allow request (giữ availability)
Fail close: Nếu Redis không available → reject request (giữ safety)

Chọn fail open cho UX-critical (search, read operations)
Chọn fail close cho safety-critical (payment, auth attempts)
```

**Redis Cluster rate limiting:**
- Hash user_id → đến đúng Redis node
- Không cần cross-node coordination
- Dùng Lua script để `INCR`, set TTL, đọc previous window và quyết định allow/reject một cách atomic

### Thiết kế key và limit

Rate limit thường cần nhiều chiều:

```
Per IP:        chống bot đơn giản
Per user:      fair usage sau khi login
Per API key:   giới hạn khách hàng/tenant
Per route:     /login chặt hơn /feed
Global limit:  bảo vệ toàn hệ thống khi traffic spike
```

Response nên trả `429 Too Many Requests` kèm `Retry-After` nếu client có thể retry sau.

### Pitfalls

- Chỉ limit theo IP: nhiều user sau NAT chung IP có thể bị ảnh hưởng.
- Chỉ limit ở app server local memory: nhiều app servers → mỗi server đếm riêng → vượt limit tổng.
- Fail close mọi endpoint khi Redis lỗi: hệ thống có thể tự gây outage.
- Không có observability: không biết đang block abuse hay block user thật.

---

[← Trang chủ](../README.md) | [30. Real-time Communication →](./30-realtime-communication.md)
