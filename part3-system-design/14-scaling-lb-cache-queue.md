[← Trang chủ](../README.md) | **Phần III — System Design**

---

## 14. Mở rộng hệ thống: LB, Cache, Queue

> **TL;DR:** Ba trụ cột mở rộng hệ thống là Load Balancer (phân phối traffic), Cache (giảm tải DB bằng bộ nhớ nhanh) và Message Queue (tách coupling và điều hòa tải spike). Cache Stampede là vấn đề nguy hiểm khi nhiều requests cùng miss cache — cần dùng mutex, probabilistic early expiration hoặc stale-while-revalidate để xử lý. Backpressure từ queue là tín hiệu cần scale consumer hoặc throttle producer.

### Load Balancer

Phân phối requests đến nhiều servers, tránh overload.

**Thuật toán:**

| Thuật toán | Mô tả | Dùng khi |
|-----------|--------|---------|
| Round Robin | Lần lượt từng server | Servers có năng lực đều |
| Least Connections | Ưu tiên server ít connection nhất | Request time không đều |
| IP Hash | Hash IP → server cố định | Cần session stickiness |
| Weighted RR | Server mạnh hơn nhận nhiều request | Servers có năng lực khác nhau |

**L4 vs L7:**

| | L4 (Transport) | L7 (Application) |
|-|---------------|-----------------|
| Hiểu được | IP, Port | URL, Headers, Cookie, Body |
| Tốc độ | ✅ Nhanh | Chậm hơn |
| Routing | Đơn giản | Content-based |
| Dùng khi | TCP chung, game server | Web app, API, sticky session |

### Caching

**Các tầng cache:**
```
Browser cache → CDN cache → Reverse proxy (Nginx) → App cache (Redis) → DB buffer pool
```

**Chiến lược:**

| Chiến lược | Cách hoạt động | Phù hợp |
|-----------|---------------|---------|
| **Cache-Aside** (Lazy) | Miss → query DB → store cache | Phổ biến nhất, đọc nhiều |
| **Write-Through** | Ghi DB và cache trong cùng write path | Muốn cache được cập nhật ngay sau write |
| **Write-Back** | Ghi cache trước, DB theo batch | Ghi rất nhiều, chấp nhận risk |
| **Refresh-Ahead** | Tự làm mới trước khi expire | Predictable traffic |

> **Cache stale** là vấn đề khó nhất: *"Hai việc khó nhất trong lập trình: đặt tên biến và cache invalidation."*

**Khi nào KHÔNG nên dùng Cache:**
```
❌ Data thay đổi liên tục và yêu cầu chính xác tuyệt đối (real-time inventory trước thanh toán)
   → Cache TTL bất kỳ đều có thể tạo stale data không chấp nhận được

❌ Data mang tính cá nhân + thay đổi thường xuyên (session state)
   → Dùng Redis trực tiếp làm data store, không phải cache layer

❌ Tính toán không tốn kém (simple lookup trên bảng nhỏ < 10K rows)
   → DB index đủ nhanh, thêm cache chỉ tăng complexity

❌ Strong consistency bắt buộc (số dư tài khoản ngân hàng, inventory check trước thanh toán)
   → Read directly từ DB với appropriate isolation level

❌ Data access pattern ngẫu nhiên, không có "hot data"
   → Cache hit rate thấp → overhead cache > lợi ích
```

**Cache eviction policies:**
- **LRU (Least Recently Used):** Xóa item ít dùng nhất gần đây — phổ biến nhất
- **LFU (Least Frequently Used):** Xóa item dùng ít lần nhất
- **TTL:** Tự động expire sau N giây

### Message Queue

**Khi nào dùng:**
- Tác vụ nặng không cần response ngay (xử lý video, gửi email hàng loạt)
- Điều hòa tải khi có spike (flash sale)
- Giao tiếp giữa microservices không cần phản hồi tức thì

| Hệ thống | Đặc điểm | Dùng cho |
|---------|---------|---------|
| **RabbitMQ** | Reliability cao, routing linh hoạt | Task queue, background jobs |
| **Apache Kafka** | Throughput cao, lưu lịch sử, replay | Event streaming, CDC, analytics |
| **AWS SQS** | Managed, dễ dùng | Cloud-native, serverless |

**Backpressure:** Consumer chậm hơn producer → queue đầy → hệ thống nghẹt. Giải pháp: giới hạn producer hoặc tăng consumers.

### Cache Stampede (Thundering Herd)

**Vấn đề:**
```
Cache expire lúc 12:00:00
→ 10,000 requests đến cùng lúc
→ Tất cả cache miss → đổ vào DB cùng lúc → DB sập

Cache stampede = cache miss đồng thời của nhiều requests
```

**Giải pháp:**

*Mutex/Lock:*
```python
def get_data(key):
    value = cache.get(key)
    if value:
        return value

    # Acquire lock
    if cache.set(f"lock:{key}", "1", nx=True, ex=5):
        try:
            value = db.query(key)
            cache.set(key, value, ex=3600)
        finally:
            cache.delete(f"lock:{key}")
        return value
    else:
        # Lock bị giữ → chờ và retry
        time.sleep(0.1)
        return get_data(key)
```

*Probabilistic Early Expiration (tốt hơn):*
```python
# Bắt đầu refresh sớm TRƯỚC khi expire
# Không cần lock, không cần retry
# Random variation → tránh tất cả refresh cùng lúc
remaining_ttl = cache.ttl(key)
should_refresh = remaining_ttl < 60 and random() < (1.0 / remaining_ttl)
```

*Stale-While-Revalidate:*
```
Cache expire → trả dữ liệu cũ ngay + background refresh
→ Không stampede, user thấy dữ liệu (có thể cũ vài giây)
→ HTTP header: Cache-Control: max-age=300, stale-while-revalidate=60
```

**Cache Warming:** Trước khi deploy version mới hoặc sau restart → pre-populate cache với dữ liệu hot nhất → tránh cold start.

---

[← 13. Cơ sở dữ liệu](./13-database-selection.md) | [15. API Design →](./15-api-design.md)
