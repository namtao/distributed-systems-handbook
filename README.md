# Distributed Systems Handbook

> **Tài liệu tổng hợp** từ Junior đến Architect — database internals, distributed systems, system design thực chiến, và kiến trúc phần mềm nâng cao. Phù hợp ôn tập phỏng vấn senior/architect và dùng làm reference khi thiết kế hệ thống.

---

## Giới thiệu

Tài liệu này trả lời câu hỏi mà nhiều engineer gặp phải: *"Tôi biết code, nhưng tại sao hệ thống lại hoạt động thế này — và tôi nên thiết kế nó thế nào?"*

Tên repo giữ là **distributed-systems-handbook** vì distributed systems là trục kiến thức chính. Scope thực tế rộng hơn một chút: tài liệu đi từ database internals/distributed systems sang system design, architecture decisions và interview preparation.

**Phạm vi bao phủ:**
- **Database internals** — Storage engine, index, transaction, isolation: hiểu để chọn đúng và debug được khi hệ thống chậm
- **Distributed systems** — Replication, sharding, consensus, consistency: hiểu để thiết kế hệ thống không mất data và không downtime
- **System design** — Áp dụng lý thuyết vào bài toán thực tế: URL shortener, Twitter timeline, Chat, Payment, Notification
- **Architecture patterns** — Microservices, EDA, CQRS, DDD, Saga: khi nào áp dụng, khi nào không

**Đối tượng:**

| Level | Mục tiêu đọc |
|-------|-------------|
| Junior/Mid | Hiểu tại sao có index, tại sao cần cache, transaction là gì |
| Senior | Chọn đúng database, thiết kế hệ thống chịu tải, debug distributed issues |
| Lead | Quyết định monolith vs microservices, thiết kế service boundaries |
| Architect | ADR, NFR, data architecture, multi-region, technical strategy |

> **Lưu ý về phạm vi:** Tài liệu không phải hướng dẫn vận hành production hay tutorial cài đặt — đây là nền tảng lý thuyết + mental models + interview preparation. Mỗi concept đi kèm code minh họa nhưng không thay thế documentation chính thức của từng công nghệ.

---

## Nguồn tham khảo

