[← Trang chủ](../README.md) | **Phần III — System Design**

---

## 11. Chỉ số nền tảng & Kiến trúc tổng quan

> **TL;DR:** System design không bắt đầu bằng vẽ hộp công nghệ. Nó bắt đầu bằng requirement và chỉ số: latency, throughput, availability, reliability, scalability, cost và consistency. Kiến trúc phổ biến gồm client, CDN, load balancer, app stateless, cache, database, queue và worker. Nhưng không phải hệ thống nào cũng cần đủ mọi thành phần ngay từ đầu; chỉ thêm thành phần khi có bottleneck hoặc requirement rõ.

Một thiết kế tốt phải trả lời được:

- Hệ thống phục vụ ai?
- Tải hiện tại và tải mục tiêu là bao nhiêu?
- Latency nào user chấp nhận được?
- Dữ liệu nào không được mất?
- Khi một dependency chậm/lỗi, hệ thống degrade thế nào?
- Trade-off nào được chọn và vì sao?

### 1. Các chỉ số cốt lõi

| Chỉ số | Nghĩa | Cách đo phổ biến |
|--------|------|------------------|
| **Latency** | Một request mất bao lâu | P50, P95, P99 |
| **Throughput** | Hệ thống xử lý được bao nhiêu | RPS, QPS, jobs/s, events/s |
| **Availability** | Tỷ lệ thời gian hệ thống phục vụ được | uptime, successful request rate |
| **Reliability** | Hệ thống có phục vụ đúng không | error rate, data loss, duplicate side effect |
| **Scalability** | Tải tăng thì hệ thống mở rộng thế nào | cost/request, bottleneck, saturation |
| **Durability** | Data đã commit có mất không | backup restore test, replication, RPO |
| **Cost** | Chi phí để đạt mục tiêu | infra cost, ops cost, complexity |

Latency và throughput không giống nhau:

```
Latency thấp:
  mỗi request trả trong 10ms

Throughput cao:
  xử lý được nhiều request/giây
```

Một service có latency thấp nhưng thread pool nhỏ vẫn có throughput thấp. Ngược lại, một batch system có throughput lớn nhưng latency từng job cao.

### 2. Đừng dùng average latency làm chuẩn chính

Average che mất tail latency.

```
99 requests: 50ms
1 request:  5000ms

Average có thể nhìn vẫn ổn,
nhưng user dính request P99 sẽ thấy rất tệ.
```

Nên nhìn:

- P50: trải nghiệm thường gặp.
- P95/P99: tail latency.
- Error rate.
- Timeout rate.
- Queue time.

### 3. Availability và downtime

Bảng dưới chỉ là xấp xỉ nếu tính theo năm 365 ngày:

| Availability | Downtime/năm xấp xỉ |
|--------------|---------------------|
| 99% | 3.65 ngày |
| 99.9% | 8.76 giờ |
| 99.99% | 52.6 phút |
| 99.999% | 5.26 phút |

Availability cao không tự động đồng nghĩa correctness cao. Một payment API uptime 99.99% vẫn có thể không chấp nhận được nếu thỉnh thoảng charge hai lần.

### 4. Golden Signals và USE Method

**Golden Signals** thường dùng cho service:

| Signal | Câu hỏi |
|--------|---------|
| **Latency** | Request mất bao lâu? |
| **Traffic** | Hệ thống đang nhận bao nhiêu request? |
| **Errors** | Bao nhiêu request lỗi hoặc trả sai? |
| **Saturation** | CPU/thread/connection/queue còn dư không? |

**USE Method** thường dùng cho resource:

| Signal | Ví dụ |
|--------|-------|
| **Utilization** | CPU 70%, disk bandwidth 60% |
| **Saturation** | run queue dài, thread pool full |
| **Errors** | disk error, network drop, connection reset |

CPU cao chưa chắc xấu. Queue đầy, timeout tăng, error tăng mới là dấu hiệu user bị ảnh hưởng.

### 5. SLI, SLO, SLA

