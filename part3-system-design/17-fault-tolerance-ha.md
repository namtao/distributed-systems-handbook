[← Trang chủ](../README.md) | **Phần III — System Design**

---

## 17. Fault Tolerance & High Availability

> **TL;DR:** Fault Tolerance và High Availability là hai mục tiêu khác nhau — HA giảm downtime, FT cố gắng để hệ thống tiếp tục phục vụ đúng dù một phần bị lỗi. Các pattern cốt lõi gồm Circuit Breaker (tránh cascade failure), Retry với Exponential Backoff (tránh retry storm), Bulkhead (cô lập tài nguyên) và Graceful Degradation (tắt tính năng phụ, giữ core). Chỉ số MTBF, MTTR, RTO, RPO giúp đo lường và đặt mục tiêu cụ thể.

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

**Retry với Exponential Backoff:** Thất bại → chờ ngắn → thất bại → chờ lâu hơn, thêm jitter ngẫu nhiên. Retry chỉ nên dùng cho lỗi tạm thời và operation idempotent; retry mù trên payment/create-order có thể tạo side effect trùng.

**Bulkhead:** Cô lập resources cho từng phần — thread pool riêng cho mỗi service dependency. Nếu service A chậm → chỉ thread pool của A bị ảnh hưởng, không lan sang B.

**Graceful Degradation:** Khi một phần lỗi → tắt tính năng đó, tiếp tục serve tính năng cốt lõi.

### Ví dụ: Trang checkout gọi nhiều dependency

```
Checkout API
├── Inventory Service
├── Payment Gateway
├── Coupon Service
└── Recommendation Service
```

Không phải dependency nào cũng quan trọng như nhau:
- Inventory và Payment là **critical path**: lỗi thì không nên tạo đơn thành công.
- Coupon có thể cho user retry hoặc bỏ áp mã sau.
- Recommendation có thể tắt hẳn, checkout vẫn phải chạy.

Fault tolerance tốt là biết **cái gì phải đúng**, **cái gì có thể degrade**, và **cái gì phải fail fast**.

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
| Mục tiêu | Giảm tối đa downtime | Tiếp tục phục vụ đúng trong fault model đã định nghĩa |
| Downtime khi sự cố | Vài giây đến phút | Gần như 0 với lỗi đã dự đoán |
| Chi phí | Vừa phải | Rất cao |
| Ví dụ | Website ecommerce | Hệ thống điều khiển bay |

Nói chính xác hơn: HA tập trung vào **khôi phục nhanh** sau lỗi; fault tolerance tập trung vào **tiếp tục hoạt động đúng** khi một thành phần lỗi. Không có hệ thống thực tế nào chịu được mọi loại lỗi vô hạn; luôn phải định nghĩa fault model trước, ví dụ "chịu được 1 AZ down" hoặc "chịu được 2/5 nodes crash".

### Chỉ số đánh giá

| Chỉ số | Ý nghĩa | Mục tiêu |
|--------|---------|---------|
| **SLA** | Cam kết uptime với khách hàng | Ký kết rõ ràng |
| **MTBF** | Trung bình bao lâu xảy ra 1 sự cố | Càng cao càng tốt |
| **MTTR** | Trung bình bao lâu phục hồi | Càng thấp càng tốt |
| **RTO** | Recovery Time Objective — tối đa bao lâu có thể downtime | Kinh doanh quyết định |
| **RPO** | Recovery Point Objective — tối đa bao nhiêu data có thể mất | Kinh doanh quyết định |

### Checklist thiết kế HA

1. Single point of failure nằm ở đâu: load balancer, database, Redis, queue, DNS?
2. Health check có phân biệt process sống và service sẵn sàng nhận traffic không?
3. Timeout của service A có nhỏ hơn timeout của caller không?
4. Retry có backoff + jitter và giới hạn số lần không?
5. Có DLQ cho message xử lý lỗi lặp lại không?
6. Failover đã được test thật chưa, hay chỉ nằm trên diagram?

---

[← 16. Idempotency & Locking](./16-idempotency-locking.md) | [18. Bảo mật →](./18-security.md)