**Sách:**
- **[Designing Data-Intensive Applications](https://dataintensive.net/)** — Martin Kleppmann, O'Reilly (2017). Nguồn chính của Phần I và II.
- **[The Mythical Man-Month](https://en.wikipedia.org/wiki/The_Mythical_Man-Month)** — Fred Brooks. Nguồn của Second-System Effect.

**Papers:**
- **[Dynamo: Amazon's Highly Available Key-Value Store](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf)** (DeCandia et al., SOSP 2007)
- **[Bigtable: A Distributed Storage System for Structured Data](https://research.google/pubs/bigtable-a-distributed-storage-system-for-structured-data/)** (Chang et al., OSDI 2006)
- **[In Search of an Understandable Consensus Algorithm](https://raft.github.io/raft.pdf)** (Ongaro & Ousterhout, USENIX 2014) — Raft
- **[MapReduce: Simplified Data Processing on Large Clusters](https://research.google/pubs/mapreduce-simplified-data-processing-on-large-clusters/)** (Dean & Ghemawat, OSDI 2004)

**Engineering Blogs & Laws:**
- **[Martin Fowler](https://martinfowler.com/)**, **[Netflix Tech Blog](https://netflixtechblog.com/)**, **[AWS Architecture Blog](https://aws.amazon.com/blogs/architecture/)**
- **[Hyrum's Law](https://www.hyrumslaw.com/)**, **[PACELC](https://dbmsmusings.blogspot.com/2010/04/problems-with-cap-and-yahoos-little.html)**, **[Google SRE Book](https://sre.google/sre-book/table-of-contents/)**

---

## Cách đọc tài liệu này

```
Giai đoạn 1 (Phần I):   Nền tảng — Database lưu gì, đọc ghi thế nào
Giai đoạn 2 (Phần II):  Distributed — Nhiều máy, nhiều vấn đề
Giai đoạn 3 (Phần III): Thực hành — Thiết kế hệ thống thực tế
Giai đoạn 4 (Phần IV):  Nâng cao — Lead Engineer / Architect
Giai đoạn 5 (Phần V):   Topics chuyên sâu & Interview Prep
```

**Đọc nhanh theo mục tiêu:**

| Mục tiêu | Đọc những phần này |
|---------|-------------------|
| Chuẩn bị phỏng vấn Senior | Phần III + [36. Interview Checklist](part5-interviews/36-interview-checklist.md) + [Appendix](part5-interviews/appendix.md) |
| Chuẩn bị phỏng vấn Architect | Phần IV + Phần V + [28. ADR](part4-advanced-architecture/28-architecture-decisions.md) |
| Hiểu database internals | Phần I (mục 1-4) |
| Debug distributed issues | Phần II (mục 7-9) |
| Thiết kế microservices | [Mục 20](part4-advanced-architecture/20-monolith-microservices.md) + [22](part4-advanced-architecture/22-distributed-patterns.md) + [26](part4-advanced-architecture/26-ddd.md) |

---

## Mục lục

### Phần I — Nền tảng: Database hoạt động thế nào?

> *Trước khi biết chọn database nào, phải hiểu database hoạt động thế nào bên trong.*

| # | Chủ đề | Mô tả ngắn |
|---|--------|-----------|
| 1 | [Ba mục tiêu của mọi hệ thống](part1-foundations/01-system-goals.md) | Reliability, Scalability, Maintainability — nền tảng tư duy |
| 2 | [Data Models](part1-foundations/02-data-models.md) | Relational, Document, Graph — khi nào chọn gì |
| 3 | [Storage Engines](part1-foundations/03-storage-engines.md) | LSM-Tree, B-Tree, OLTP/OLAP — database lưu data thế nào |
| 4 | [Encoding & Dataflow](part1-foundations/04-encoding-dataflow.md) | JSON, Protobuf, Avro — data đi từ đâu đến đâu |

### Phần II — Distributed: Khi dữ liệu nằm trên nhiều máy

> *Hệ thống phân tán phức tạp hơn một máy đơn rất nhiều. Phần này giải thích TẠI SAO.*

| # | Chủ đề | Mô tả ngắn |
|---|--------|-----------|
| 5 | [Replication](part2-distributed/05-replication.md) | Leader-Follower, Multi-Leader, Leaderless, CRDT |
| 6 | [Partitioning (Sharding)](part2-distributed/06-partitioning.md) | Range, Hash, Consistent Hashing, Rebalancing |
| 7 | [Transactions & Isolation](part2-distributed/07-transactions.md) | ACID, 2PL, SSI, MVCC, Race Conditions |
| 8 | [Distributed Problems](part2-distributed/08-distributed-problems.md) | Network, Clocks, Process Pauses, Fencing Token |
| 9 | [Consistency & Consensus](part2-distributed/09-consistency-consensus.md) | CAP, PACELC, Raft, 2PC, ZooKeeper |
| 10 | [Batch & Stream Processing](part2-distributed/10-batch-stream-processing.md) | MapReduce, Kafka, Lambda/Kappa Architecture |

### Phần III — Thiết kế hệ thống thực tế (Senior Level)

> *Áp dụng lý thuyết Phần I+II vào bài toán thực tế.*

| # | Chủ đề | Mô tả ngắn |
|---|--------|-----------|
| 11 | [Chỉ số & Kiến trúc tổng quan](part3-system-design/11-metrics-architecture.md) | Latency, Throughput, Availability, kiến trúc điển hình |
| 12 | [Consistency Models thực chiến](part3-system-design/12-consistency-models.md) | Strong vs Eventual vs Weak — khi nào chọn gì |
| 13 | [Chọn đúng Database](part3-system-design/13-database-selection.md) | SQL vs NoSQL, Index deep dive, Connection Pooling |
| 14 | [Scale: LB, Cache, Queue](part3-system-design/14-scaling-lb-cache-queue.md) | Load Balancer, Caching strategies, Cache Stampede |
| 15 | [API Design](part3-system-design/15-api-design.md) | REST, gRPC, GraphQL, Webhook, Versioning |
| 16 | [Idempotency & Locking](part3-system-design/16-idempotency-locking.md) | Idempotency Key, Pessimistic/Optimistic Locking |
| 17 | [Fault Tolerance & HA](part3-system-design/17-fault-tolerance-ha.md) | Circuit Breaker, Retry, Bulkhead, SLA/SLO/SLI |
| 18 | [Bảo mật & Phân quyền](part3-system-design/18-security.md) | JWT, OAuth2, RBAC, OWASP Top 10 |
| 19 | [Monitoring & Observability](part3-system-design/19-monitoring-observability.md) | Logs, Metrics, Traces, Chaos Engineering |

### Phần IV — Kiến trúc nâng cao (Lead / Architect)

> *Từ "thiết kế component" sang "thiết kế hệ thống toàn diện".*

| # | Chủ đề | Mô tả ngắn |
|---|--------|-----------|
| 20 | [Monolith → Microservices](part4-advanced-architecture/20-monolith-microservices.md) | Khi nào tách, Strangler Fig, Service Discovery |
| 21 | [EDA, CQRS & Event Sourcing](part4-advanced-architecture/21-eda-cqrs-event-sourcing.md) | Patterns + khi nào KHÔNG dùng |
| 22 | [Distributed Patterns](part4-advanced-architecture/22-distributed-patterns.md) | Saga, Outbox, CDC — giải quyết distributed transactions |
| 23 | [API Gateway & Service Mesh](part4-advanced-architecture/23-api-gateway-service-mesh.md) | API Gateway, BFF, Istio/Linkerd |
| 24 | [Deployment & Infrastructure](part4-advanced-architecture/24-deployment-infrastructure.md) | Blue-Green, Canary, K8s, GitOps, CI/CD |
| 25 | [Data Architecture](part4-advanced-architecture/25-data-architecture.md) | Lambda/Kappa, Data Lake/Warehouse/Lakehouse |
| 26 | [Domain-Driven Design](part4-advanced-architecture/26-ddd.md) | Bounded Context, Aggregate, Domain Events, Repository |
| 27 | [Capacity Planning](part4-advanced-architecture/27-capacity-planning.md) | Back-of-envelope estimation, latency numbers |
| 28 | [Architecture Decision Making](part4-advanced-architecture/28-architecture-decisions.md) | ADR, Trade-off Framework, NFR Checklist, Anti-patterns |

### Phần V — Topics chuyên sâu & Interview

| # | Chủ đề | Mô tả ngắn |
|---|--------|-----------|
| 29 | [Rate Limiting](part5-interviews/29-rate-limiting.md) | Token Bucket, Sliding Window, Distributed rate limiting |
| 30 | [Real-time Communication](part5-interviews/30-realtime-communication.md) | Polling, SSE, WebSocket — khi nào dùng gì |
| 31 | [Distributed Cache & ID Generation](part5-interviews/31-distributed-cache-ids.md) | Redis Cluster, Snowflake ID, ULID |
| 32 | [Object Storage & File Handling](part5-interviews/32-object-storage.md) | S3, Presigned URL, Multipart Upload, Image Pipeline |
| 33 | [Network Fundamentals](part5-interviews/33-network-fundamentals.md) | DNS, TCP/UDP, HTTP Evolution, TLS/mTLS |
| 34 | [Consensus & Coordination](part5-interviews/34-consensus-coordination.md) | Raft detail, Distributed Lock, etcd vs ZooKeeper |
| 35 | [Technical Strategy](part5-interviews/35-technical-strategy.md) | Greenfield/Brownfield, Make/Buy/OSS, Tech Debt |
| 36 | [Interview Checklist](part5-interviews/36-interview-checklist.md) | 7-bước architect interview + 6 system design examples |
| A | [Appendix — Số liệu cần nhớ](part5-interviews/appendix.md) | Latency numbers, throughput, mental models, checklists |

---

## Quick Reference

### Chọn Database

```
Cần ACID transactions (ngân hàng, payments)?     → PostgreSQL / MySQL
Schema thay đổi, documents tự chứa?              → MongoDB
Key-value, cần tốc độ RAM?                       → Redis
Write-heavy, scale horizontal cực đại?           → Cassandra
Nhiều mối quan hệ phức tạp?                      → Neo4j
Full-text search?                                → Elasticsearch
Time-series (metrics, IoT)?                      → InfluxDB / TimescaleDB
Analytics (OLAP)?                                → BigQuery / Redshift / Snowflake
```

### Chọn Consistency Level

```
Financial, inventory, distributed lock?          → Linearizable (Strong)
Social feed, comments, likes, views?             → Eventual Consistency
Shopping cart (add/remove)?                      → Eventual + CRDT merge
Game leaderboard, telemetry?                     → Weak Consistency
```

### Chọn Architecture Pattern

```
Distributed transaction qua services?           → Saga + Outbox Pattern
DB → search index / cache sync?                 → CDC (Debezium)
Read/write yêu cầu khác nhau?                   → CQRS
Cần audit log + time-travel?                     → Event Sourcing
Migrate legacy dần dần?                          → Strangler Fig
Tách failure domains?                            → Bulkhead
```

### 5 Mental Models quan trọng nhất

1. **Everything fails, all the time** — Thiết kế assume failures bình thường
2. **Mọi thứ là trade-off** — Không có "tốt nhất", chỉ có "phù hợp với requirements"
3. **Immutability đơn giản hóa** — Append-only logs, immutable events → dễ concurrent, dễ debug
4. **Derived data có thể rebuild** — Cache, index, analytics đều là derived từ source of truth
5. **End-to-end argument** — Verify correctness end-to-end, không tin tưởng blindly vào infra layer

---

*Tài liệu này được tổ chức thành các file theo từng chủ đề để dễ navigation và tìm kiếm. Mỗi section có TL;DR ở đầu và cross-references đến các phần liên quan.*
