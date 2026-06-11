[← Trang chủ](../README.md) | **Phần IV — Kiến trúc nâng cao**

---

## 27. Capacity Planning & Estimation

> **TL;DR:** Ước tính back-of-envelope là kỹ năng thiết yếu để chọn đúng kiến trúc trước khi viết code. Quy trình gồm 4 bước: tính QPS từ DAU, tính storage, tính bandwidth, xác định bottlenecks và giải pháp. Số liệu như PostgreSQL vài nghìn đến hàng chục nghìn QPS hay Redis 100K+ ops/s chỉ là mốc tham khảo; benchmark thật phụ thuộc workload. Cache hit rate 80%+ có thể giảm DB read load mạnh, nhưng chỉ đúng nếu data cache được và stale chấp nhận được.

Kỹ năng thiết yếu của architect: **ước tính nhanh** (back-of-envelope) để chọn đúng kiến trúc.

### Các số liệu cần nhớ

| Operation | Thời gian |
|-----------|---------|
| L1 cache | 1 ns |
| RAM access | 100 ns |
| SSD random read | 100 μs |
| HDD seek + read | 10–20 ms |
| Network round trip (cùng DC) | 500 μs |
| Cross-continent round trip | 150 ms |

**Quy đổi thời gian:**
- 1 ngày ≈ **100K giây** (để tính nhanh)
- 1 tháng ≈ 2.5M giây
- 1 năm ≈ 30M giây

### Quy trình ước tính

**Bước 1: DAU × hành động → QPS**
```
100M users, mỗi user đọc 10 bài/ngày, viết 1 bài/ngày
→ Reads:  100M × 10 / 100K ≈ 10,000 RPS
→ Writes: 100M × 1  / 100K ≈  1,000 WPS
→ Read:Write ratio = 10:1
```

Average QPS chỉ là điểm bắt đầu. Production cần peak factor:

```
Average reads: 10,000 RPS
Peak factor:   3× đến 10× tùy sản phẩm
Peak reads:    30,000-100,000 RPS
```

**Bước 2: Storage**
```
1 bài viết ≈ 1KB text + 100KB ảnh = ~100KB
1,000 writes/s × 86,400s × 100KB ≈ 8.6GB/ngày
8.6GB × 365 ≈ 3TB/năm
```

**Bước 3: Bandwidth**
```
Reads: 10,000 req/s × 100KB = 1GB/s → BẮT BUỘC CDN
```

**Bước 4: Bottlenecks và giải pháp**
```
10,000 RPS → DB có thể thành bottleneck tùy query → đo, index, cache, read replicas
3TB/năm   → Object storage (S3) cho media
1GB/s bandwidth → CDN
```

### Sizing tham khảo

| Component | Throughput xấp xỉ |
|-----------|-----------------|
| PostgreSQL | 5,000–10,000 QPS (simple queries) |
| Redis | 100,000+ ops/s |
| 1 App Server (4 core, 8GB) | Rất tùy workload: static/simple API có thể cao, API gọi DB/downstream sẽ thấp hơn nhiều |

**Quy tắc nhanh:**
- Cache hit rate 80%+ → giảm DB load 80%
- Read replica → phân tải đọc khỏi primary
- Connection pool: 1 DB connection ≈ 5MB RAM

**Cẩn thận với số liệu tuyệt đối:** Các con số trên chỉ để phỏng vấn và estimate ban đầu. Throughput thực tế phụ thuộc query shape, payload size, disk/network, replication factor, consistency level, index, connection pool và workload read/write.

### Checklist estimate

1. Tách read QPS và write QPS chưa?
2. Có tính peak factor, không chỉ average chưa?
3. Payload size là request, response hay cả media?
4. Storage đã tính replication, index, metadata, retention chưa?
5. Bottleneck chính là CPU, DB, network, disk I/O hay downstream API?
6. Con số nào là assumption cần validate bằng benchmark?

### Đọc thêm

- Jeff Dean — latency numbers every programmer should know.
- Google SRE Book — capacity planning and overload.
- Brendan Gregg — performance methodology.

---

[← 26. Domain-Driven Design](./26-ddd.md) | [28. Architecture Decision Making →](./28-architecture-decisions.md)
