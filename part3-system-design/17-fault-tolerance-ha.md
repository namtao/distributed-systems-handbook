[← Trang chủ](../README.md) | **Phần III — System Design**

---

## 17. Fault Tolerance & High Availability

> **TL;DR:** Fault Tolerance và High Availability là hai mục tiêu khác nhau — HA giảm downtime xuống vài giây, FT loại bỏ downtime hoàn toàn (và tốn kém hơn nhiều). Các pattern cốt lõi gồm Circuit Breaker (tránh cascade failure), Retry với Exponential Backoff (tránh retry storm), Bulkhead (cô lập tài nguyên) và Graceful Degradation (tắt tính năng phụ, giữ core). Chỉ số MTBF, MTTR, RTO, RPO giúp đo lường và đặt mục tiêu cụ thể.

### Chiến lược

**Redundancy:** Không để trứng vào một giỏ. Chạy nhiều instances của mỗi thành phần quan trọng.

**Failover:** Tự động chuyển sang node dự phòng khi node chính chết.

**Circuit Breaker:**
```
[CLOSED] → request bình thường
           ↓ nếu tỉ lệ lỗi > threshold
[OPEN]   → reject ngay, không gọi downstream (tránh cascade)
           ↓ sau timeout
[HALF-OPEN] → thử 1 request
              ↓ nếu thành công → CLOSED
              ↓ nếu thất bại  → OPEN lại
```

**Retry với Exponential Backoff:** Thất bại → chờ 2s → thất bại → chờ 4s → chờ 8s... Tránh retry storm.

**Bulkhead:** Cô lập resources cho từng phần — thread pool riêng cho mỗi service dependency. Nếu service A chậm → chỉ thread pool của A bị ảnh hưởng, không lan sang B.

**Graceful Degradation:** Khi một phần lỗi → tắt tính năng đó, tiếp tục serve tính năng cốt lõi.

### Chọn Pattern nào?

```
Downstream service chậm/lỗi?
├── Lỗi thỉnh thoảng → Retry với exponential backoff
├── Lỗi nhiều (> 50%) → Circuit Breaker (OPEN)
├── Resource contention → Bulkhead (thread pool isolation)
└── Cần serve partial response → Graceful Degradation
```

### High Availability vs Fault Tolerance

| | High Availability | Fault Tolerance |
|-|------------------|----------------|
| Mục tiêu | Giảm tối đa downtime | Loại bỏ hoàn toàn downtime |
| Downtime khi sự cố | Vài giây đến phút | Gần như 0 |
| Chi phí | Vừa phải | Rất cao |
| Ví dụ | Website ecommerce | Hệ thống điều khiển bay |

### Chỉ số đánh giá

| Chỉ số | Ý nghĩa | Mục tiêu |
|--------|---------|---------|
| **SLA** | Cam kết uptime với khách hàng | Ký kết rõ ràng |
| **MTBF** | Trung bình bao lâu xảy ra 1 sự cố | Càng cao càng tốt |
| **MTTR** | Trung bình bao lâu phục hồi | Càng thấp càng tốt |
| **RTO** | Recovery Time Objective — tối đa bao lâu có thể downtime | Kinh doanh quyết định |
| **RPO** | Recovery Point Objective — tối đa bao nhiêu data có thể mất | Kinh doanh quyết định |

---

[← 16. Idempotency & Locking](./16-idempotency-locking.md) | [18. Bảo mật →](./18-security.md)
