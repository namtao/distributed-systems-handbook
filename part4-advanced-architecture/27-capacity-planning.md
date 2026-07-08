[← Trang chủ](../README.md) | **Phần IV — Kiến trúc nâng cao**

---

## 27. Capacity Planning & Estimation

> **TL;DR:** Capacity planning là ước lượng tải, storage, bandwidth và bottleneck trước khi xây hệ thống. Back-of-envelope giúp chọn kiến trúc ban đầu, nhưng không thay thế benchmark. Luôn tách average và peak, read và write, request và media, source data và index/replica. Các số latency/throughput chỉ là bậc độ lớn để phỏng vấn và định hướng; production phải đo bằng workload thật.

Mục tiêu không phải đoán đúng tuyệt đối. Mục tiêu là tránh sai một bậc độ lớn.

```
10 RPS khác hoàn toàn 10,000 RPS
10 GB khác hoàn toàn 10 TB
```

### 1. Quy trình ước tính

1. Ước tính traffic: DAU/MAU, hành động/user/ngày.
2. Tách read và write.
3. Tính average QPS.
4. Nhân peak factor.
5. Tính payload/bandwidth.
6. Tính storage growth.
7. Thêm overhead: index, replicas, metadata, compression.
8. Tìm bottleneck đầu tiên.

### 2. QPS từ DAU

Quy tắc tính nhanh:

```
1 ngày = 86,400 giây
Khi phỏng vấn có thể làm tròn ~100,000 giây
```

Ví dụ:

```
100M DAU
mỗi user đọc 10 bài/ngày
mỗi user viết 1 bài/ngày

Reads/day  = 100M * 10 = 1B reads
Writes/day = 100M * 1  = 100M writes

Average read QPS  ~= 1B / 100K = 10,000 RPS
Average write QPS ~= 100M / 100K = 1,000 WPS
```

Average không đủ. Cần peak.

```
Peak = average * peak_factor
```

Peak factor tùy sản phẩm:

- enterprise app giờ hành chính có peak rõ,
- social/news có spike theo sự kiện,
- batch job có burst theo schedule,
- global app có traffic trải đều hơn.

Nếu không biết, nói rõ assumption và validate bằng data thật.

### 3. Storage

Ví dụ:

```
1 post:
  text metadata = 2 KB
  image/video lưu object storage riêng

1,000 writes/s * 86,400s/day * 2 KB
~= 173 GB/day metadata
```

Nếu mỗi post có media trung bình 200 KB:

```
1,000/s * 86,400 * 200 KB
~= 17 TB/day media
```

Điểm cần tách:

- metadata trong DB,
- media/blob trong object storage,
- index/search overhead,
- replicas,
- backups,
- retention,
- compression.

### 4. Bandwidth

Ví dụ:

```
10,000 read/s
response trung bình 50 KB

Bandwidth ~= 500 MB/s
```

Nếu response chứa media lớn, cần CDN/object storage thay vì serve qua app server.

Tách:

- ingress,
- egress,
- internal service traffic,
- replication traffic,
- cache fill traffic.

### 5. Cache impact

Cache hit rate 80% không tự động nghĩa DB load giảm đúng 80% cho mọi thứ, nhưng với read-through/cache-aside trên cùng một query, nó là estimate ban đầu tốt.

```
Read QPS = 10,000
Cache hit = 80%
DB read ~= 2,000 QPS
```

Cần kiểm tra:

- hit rate theo endpoint/key,
- hot key,
- cache stampede,
- stale tolerance,
- miss penalty.

### 6. Component sizing

Tránh học thuộc "PostgreSQL X QPS" hay "Redis Y ops/s" như fact. Throughput phụ thuộc:

- query shape,
- index,
- payload size,
- CPU,
- memory,
- disk,
- network,
- connection pool,
- replication,
- consistency,
- transaction duration,
- cache locality.

Trong phỏng vấn, có thể nói:

> "Tôi sẽ dùng số này làm estimate ban đầu, nhưng quyết định sizing thật phải dựa trên benchmark với query/payload/traffic pattern gần production."

### 7. Bottleneck thinking

| Dấu hiệu | Bottleneck có thể |
|----------|-------------------|
| CPU app cao | business logic, serialization, compression |
| DB CPU cao | query inefficient, missing index, too many connections |
| DB I/O cao | scan lớn, cache miss, write amplification |
| P99 cao nhưng CPU thấp | lock, network, downstream, queueing |
| Queue lag tăng | consumer chậm, downstream chậm, partition thiếu |
| Egress lớn | media không qua CDN, response quá lớn |

### 8. Worked example: URL shortener

Assumption:

```
100M redirects/day
1M new short URLs/day
```

QPS:

```
Redirect average ~= 100M / 100K = 1,000 RPS
Create average   ~= 1M / 100K = 10 WPS

Peak redirect nếu factor 10 -> 10,000 RPS
```

Storage:

```
1 short URL record ~ 200 bytes metadata
1M/day -> 200 MB/day
1 year -> ~73 GB raw metadata

Thêm index/replica/backup -> nhân overhead tùy thiết kế
```

Design implication:

- Redirect read-heavy -> cache hot mappings.
- Source of truth vẫn là DB.
- Analytics click stream tách async qua queue/log.
- CDN/edge cache có thể dùng nếu redirect rules cho phép.

### 9. Worked example: chat messages

Assumption:

```
10M DAU
mỗi user gửi 50 message/day
message trung bình 1 KB
```

Write:

```
500M messages/day
average ~= 5,000 msg/s
peak factor 5 -> 25,000 msg/s
```

Storage:

```
500M * 1 KB ~= 500 GB/day raw message body
index/replica/metadata làm tăng đáng kể
```

Design implication:

- Partition theo conversation/user/time.
- Realtime delivery cần WebSocket/SSE/push.
- Lịch sử chat cần storage tối ưu theo conversation/time.
- Media nên ở object storage, message chỉ lưu reference.

### Checklist estimate

- [ ] Tách read/write chưa?
- [ ] Average và peak đã tính riêng chưa?
- [ ] Payload có gồm media không?
- [ ] Storage đã tính index/replica/backup/retention chưa?
- [ ] Bottleneck đầu tiên là gì?
- [ ] Cache hit rate là assumption hay số đo?
- [ ] Có hot key/hot partition không?
- [ ] Có external dependency limit không?
- [ ] Con số nào cần benchmark để xác nhận?

### Kết luận

Capacity planning là cách buộc thiết kế gặp thực tế. Ước lượng đúng bậc độ lớn giúp chọn cache, queue, DB, partitioning và CDN hợp lý. Nhưng mọi con số throughput cụ thể đều phải được đo lại bằng workload thật trước khi dùng cho cam kết production.

---

[← 26. Domain-Driven Design](./26-ddd.md) | [28. Architecture Decision Making →](./28-architecture-decisions.md)
