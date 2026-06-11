[← Trang chủ](../README.md) | **Phần III — System Design**

---

## 14. Mở rộng hệ thống: Load Balancer, Cache, Queue

> **TL;DR:** Load balancer giúp phân phối traffic và loại node lỗi khỏi đường request. Cache giảm latency và tải cho backend nhưng tạo vấn đề stale data, invalidation và stampede. Queue tách xử lý async, hấp thụ spike và tạo backpressure rõ ràng, nhưng làm hệ thống eventual hơn và cần retry/DLQ/idempotency. Ba công cụ này giúp scale, nhưng chỉ hiệu quả khi dùng đúng bottleneck.

Đừng thêm load balancer, cache hoặc queue chỉ vì diagram nhìn "xịn". Hãy hỏi:

- Bottleneck hiện tại là CPU app, DB, network hay external API?
- Request có cần trả lời đồng bộ không?
- Dữ liệu có được phép stale không?
- Nếu xử lý lặp lại, có idempotent không?

### 1. Load Balancer

Load balancer nhận traffic và chuyển tới backend healthy.

```
Client -> Load Balancer -> App 1
                      \-> App 2
                      \-> App 3
```

Vai trò:

- Phân phối request.
- Health check backend.
- TLS termination nếu cần.
- Routing theo host/path/header ở L7.
- Giảm blast radius khi một node lỗi.

### L4 vs L7

| | L4 | L7 |
|-|----|----|
| Dựa trên | IP, port, TCP/UDP | HTTP host/path/header/cookie |
| Hiểu request body/app semantics | Không | Có thể |
| Tốc độ/overhead | Thường nhẹ hơn | Nhiều logic hơn |
| Dùng khi | TCP generic, performance cao | Web/API routing, canary, auth, header routing |

### Thuật toán phân phối

| Thuật toán | Hợp khi | Lưu ý |
|------------|---------|------|
| **Round robin** | Backend tương đối giống nhau | Không xét request dài/ngắn |
| **Weighted round robin** | Backend khác capacity | Cần weight đúng |
| **Least connections** | Request duration lệch nhiều | Connection không luôn phản ánh CPU |
| **Consistent hash/IP hash** | Cần stickiness | Có thể tạo lệch tải |
| **Latency/health-aware** | Backend performance thay đổi | Cần metric đáng tin |

Session stickiness là giải pháp tạm nếu app còn stateful. Về lâu dài, app server stateless thường dễ scale và failover hơn.

### Health check

Phân biệt:

- **Liveness:** process còn sống không?
- **Readiness:** process đã sẵn sàng nhận traffic chưa?

Một app có thể sống nhưng không ready vì chưa connect DB, đang warm cache hoặc đang migrate. Health check quá nông có thể route traffic vào instance chưa sẵn sàng.

### 2. Cache

Cache lưu dữ liệu đọc nhiều ở nơi nhanh hơn hoặc gần user hơn.

```
Browser cache
  -> CDN
  -> reverse proxy
  -> app/local cache
  -> Redis/Memcached
  -> database buffer cache
```

Cache giúp:

- Giảm latency.
- Giảm tải database/downstream.
- Hấp thụ traffic spike với dữ liệu hot.

Nhưng cache cũng tạo:

- Stale data.
- Invalidation complexity.
- Stampede khi nhiều request miss cùng lúc.
- Consistency bug nếu dùng sai flow.

### Cache patterns

| Pattern | Cách làm | Hợp khi |
|---------|----------|---------|
| **Cache-aside** | App đọc cache; miss thì đọc DB rồi set cache | Phổ biến, read-heavy |
| **Read-through** | Cache layer tự load từ DB | Muốn app đơn giản hơn |
| **Write-through** | Ghi cache và storage trong write path | Muốn cache mới ngay sau write |
| **Write-back/behind** | Ghi cache trước, flush storage sau | Write-heavy, chấp nhận rủi ro mất dữ liệu nếu cache lỗi |
| **Refresh-ahead** | Refresh key nóng trước khi expire | Traffic dự đoán được |

Cache-aside thường là mặc định dễ bắt đầu nhất.

### Khi không nên cache

- Dữ liệu yêu cầu chính xác tuyệt đối ngay tại thời điểm đọc, ví dụ số dư hoặc inventory trước khi charge.
- Hit rate thấp vì access pattern quá ngẫu nhiên.
- Query DB đã đủ nhanh và không phải bottleneck.
- Invalidation phức tạp hơn lợi ích.
- Dữ liệu nhạy cảm nếu cache layer chưa có access control/TTL/encryption phù hợp.

