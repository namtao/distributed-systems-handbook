[← Trang chủ](../README.md) | **Phần V — Topics chuyên sâu & Interview**

## Appendix — Số liệu và checklist cần nhớ

> **TL;DR:** Các số liệu trong appendix là bậc độ lớn để ước tính nhanh, không phải benchmark cố định. Dùng chúng để phát hiện thiết kế sai một bậc lớn, rồi validate bằng đo đạc thật. Mental model quan trọng nhất: mọi thứ fail, mọi thứ là trade-off, derived data phải rebuild được, và correctness phải được kiểm tra end-to-end.

### Latency numbers — bậc độ lớn

Các con số dưới đây thay đổi theo phần cứng, cloud, network và workload. Dùng để ước lượng, không dùng làm SLA.

| Operation | Bậc độ lớn |
|-----------|------------|
| CPU cache hit | ns |
| RAM access | ~100 ns |
| SSD random read | ~100 us đến ms tùy thiết bị/workload |
| HDD seek | ~ms đến chục ms |
| Network trong cùng datacenter/AZ | sub-ms đến vài ms |
| Network cross-region | chục ms đến hơn 100 ms tùy khoảng cách |
| External API qua internet | rất biến động, cần timeout/percentile thật |

Điểm cần nhớ: network và disk chậm hơn memory nhiều bậc; cross-region không thể coi như local call.

### Throughput numbers — chỉ để định hướng

Không học thuộc như fact. Throughput phụ thuộc query/payload/hardware/config.

| Component | Cách nghĩ đúng |
|-----------|----------------|
| PostgreSQL/MySQL | Có thể rất mạnh với index/query tốt; bottleneck phụ thuộc query, locks, I/O, connection |
| Redis/Memcached | Rất nhanh cho command đơn giản; hot key/network/serialization vẫn có thể bottleneck |
| Kafka/Pulsar | Throughput cao khi partitioning/batching/storage tốt; ordering theo partition |
| App server | Phụ thuộc CPU work, blocking I/O, downstream latency, runtime |
| Object storage/CDN | Hợp throughput lớn cho file/static; latency per object vẫn cần đo |

### Công thức tính nhanh

```text
Average QPS = daily_requests / 86,400
            ~= daily_requests / 100,000  (làm tròn để phỏng vấn)

Daily requests = DAU * actions_per_user_per_day

Peak QPS = Average QPS * peak_factor

Storage/day = writes_per_day * average_record_size

Bandwidth = RPS * average_response_size
```

Luôn tách:

- average vs peak,
- read vs write,
- request metadata vs media/blob,
- raw data vs index/replica/backup,
- source of truth vs derived data.

### Capacity estimation checklist

- [ ] DAU/MAU và action/user/day là assumption hay số thật?
- [ ] Peak factor là bao nhiêu?
- [ ] Read/write ratio?
- [ ] Payload size gồm những gì?
- [ ] Storage retention bao lâu?
- [ ] Index/replica/backup overhead?
- [ ] Bottleneck đầu tiên là CPU, DB, disk, network hay downstream?
- [ ] Cần benchmark giả định nào trước khi commit SLA?

### Chọn database nhanh

| Requirement | Nghiêng về |
|-------------|------------|
| Transaction/constraint/JOIN | Relational DB |
| Document tự chứa, query theo document | Document DB hoặc relational JSON tùy query |
| Key-value/cache/session | Redis/Memcached/key-value store |
| Full-text search/ranking | Search engine |
| Analytics scan nhiều rows | Columnar warehouse/OLAP |
| File/blob/media | Object storage |
| Graph traversal nhiều tầng | Graph DB hoặc SQL recursive nếu đủ |
| Write-heavy theo partition key | LSM/wide-column/key-value tùy workload |

### Chọn communication pattern

| Requirement | Nghiêng về |
|-------------|------------|
| Request/response public API | REST/JSON |
| Internal typed RPC | gRPC/Protobuf |
| Server push một chiều | SSE |
| Bidirectional realtime | WebSocket |
| Background job | Queue/task broker |
| Event replay/nhiều consumer | Event log như Kafka/Pulsar |
| DB -> downstream sync | CDC |

### Chọn consistency

| Requirement | Gợi ý |
|-------------|-------|
| Money, inventory, lock, unique constraint | Strong/linearizable/transactional path |
| Feed, likes, views, search index | Eventual consistency |
| Shopping cart | Eventual + merge/dedupe tốt |
| Presence/typing/telemetry | Weak/best-effort thường đủ |
| Read lại dữ liệu mình vừa ghi | Read-your-writes |

### Production checklist

**Code**

- [ ] Input validation và output encoding đúng context.
- [ ] SQL dùng parameterized query.
- [ ] Không log secret/token/password.
- [ ] Mutating request có idempotency nếu retry được.
- [ ] Error response không lộ stack trace/internal detail.

**Database**

- [ ] Index cho query quan trọng, đã kiểm tra explain plan.
- [ ] Migration backward-compatible.
- [ ] Connection pool sizing có đo wait time.
- [ ] Backup restore đã test.
- [ ] Slow query/lock/replication lag có monitor.

**Infrastructure**

- [ ] Health check tách readiness/liveness.
- [ ] Graceful shutdown/drain.
- [ ] Timeout/retry/backoff/jitter.
- [ ] Resource requests/limits dựa trên đo đạc.
- [ ] Rollback plan.

**Observability**

- [ ] Correlation/trace ID.
- [ ] Metrics: latency, traffic, errors, saturation.
- [ ] Queue lag/DLQ/retry metrics.
- [ ] Alert theo user symptom.
- [ ] Runbook cho incident chính.

**Security**

- [ ] Authn/authz server-side.
- [ ] Object-level authorization.
- [ ] Secret manager hoặc cơ chế quản lý secret phù hợp.
- [ ] Dependency scanning/update policy.
- [ ] Audit log cho action nhạy cảm.

### Từ khóa cần biết

**Storage:** LSM-Tree, SSTable, Memtable, B-Tree, WAL, MVCC, Bloom filter, compaction.

**Distributed:** Raft, quorum, vector clock, Lamport timestamp, gossip, consistent hashing, fencing token.

**Transactions:** ACID, isolation, 2PL, SSI, MVCC, 2PC, saga, outbox, idempotency key.

**Replication:** leader-follower, multi-leader, leaderless, read repair, anti-entropy, hinted handoff.

**Consistency:** linearizability, serializability, causal consistency, eventual consistency, CAP, PACELC.

**Caching:** cache-aside, write-through, write-back, LRU, LFU, stampede, stale-while-revalidate.

**Architecture:** modular monolith, microservices, BFF, service mesh, strangler fig, CQRS, event sourcing.

**Data:** batch, stream, Kafka, Flink, Spark, CDC, lake, warehouse, lakehouse, Lambda/Kappa.

### 5 mental models

1. **Everything fails:** network, disk, process, human, dependency.
2. **Trade-off everywhere:** latency vs consistency, cost vs reliability, simplicity vs flexibility.
3. **Immutability simplifies:** append-only log/event giúp audit, replay, debug.
4. **Derived data rebuildable:** cache/search/analytics không phải source of truth.
5. **End-to-end correctness:** infra guarantee không thay thế application-level correctness.

---

[← 36. Interview Checklist](./36-interview-checklist.md) | [Trang chủ](../README.md)
