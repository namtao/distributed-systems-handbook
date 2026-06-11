[← Trang chủ](../README.md) | **Phần V — Topics chuyên sâu & Interview**

## Appendix — Số liệu cần nhớ

> **TL;DR:** Latency hierarchy để ước tính nhanh: L1 cache (~1ns) → RAM (~100ns) → SSD random read (~100μs) → HDD seek (~10ms) → cross-region network (~50-150ms). Throughput của Redis/Kafka/PostgreSQL phụ thuộc workload nên chỉ dùng làm mốc phỏng vấn, không thay benchmark. 5 mental models quan trọng nhất: everything fails, mọi thứ là trade-off, immutability đơn giản hóa, derived data có thể rebuild, end-to-end argument.

### Latency Numbers

| Operation | Thời gian |
|-----------|---------|
| L1 cache hit | 1 ns |
| L2 cache hit | 10 ns |
| RAM access | 100 ns |
| SSD random read | 100 μs (0.1 ms) |
| HDD seek + read | 10–20 ms |
| Network (cùng DC) | 500 μs |
| Network (cross-region) | 50–150 ms |

### Throughput Numbers (xấp xỉ)

| Component | Throughput |
|-----------|-----------|
| PostgreSQL | Vài nghìn đến hàng chục nghìn QPS cho query đơn giản, tùy index/hardware |
| Redis | 100,000+ ops/s cho command đơn giản trên cấu hình phù hợp |
| Kafka | Có thể đạt 1M+ msg/s ở cluster được tune tốt |
| 1 App server (4 core) | Rất tùy workload; API gọi DB/downstream thấp hơn static/simple API rất nhiều |

### Công thức tính nhanh

```
QPS = DAU × average_daily_requests / 86,400
    ≈ DAU × requests / 100,000  (dùng 100K giây cho dễ tính)

Storage/day = WPS × 86,400 × average_record_size

Bandwidth = RPS × average_response_size

Servers needed = Peak_QPS / (single_server_QPS × 0.7)  (70% capacity buffer)
```

### 5 Mental Models quan trọng nhất

1. **Everything fails, all the time** — Thiết kế assume failures bình thường, không phải exceptional
2. **Mọi thứ là trade-off** — Không có "tốt nhất", chỉ có "phù hợp với requirements"
3. **Immutability đơn giản hóa** — Append-only logs, immutable events → dễ concurrent, dễ debug
4. **Derived data có thể rebuild** — Cache, index, analytics đều là derived. Nếu corrupt → rebuild từ source of truth
5. **End-to-end argument** — Chỉ vì infra layer đảm bảo X không có nghĩa application không cần lo — phải verify end-to-end

---

### Tổng hợp — Chọn đúng công nghệ

**Chọn Database:**
```
Bắt đầu từ câu hỏi:
├── Cần ACID transactions? (ngân hàng, payments)
│   → PostgreSQL/MySQL
│
├── Schema thay đổi thường, documents tự chứa?
│   → MongoDB
│
├── Key-value, cần tốc độ RAM?
│   → Redis
│
├── Time-series data (metrics, IoT)?
│   → InfluxDB, TimescaleDB
│
├── Dữ liệu nhiều mối quan hệ phức tạp?
│   → Neo4j
│
├── Nhiều writes, wide rows, scale ngang theo partition key rõ?
│   → Cassandra
│
└── Full-text search?
    → Elasticsearch
```

**Chọn Message Queue:**
```
├── Cần ordering theo partition, replay, high throughput?
│   → Apache Kafka
│
├── Task queue đơn giản, routing phức tạp?
│   → RabbitMQ
│
├── Cloud-native, managed, không muốn quản lý?
│   → AWS SQS/SNS, Google Pub/Sub
│
└── In-memory, low latency, stream/pub-sub đơn giản?
    → Redis Streams
```

**Chọn Caching:**
```
├── Session, distributed cache, pub/sub, rate limiting?
│   → Redis
│
├── High read throughput, simple key-value, built-in clustering?
│   → Memcached
│
└── CDN (static assets, API responses, geographic distribution)?
    → CloudFlare, AWS CloudFront
```

**Consistency Level Decision:**
```
Cần consistency level nào?
├── Financial, inventory, identity → Linearizable/transactional path
├── Social feed, comments, likes → Eventual consistency (OK)
├── Shopping cart → Eventual consistency (mất item = bad UX → merge tốt hơn)
└── Location tracking → Weak consistency (stale 5s là chấp nhận được)
```

---

### Checklist Trước Khi Deploy Production

**Code:**
- [ ] Không có hardcoded credentials
- [ ] Mọi user input được validate/sanitize
- [ ] SQL queries dùng parameterized statements (không string concat)
- [ ] Secrets lưu trong env vars hoặc secret manager (không code)
- [ ] Logging không in sensitive data (passwords, tokens, PII)

**Database:**
- [ ] Indexes cho các query quan trọng trong WHERE/JOIN/ORDER BY, có kiểm tra selectivity và write cost
- [ ] EXPLAIN ANALYZE chạy trên queries nặng nhất
- [ ] Connection pool được configure đúng
- [ ] Backup và restore được test trong 30 ngày gần nhất
- [ ] Migration chạy được rollback nếu cần

**Infrastructure:**
- [ ] Health check endpoints hoạt động
- [ ] Graceful shutdown được implement (drain connections)
- [ ] Resource limits (CPU/memory) được set cho containers
- [ ] Auto-scaling policies được test
- [ ] Alerts đã được setup cho error rate, latency, disk

**Observability:**
- [ ] Distributed tracing headers được forward
- [ ] Correlation ID trong mọi log
- [ ] Business metrics được track (conversion rate, order success rate)
- [ ] Runbook cho top 5 incident scenarios được viết

---

### Danh sách từ khóa cần biết theo topic

**Storage:**
LSM-Tree, SSTable, Memtable, B-Tree, WAL, MVCC, Bloom Filter, Compaction

**Distributed:**
Raft, Paxos, Quorum, Vector Clock, Lamport Timestamp, Gossip Protocol, Consistent Hashing

**Transactions:**
ACID, 2PL, SSI, MVCC, 2PC, Saga, Outbox Pattern, Idempotency Key

**Replication:**
Leader-Follower, Multi-Master, Leaderless, Read Repair, Anti-entropy, Hinted Handoff

**Consistency:**
Linearizability, Sequential Consistency, Causal Consistency, Eventual Consistency, CAP, PACELC (PA/EL vs PC/EC)

**Caching:**
Cache-aside, Write-through, Write-back, LRU, LFU, Cache Stampede, Stale-while-revalidate

**Microservices:**
Saga (Choreography/Orchestration), Circuit Breaker, Bulkhead, Service Mesh, BFF, Strangler Fig

**Data:**
MapReduce, Spark, Kafka Streams, Flink, CDC, Event Sourcing, CQRS, Lambda/Kappa Architecture

---

[← 36. Interview Checklist](./36-interview-checklist.md) | [Trang chủ](../README.md)