### Cache invalidation

Cách phổ biến:

- TTL ngắn.
- Xóa key khi write.
- Versioned key, ví dụ `profile:{user_id}:v2`.
- Event-based invalidation qua queue/CDC.
- Stale-while-revalidate nếu stale ngắn chấp nhận được.

Không có cách nào miễn phí. TTL đơn giản nhưng stale; invalidation theo event nhanh hơn nhưng có thể mất event hoặc xử lý trễ.

### Cache stampede

Stampede xảy ra khi một key hot expire và nhiều request cùng miss.

```
Key hot expire
10,000 request cùng miss
10,000 request cùng query DB
DB quá tải
```

Cách giảm:

| Cách | Ý tưởng |
------|---------|
| **Mutex/singleflight** | Chỉ một request rebuild cache, request khác chờ/dùng stale |
| **TTL jitter** | Thêm random vào TTL để key không expire cùng lúc |
| **Stale-while-revalidate** | Trả dữ liệu cũ, refresh nền |
| **Early refresh** | Refresh key nóng trước khi hết hạn |
| **Cache warming** | Nạp key hot trước deploy/sự kiện lớn |

Ví dụ singleflight đơn giản:

```python
def get_product(product_id):
    key = f"product:{product_id}"
    cached = cache.get(key)
    if cached is not None:
        return cached

    with singleflight_lock(key):
        cached = cache.get(key)
        if cached is not None:
            return cached

        value = db.get_product(product_id)
        cache.set(key, value, ttl=300 + random_jitter())
        return value
```

Production cần lock timeout, fallback stale và bảo vệ khi DB lỗi.

### 3. Message Queue

Queue tách producer và consumer.

```
API -> Queue -> Worker
```

Hợp khi:

- Tác vụ không cần trả kết quả ngay: email, video processing, report.
- Cần hấp thụ spike.
- Cần retry khi downstream lỗi.
- Cần fan-out event cho nhiều consumer.

Không hợp khi:

- User cần kết quả ngay trong request.
- Operation phải commit đồng bộ cùng transaction mà không có outbox.
- Consumer không idempotent.

### Queue vs Log

| | Queue/task broker | Log/event stream |
|-|-------------------|------------------|
| Ví dụ | RabbitMQ, SQS | Kafka, Pulsar |
| Mô hình | Message thường được consume/ack rồi biến mất khỏi queue active | Event lưu theo retention, consumer track offset |
| Hợp khi | Background jobs, command/task | Event streaming, replay, CDC |
| Ordering | Tùy queue/group | Thường theo partition |

Ranh giới không tuyệt đối, nhưng mental model khác nhau: task queue để "làm việc này", event log để "sự kiện này đã xảy ra".

### Retry, DLQ và backpressure

Queue cần policy rõ:

- Retry bao nhiêu lần?
- Backoff thế nào?
- Message lỗi liên tục đưa vào DLQ không?
- Consumer có idempotent không?
- Có timeout xử lý message không?
- Có metric consumer lag không?

Backpressure là tín hiệu consumer không theo kịp producer.

```
Producer: 10,000 msg/s
Consumer: 2,000 msg/s
Lag tăng liên tục
```

Cách xử lý:

- Scale consumer nếu partition/concurrency cho phép.
- Throttle producer.
- Batch processing.
- Tối ưu bottleneck downstream.
- Tách topic/queue theo priority.

### Checklist

- [ ] Load balancer health check có đúng readiness không?
- [ ] App server có stateless không?
- [ ] Cache hit rate có đủ cao không?
- [ ] Dữ liệu cache stale bao lâu thì chấp nhận được?
- [ ] Có chống cache stampede không?
- [ ] Queue consumer có idempotent không?
- [ ] Retry có backoff và DLQ không?
- [ ] Consumer lag có alert không?
- [ ] Queue có làm user flow trở thành eventual không, và UX đã xử lý chưa?

### Kết luận

Load balancer giải quyết phân phối traffic và failover ở tầng request. Cache giải quyết read latency/tải nhưng đổi bằng consistency complexity. Queue giải quyết async/backpressure nhưng đổi bằng eventual consistency và retry complexity. Dùng đúng bottleneck, không dùng theo thói quen.

---

[← 13. Cơ sở dữ liệu](./13-database-selection.md) | [15. API Design →](./15-api-design.md)
