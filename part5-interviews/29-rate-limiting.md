[← Trang chủ](../README.md) | **Phần V — Topics chuyên sâu & Interview**

## 29. Rate Limiting

> **TL;DR:** Rate limiting kiểm soát số requests/client trong khoảng thời gian để bảo vệ hệ thống khỏi abuse và DDoS. Sliding Window Counter là thuật toán tốt nhất trong thực tế. Dùng Redis INCR + EXPIRE cho implementation đơn giản, hiệu quả. Áp dụng theo nhiều tầng: CDN → API Gateway → Service.

Kiểm soát số requests/client trong khoảng thời gian. Mục đích: bảo vệ khỏi abuse, DDoS, đảm bảo fair usage.

### Thuật toán

**Token Bucket:** Bucket chứa tối đa N tokens. Mỗi giây thêm R tokens. Mỗi request dùng 1 token. Hết token → reject.
- Cho phép **burst** (dùng hết tokens tích lũy)
- Phổ biến nhất (AWS API Gateway dùng)

**Leaky Bucket:** Requests vào bucket, "nhỏ giọt" ra ở tốc độ cố định. Bucket đầy → reject.
- Output rate tuyệt đối ổn định
- Không cho phép burst

**Fixed Window Counter:** Đếm trong mỗi window (1 phút). Reset về 0 ở đầu window mới.
- Vấn đề **boundary attack:** Gửi N request cuối window + N request đầu window = 2N trong 1 giây.

**Sliding Window Counter (Tốt nhất thực tế):**
```
rate = prev_window_count × overlap_ratio + current_window_count
```
- Gần chính xác như sliding log, dùng ít memory

### Implementation với Redis

```
Request đến → Redis INCR "rate:{user_id}:{minute}" → 1
                      EXPIRE "rate:{user_id}:{minute}" → 60s
              Count > limit? → Reject 429
```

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
- Pipeline INCR + EXPIRE trong 1 round trip (Lua script cho atomicity)

---

[← Trang chủ](../README.md) | [30. Real-time Communication →](./30-realtime-communication.md)
