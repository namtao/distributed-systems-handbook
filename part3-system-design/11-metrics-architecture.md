[← Trang chủ](../README.md) | **Phần III — System Design**

---

## 11. Chỉ số nền tảng & Kiến trúc tổng quan

> **TL;DR:** Mọi hệ thống phân tán đều được đánh giá qua 5 chỉ số cốt lõi: Latency, Throughput, Availability, Reliability và Scalability. Kiến trúc điển hình gồm nhiều tầng — CDN, Load Balancer, App Servers stateless, Cache, Database với replicas và Message Queue. Hiểu rõ từng thành phần và vai trò của nó là nền tảng để thiết kế hệ thống lớn. Latency và Throughput không đồng nghĩa với nhau — server nhanh chưa chắc phục vụ được nhiều người dùng đồng thời.

### 5 Chỉ số cốt lõi

| Chỉ số | Mô tả | Đo bằng |
|--------|-------|---------|
| **Latency** | Thời gian request → response | P50, P95, P99 (ms) |
| **Throughput** | Số requests xử lý được/giây | RPS, QPS |
| **Availability** | % thời gian hệ thống hoạt động | Uptime %, SLA |
| **Reliability** | Hoạt động đúng, không mất data | Error rate, MTBF |
| **Scalability** | Xử lý tốt khi tải tăng | Cost per request at scale |

**Availability table:**
| Uptime | Downtime/năm |
|--------|------------|
| 99% | ~87 giờ |
| 99.9% | ~8.7 giờ |
| 99.99% | ~53 phút |
| 99.999% | ~5 phút |

> **Latency ≠ Throughput:** Server phản hồi nhanh (10ms) nhưng chỉ xử lý 10 users đồng thời thì throughput vẫn thấp.

**Đừng chỉ nhìn average:** P95/P99 quan trọng hơn mean latency vì user thật thường gặp tail latency khi cache miss, GC pause, lock contention, hoặc downstream chậm. Một service có average 50ms nhưng P99 2s vẫn tạo trải nghiệm tệ.

**Golden Signals (SRE):**
- **Latency:** request mất bao lâu?
- **Traffic:** hệ thống đang nhận bao nhiêu request?
- **Errors:** bao nhiêu request thất bại hoặc trả sai?
- **Saturation:** tài nguyên còn dư không, hay queue/thread/CPU đã đầy?

**USE method cho resource:** với CPU, memory, disk, network hãy nhìn Utilization, Saturation, Errors. CPU 70% chưa chắc xấu; queue đầy và request timeout mới là tín hiệu đáng lo.

**Ví dụ SLI/SLO đơn giản:**
| User journey | SLI | SLO gợi ý |
|--------------|-----|----------|
| Login | Tỷ lệ request thành công | 99.9% thành công trong 30 ngày |
| Search | P95 latency | < 300ms |
| Checkout | Error rate + duplicate charge | Error < 0.1%, duplicate charge = 0 |
| Upload file | Completion rate | 99% upload < 60s cho file < 100MB |

### Kiến trúc tổng quan điển hình

```
User (Browser/App)
        ↓
   [CDN] ← static assets
        ↓
   [Load Balancer]
       / | \
    [App] [App] [App]  ← Stateless application servers
       ↘  ↓  ↙
    [Cache (Redis)]   ← Giảm tải DB
        ↓
  [Primary DB] → [Read Replicas]
        ↓
  [Message Queue] → [Background Workers]
```

**Các thành phần:**
- **Web Server (Nginx):** Serve static files, reverse proxy
- **App Server (Flask/Django/Node):** Business logic
- **Database:** Lưu dữ liệu lâu dài
- **Cache (Redis):** Tốc độ RAM, tránh query DB mỗi lần
- **CDN:** Static assets từ edge server gần user
- **Message Queue:** Giao tiếp bất đồng bộ, smooth spikes

Không phải hệ thống nào cũng cần đủ mọi thành phần ngay từ đầu. Một app nhỏ có thể bắt đầu với app server + database; cache, queue, replica, CDN được thêm khi có bottleneck hoặc requirement rõ.

### Failure Modes cần nghĩ ngay từ đầu

| Thành phần | Lỗi thường gặp | Cách giảm rủi ro |
|------------|----------------|------------------|
| CDN | Cache stale, purge chậm | Versioned assets, cache-control rõ ràng |
| Load Balancer | Health check sai | Separate readiness/liveness checks |
| App Server | Memory leak, thread pool full | Autoscaling, timeouts, bulkhead |
| Cache | Stampede, eviction, stale data | TTL jitter, stale-while-revalidate, cache metrics |
| Database | Slow query, connection exhaustion | Index đúng, connection pool, query timeout |
| Queue | Consumer lag, poison message | DLQ, retry policy, lag alert |

**Rule of thumb:** Mỗi boundary network cần timeout. Mỗi retry cần backoff + jitter. Mỗi queue cần metric consumer lag. Mỗi cache cần strategy khi miss và khi stale.

### Đọc thêm

- Google SRE Book — Service Level Objectives.
- Martin Fowler — Circuit Breaker.
- Brendan Gregg — USE Method: utilization, saturation, errors.

---

[← Trang chủ](../README.md) | [12. Consistency Models →](./12-consistency-models.md)