| Khái niệm | Nghĩa |
|-----------|------|
| **SLI** | Metric đo được, ví dụ success rate hoặc P99 latency |
| **SLO** | Mục tiêu nội bộ, ví dụ 99.9% request thành công trong 30 ngày |
| **SLA** | Cam kết với khách hàng, thường có điều khoản pháp lý/penalty |

Ví dụ:

| User journey | SLI | SLO ví dụ |
|--------------|-----|-----------|
| Login | Tỷ lệ login thành công | 99.9% trong 30 ngày |
| Search | P95 latency | dưới 300ms với query bình thường |
| Checkout | Success rate và duplicate charge | lỗi dưới ngưỡng, duplicate charge phải được phát hiện/reconcile |
| Upload | Completion rate | phần lớn upload hoàn tất trong ngưỡng product đặt ra |

SLO phải gắn với trải nghiệm user, không chỉ gắn với CPU hoặc pod status.

### 6. Kiến trúc tổng quan phổ biến

```
Client / Mobile / Browser
        |
       CDN
        |
  Load Balancer
        |
  App Servers (stateless)
        |
   +----+------------------+
   |                       |
 Cache                  Database
   |                       |
   |                 Read Replicas
   |
 Message Queue
        |
 Background Workers
```

Vai trò từng phần:

| Thành phần | Vai trò |
------------|--------|
| **CDN** | Cache static asset hoặc content gần user |
| **Load balancer** | Phân phối request, health check |
| **App servers** | Chạy business logic, nên stateless nếu có thể |
| **Cache** | Giảm latency và tải cho DB/downstream |
| **Database** | Source of truth cho dữ liệu lâu dài |
| **Read replica** | Scale read, nhưng có replication lag |
| **Queue** | Tách xử lý async, hấp thụ spike |
| **Worker** | Xử lý job nền: email, video, report, retry |

Không phải app nào cũng cần tất cả. Một hệ thống nhỏ có thể bắt đầu bằng app + database + backup tốt. Cache, queue, replica, CDN được thêm khi requirement hoặc bottleneck xuất hiện.

### 7. Failure modes cần nghĩ sớm

| Thành phần | Lỗi thường gặp | Cách giảm rủi ro |
------------|----------------|------------------|
| CDN | cache stale, purge chậm | versioned assets, cache-control rõ |
| Load balancer | health check sai | readiness/liveness tách biệt |
| App server | thread pool full, memory leak | timeout, autoscale, bulkhead |
| Cache | stampede, stale data, eviction | TTL jitter, lock, stale-while-revalidate |
| Database | slow query, lock, connection exhaustion | index, pool, query timeout, migration an toàn |
| Queue | consumer lag, poison message | DLQ, retry policy, lag alert |
| External API | chậm/lỗi | timeout, circuit breaker, idempotency |

Rule of thumb:

- Mỗi network call cần timeout.
- Retry cần backoff + jitter + giới hạn.
- Queue cần metric lag.
- Cache cần chiến lược miss/stale/invalidation.
- Database cần backup restore test, không chỉ backup job.

### Checklist khi bắt đầu system design

- [ ] Functional requirements là gì?
- [ ] Non-functional requirements: latency, availability, consistency, durability?
- [ ] QPS/read-write ratio/storage growth ước lượng ra sao?
- [ ] Data nào là source of truth?
- [ ] Thành phần nào nằm trên critical path?
- [ ] Bottleneck đầu tiên có thể là gì?
- [ ] Khi dependency lỗi, hệ thống retry, degrade hay fail fast?
- [ ] Có metric nào chứng minh thiết kế đạt mục tiêu không?

### Kết luận

Kiến trúc không phải là danh sách công nghệ. Kiến trúc là cách bạn đạt requirement trong một tập trade-off cụ thể. Hãy bắt đầu bằng chỉ số và failure modes, rồi mới chọn CDN, cache, queue, replica hay service split.

---

[← 10. Batch & Stream Processing](../part2-distributed/10-batch-stream-processing.md) | [12. Consistency Models →](./12-consistency-models.md)
